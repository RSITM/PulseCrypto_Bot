# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8559
First observation: 2026-11-02T00:01:33.750000+00:00
Latest observation: 2026-12-01T20:31:36.180000+00:00
5-minute slots captured: 8559 of 8599 expected (99.53% coverage); missing: 40
Trigger sources: schedule=35, workflow_dispatch=8524

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8559 | 8551 | 7 | 8558 | 0 | 0 | 0 | 0.0937 |
| ETHUSDT | 8559 | 8552 | 7 | 8559 | 0 | 0 | 0 | 0.5076 |
| SOLUSDT | 8559 | 8552 | 7 | 8559 | 0 | 1 | 1 | 1.8183 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
