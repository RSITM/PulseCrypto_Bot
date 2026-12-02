# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8337
First observation: 2026-11-03T00:01:23.104000+00:00
Latest observation: 2026-12-02T01:56:28.450000+00:00
5-minute slots captured: 8337 of 8376 expected (99.53% coverage); missing: 39
Trigger sources: schedule=35, workflow_dispatch=8302

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8337 | 8330 | 6 | 8336 | 0 | 0 | 0 | 0.0944 |
| ETHUSDT | 8337 | 8331 | 6 | 8337 | 0 | 0 | 0 | 0.5152 |
| SOLUSDT | 8337 | 8331 | 6 | 8337 | 0 | 1 | 1 | 1.8238 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
