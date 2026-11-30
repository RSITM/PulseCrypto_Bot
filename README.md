# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8437
First observation: 2026-11-01T00:01:34.489000+00:00
Latest observation: 2026-11-30T10:16:34.796000+00:00
5-minute slots captured: 8437 of 8476 expected (99.54% coverage); missing: 39
Trigger sources: schedule=36, workflow_dispatch=8401

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8437 | 8429 | 7 | 8436 | 0 | 0 | 0 | 0.0911 |
| ETHUSDT | 8437 | 8430 | 7 | 8437 | 0 | 0 | 0 | 0.4891 |
| SOLUSDT | 8437 | 8430 | 7 | 8437 | 0 | 0 | 0 | 1.8015 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
