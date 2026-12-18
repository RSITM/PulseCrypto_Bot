# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8502
First observation: 2026-11-19T00:01:26.692000+00:00
Latest observation: 2026-12-18T13:36:31.148000+00:00
5-minute slots captured: 8502 of 8516 expected (99.84% coverage); missing: 14
Trigger sources: schedule=28, workflow_dispatch=8474

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8502 | 8496 | 5 | 8501 | 0 | 0 | 0 | 0.5671 |
| ETHUSDT | 8502 | 8497 | 5 | 8502 | 0 | 0 | 0 | 0.9008 |
| SOLUSDT | 8502 | 8497 | 5 | 8502 | 0 | 1 | 1 | 2.1775 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
