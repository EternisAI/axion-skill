# Axion API reference

Snapshot of the canonical reference at https://axion.eternis.ai/docs.md. When in
doubt, fetch that URL for the latest.

Base URL: `https://api.axion.eternis.ai`
Auth: `Authorization: Bearer axn_sk_...` on every request.

Forecasts run asynchronously: start one, then poll until it reaches a terminal
status. A positive credit balance is required to start a forecast.

## POST /forecasts

Start a forecast thread, or continue an existing one.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| input | string | required | The question or analysis prompt. |
| id | string | optional | Existing thread ID, for follow-up messages. |
| max_forecasts | integer | optional | Number of forecasts to generate (1–10). Default 1. |
| effort | string | optional | Analysis depth: `low`, `medium`, or `high`. Default `medium`. |
| tier | string | optional | Cost tier: `default` or `scout`. Scout runs a multi-model fusion panel — lower cost, slower — billed at fusion cost. Requires the `costTiers` entitlement on your account (403 otherwise). Frozen at thread creation: on follow-up (`id` set) omit it to keep the thread's tier; a conflicting value is rejected. |
| webhook_url | string | optional | URL to receive a POST callback on completion or failure. |

Request:

```json
{ "input": "Will the Fed cut rates in June 2026?", "effort": "high" }
```

Response (201):

```json
{ "id": "thread_abc123", "input": "...", "preliminary_result": null, "status": "starting" }
```

## GET /forecasts/{thread_id}

Poll status and results. Status values: `starting`, `in_progress`, `completed`, `failed`.

Response (200) carries `status`, `result` (prose synthesis), `credits_consumed`,
and `forecasts[]`. Each forecast:

| Field | Description |
| --- | --- |
| forecast_text | The claim being forecast. |
| probability | 0–1. |
| confidence_lower / confidence_upper | 0–1 interval bounds. |
| resolution_date | When the claim resolves. |
| reasoning | The evidence and logic behind the probability. |
| concludes_at, is_concluded, outcome | Resolution tracking; `outcome` is null until concluded. |

## Other endpoints

- `GET /forecasts`: list all threads for the account.
- `POST /forecasts/{thread_id}/stop`: cancel an in-progress forecast (consumed credits still charged).
- `POST /forecasts/{thread_id}/share` / `.../unshare`: toggle public visibility; share returns `{ "share_url": "/share/..." }`.
- `DELETE /forecasts/{thread_id}`: delete a thread.
- `GET /account/balance`: `{ "credits": 3750 }`.
- `POST /account/credits/purchase`: `{ "amount": 50 }` returns `{ "checkout_url": "https://checkout.stripe.com/..." }`. Minimum $50.

## Webhooks

If `webhook_url` is set on creation, Axion POSTs the full `GET /forecasts/{thread_id}`
payload when the thread reaches `completed` or `failed`. Best-effort, up to 3
retries; poll as a fallback.

## Errors

JSON body with an `error` field. Codes: 400 invalid request · 401 invalid/missing
key · 402 insufficient credits · 403 not entitled — a cost tier your account
lacks, or an admin-only endpoint · 404 thread not found · 409 thread stopped
mid-flight · 422 invalid body · 429 throttled · 500 internal error · 503
maintenance.

Deliberate refusals also carry a machine-readable `code`. Match on it rather than
on the message text:

- `THREAD_CANCELED` (409) — the thread was stopped while this request was in
  flight. Reachable because `POST /forecasts` takes a caller-supplied `id`, so a
  `POST /forecasts/{id}/stop` can race a send to the same thread. Don't retry it
  against that thread; start a new one.
- `CONCURRENCY_LIMIT` (429) — you already have 10 forecasts running. It clears as
  your own finish, so retrying before one does will be refused again.
- `CAPACITY_QUEUE_FULL` (429) — the deployment's shared queue is full;
  `Retry-After` gives the seconds until it has room. Only on deployments that run
  an admission queue, which the hosted API does not.
- `MAINTENANCE_MODE` (503) — Axion is read-only for planned maintenance. Reads
  keep working and a forecast already running still finishes; resend the refused
  write after the interval in `Retry-After` (300 seconds when the window has no
  scheduled end).

## Credits

Prepaid, billed separately from the monthly plan. $1 = 100 credits, $50 minimum.
Deducted per message by token usage across all models (Opus 4.8 and Sonnet 4.6).
Max 10 concurrent in-progress threads per account.

## Example: create and poll (Python)

```python
import requests, time

API_KEY = "axn_sk_..."
BASE = "https://api.axion.eternis.ai"
headers = {"Authorization": f"Bearer {API_KEY}"}

r = requests.post(f"{BASE}/forecasts", headers=headers,
                  json={"input": "Will the Fed cut rates in June 2026?", "effort": "high"})
thread_id = r.json()["id"]

while True:
    data = requests.get(f"{BASE}/forecasts/{thread_id}", headers=headers).json()
    if data["status"] in ("completed", "failed"):
        break
    time.sleep(5)

for f in data["forecasts"]:
    print(f["forecast_text"], f["probability"])
```
