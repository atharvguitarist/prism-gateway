# Demo walkthrough

A guided tour of the live demo shown in the submission video. Everything runs against the two bundled mock providers (alpha and beta), so no API keys are needed.

## Run it

```bash
docker compose up -d --build        # alpha :9001, beta :9002, prism :8080
python3 scripts/demo.py --pause     # press Enter between steps
```

The ops console is at `http://localhost:8080/console` (admin token `prism-admin-demo`).

## What each step shows

| Step | What happens | What it proves |
|------|--------------|----------------|
| 1 | Health check | Both providers up, gateway healthy |
| 2 | Normal request with a team virtual key (`fast` alias) | Provider, cache status, fallback flag and cost come back as `x-prism-*` headers |
| 3 | Streaming request | Tokens arrive one at a time, ending with `[DONE]`, with no buffering |
| 4 | Semantic cache | Repeat and paraphrase hit at zero cost, a different intent misses, other teams never share entries |
| 5 | Smart routing (`auto` alias) | Hard prompts route to `smart`, easy ones to `fast`, with the reason in a header |
| 6 | Rate limiting | Free-tier key: 10 accepted, 20 rejected with 429 under 30 concurrent requests |
| 7 | Budgets | Over-budget request is rejected with 402 `budget_exceeded` |
| 8 | Live failover | Provider down, slow, then flaky: clients are still served via fallback and retries; traffic returns when the provider recovers |
| 9 | Cache statistics | Hits and money saved |
| 10 | Smoke test | 18 checks, 0 failures |

Each step asserts its own result, and the run ends with `ALL CHECKS PASSED`.

## Evidence

See `VERIFICATION_REPORT.md` for the automated test results (96 tests), the load-test accounting and the routing evaluation. CI runs the tests and the Docker stack on every push.
