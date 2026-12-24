# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8396
First observation: 2026-11-25T00:01:24.784000+00:00
Latest observation: 2026-12-24T06:01:41.879000+00:00
5-minute slots captured: 8396 of 8425 expected (99.66% coverage); missing: 29
Trigger sources: schedule=28, workflow_dispatch=8368

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8396 | 8388 | 7 | 8395 | 0 | 0 | 0 | 0.6306 |
| ETHUSDT | 8396 | 8389 | 7 | 8396 | 0 | 2 | 1 | 0.9788 |
| SOLUSDT | 8396 | 8389 | 7 | 8396 | 0 | 2 | 2 | 2.1547 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
