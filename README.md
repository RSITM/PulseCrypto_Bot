# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8346
First observation: 2026-11-03T00:01:23.104000+00:00
Latest observation: 2026-12-02T02:41:08.601000+00:00
5-minute slots captured: 8346 of 8385 expected (99.53% coverage); missing: 39
Trigger sources: schedule=36, workflow_dispatch=8310

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8346 | 8339 | 6 | 8345 | 0 | 0 | 0 | 0.0943 |
| ETHUSDT | 8346 | 8340 | 6 | 8346 | 0 | 0 | 0 | 0.5153 |
| SOLUSDT | 8346 | 8340 | 6 | 8346 | 0 | 1 | 1 | 1.8238 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
