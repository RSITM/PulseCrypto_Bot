# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8317
First observation: 2026-11-03T00:01:23.104000+00:00
Latest observation: 2026-12-02T00:16:39.271000+00:00
5-minute slots captured: 8317 of 8356 expected (99.53% coverage); missing: 39
Trigger sources: schedule=35, workflow_dispatch=8282

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8317 | 8310 | 6 | 8316 | 0 | 0 | 0 | 0.0945 |
| ETHUSDT | 8317 | 8311 | 6 | 8317 | 0 | 0 | 0 | 0.5151 |
| SOLUSDT | 8317 | 8311 | 6 | 8317 | 0 | 1 | 1 | 1.8233 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
