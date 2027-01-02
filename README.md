# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8409
First observation: 2026-12-04T00:01:27.678000+00:00
Latest observation: 2027-01-02T07:31:31.873000+00:00
5-minute slots captured: 8409 of 8443 expected (99.6% coverage); missing: 34
Trigger sources: schedule=29, workflow_dispatch=8380

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8409 | 8400 | 9 | 8409 | 0 | 1 | 0 | 0.6202 |
| ETHUSDT | 8409 | 8400 | 9 | 8409 | 0 | 2 | 2 | 0.9951 |
| SOLUSDT | 8409 | 8400 | 9 | 8409 | 0 | 1 | 1 | 2.1416 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
