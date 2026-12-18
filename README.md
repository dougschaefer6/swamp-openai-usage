# @dougschaefer/openai-usage

Report OpenAI **platform** usage and spend from the Organization Usage API,
straight from swamp. It queries the `api.openai.com/v1/organization/usage/*`
buckets (completions, embeddings, moderations, images, audio_speeches,
audio_transcriptions, web_search_calls, file_search_calls,
code_interpreter_sessions, vector_stores, and decisions) and
`/v1/organization/costs`, paginates the daily buckets, and emits totals plus a
day-by-day breakdown, optionally grouped and filtered by project, model, API
key, cost line item, or background completion window.

This targets the OpenAI platform (`platform.openai.com`), not Azure OpenAI,
Bedrock, or Vertex; for those, see `@webframp/ai-usage`.

## Prerequisite: an Admin key

OpenAI gates usage and cost behind the **`api.usage.read`** scope. A standard
project key (`sk-proj-...`) used for completions **cannot** read usage, as it
returns `403 ... missing scopes: api.usage.read`. You need an **Admin key**
(`sk-admin-...`):

1. At `platform.openai.com`, open **Settings → Organization → Admin keys** and
   create one with the `api.usage.read` scope (read access to usage and costs).
2. Store it in a vault (kept local, never committed):
   ```bash
   swamp vault put openai admin-key
   ```
3. Create the model instance, referencing the secret by expression:
   ```bash
   swamp model create @dougschaefer/openai-usage openai-usage \
     --global-arg 'apiKey=${{ vault.get(openai, admin-key) }}'
   ```

## Methods

The extension has three methods, split by what the Organization API measures:
completion tokens, the other usage types, and dollars.

| Method        | What it returns                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `usage`       | Completion token usage: input, output, and total tokens, prompt-cache reads and writes, and request counts, totals and a daily breakdown.  |
| `usageByType` | Usage from one of ten other endpoints: a quantity in that type's unit plus request counts where reported, by day.                          |
| `costs`       | Spend in USD: total and a daily breakdown.                                                                                                 |

All default to **month-to-date**. Pass `startDate` (`YYYY-MM-DD`) or `days`
(look-back window) to change the period. The period is capped at 2,900 days
(about 8 years, which keeps every request inside the 100-page limit): `days`
above 2,900, a `startDate` more than 2,900 days back or in the future (UTC), or
a `startDate` that is not a real calendar date is rejected with an error. If the
API ever paginates past 100 pages, or reports more data without a `next_page`
cursor, the method fails rather than storing a truncated total. A `429` is
retried once after its `Retry-After` (capped at 30 seconds); a second `429`
fails with a rate-limit error.

```bash
# Month-to-date token usage
swamp model method run openai-usage usage --json

# Spend over the last 7 days
swamp model method run openai-usage costs --input '{"days": 7}' --json

# Inspect the stored result
swamp data query 'model("openai-usage") && name == "usage"' --select content
swamp data query 'model("openai-usage") && name == "costs"' --select content
```

### Prompt-cache tokens

`usage` also reports prompt-cache volume, which OpenAI bills at different rates
from ordinary input. Totals, each `daily` entry, and each group carry
`inputCachedTokens` (input read from the cache), `inputCacheWriteTokens` (input
written to the cache across all retention periods), and its two parts,
`inputCacheWrite30mTokens` and `inputCacheWrite12hTokens`. The two parts are
already inside `inputCacheWriteTokens`, so do not add them to it. A field the
API returns as null or leaves out (older buckets) counts as 0.

### Other usage types

`usage` covers completions only. `usageByType` reads the sibling Organization
Usage endpoints, selected by a required `type` argument. Each endpoint counts a
different unit, so the result stores a generic `quantity` (totals, per day, and
per group) together with `unit` and `type`, plus `requests` where the endpoint
reports a request count:

| `type`                      | `unit` (result field)                     | `requests` from      | `groupBy` values                                     | `models` filter |
| --------------------------- | ----------------------------------------- | -------------------- | ---------------------------------------------------- | --------------- |
| `embeddings`                | `input_tokens`                            | `num_model_requests` | `project_id`, `model`, `api_key_id`                  | yes             |
| `moderations`               | `input_tokens`                            | `num_model_requests` | `project_id`, `model`, `api_key_id`                  | yes             |
| `images`                    | `images`                                  | `num_model_requests` | `project_id`, `model`, `api_key_id`                  | yes             |
| `audio_speeches`            | `characters`                              | `num_model_requests` | `project_id`, `model`, `api_key_id`                  | yes             |
| `audio_transcriptions`      | `seconds`                                 | `num_model_requests` | `project_id`, `model`, `api_key_id`                  | yes             |
| `web_search_calls`          | `calls` (`num_requests`)                  | `num_model_requests` | `project_id`, `model`, `api_key_id`, `context_level` | yes             |
| `file_search_calls`         | `calls` (`num_requests`)                  | none                 | `project_id`, `api_key_id`, `vector_store_id`        | no              |
| `code_interpreter_sessions` | `sessions` (`num_sessions`)               | none                 | `project_id`                                         | no              |
| `vector_stores`             | `bytes` (`usage_bytes`)                   | none                 | `project_id`                                         | no              |
| `decisions`                 | `tokens` (`input_tokens + output_tokens`) | `num_model_requests` | `project_id`, `model`, `api_key_id`                  | yes             |

Each type reads `usage/<type>`. It takes the same `startDate`/`days` and
`projectIds` arguments as `usage`. A `groupBy` value or `models` filter the
chosen endpoint does not accept is rejected before any request is sent. Where an
endpoint has no request count, `requestsCounted` is `false` and `requests`
stays 0. Vector store bytes are a storage gauge, so for `vector_stores` the
result has `aggregate: "latest"`: the period `quantity` and each group's rollup
are the most recent day's bytes rather than a sum of daily snapshots (the
`daily` entries still list each day). Every other type has `aggregate: "sum"`.
Each type is stored as its own `usageByType` data instance named after the type,
so the types keep separate histories.

```bash
# Month-to-date embedding tokens per model
swamp model method run openai-usage usageByType \
  --input '{"type": "embeddings", "groupBy": ["model"]}' --json
swamp data query 'model("openai-usage") && name == "embeddings"' --select content

# Images generated over the last 30 days
swamp model method run openai-usage usageByType \
  --input '{"type": "images", "days": 30}' --json
```

### Grouping and filtering

The `usage` and `costs` methods (and `usageByType`, with the same options as
`usage`) take an optional `groupBy` for per-project, per-model, or per-line-item
attribution. With no `groupBy` the output is exactly the org-wide totals and
daily breakdown described above.

| Method        | `groupBy` values                                         | Filters                                            |
| ------------- | -------------------------------------------------------- | -------------------------------------------------- |
| `usage`       | `project_id`, `model`, `api_key_id`, `completion_window` | `projectIds` (project IDs), `models` (model names) |
| `usageByType` | per type, see the table above                            | `projectIds`, and `models` where the type allows   |
| `costs`       | `line_item`, `project_id`, `completion_window`           | `projectIds` (project IDs)                         |

`completion_window` splits usage or spend by background completion window.
OpenAI labels each result `2h`, `8h`, or `unlabeled` when no known window
applies. `unlabeled` does not mean Standard traffic, and Batch's 24h window is
not part of this grouping.

The `groupBy` values and filters are sent to the API as repeated query parameters (`group_by`,
`project_ids`, `models`). Filters work with or without grouping; filtered totals
cover only the matching projects or models.

When grouped, each `daily` entry gains a `groups` array holding that day's
per-group figures, and the result gains `groupBy` (echoing the request) and a
top-level `groups` array that rolls each group up over the whole period, largest
first. Group keys are stored camelCase (`projectId`, `model`, `apiKeyId`,
`lineItem`, `completionWindow`, `vectorStoreId`, `contextLevel`) and are `null`
where the API did not attribute a result (for example usage with no project).

```bash
# Month-to-date tokens per project and model
swamp model method run openai-usage usage \
  --input '{"groupBy": ["project_id", "model"]}' --json

# Last 30 days of spend for one project, by line item
swamp model method run openai-usage costs \
  --input '{"days": 30, "groupBy": ["line_item"], "projectIds": ["proj_example"]}' --json
```

Results are versioned swamp data, so downstream models, reports, and workflows
can reference them by CEL.

## Testing attestation

I verified the extension live against a production OpenAI organization, and
where the test organization had no activity to return, I fell back to mocked
unit tests. The live checks were these:

- `usage` and `costs` return month-to-date token totals and USD spend with
  correct daily buckets, and both fail with a clear, actionable error when
  handed a non-admin key.
- In 2026.12.14.1, `usage` returned the prompt-cache fields, and `groupBy`
  was verified live on both `usage` and `costs` (each returned
  `completion_window` groups).
- `usageByType` returned HTTP 200 for `web_search_calls`, `file_search_calls`,
  `code_interpreter_sessions`, `vector_stores`, `decisions`, and `embeddings`,
  and it rejected an unsupported `groupBy` locally before any request.

These are covered by mocked unit tests only:

- How `usageByType` parses non-zero results for those six types, because the
  test organization had no activity on them, and the remaining types
  (`moderations`, `images`, `audio_speeches`, `audio_transcriptions`), which
  were not part of the live run.
- `usageByType` `groupBy` against live data.
- The `projectIds` and `models` filters on `usage` and `costs`.
- The pagination, period-cap, and 429-retry guards.
