# Task 2 — replace five draft lines
1. Downsizing the 3 nodes from 4 vCPU / 16 GiB to 2 vCPU / 8 GiB leaves two surviving nodes with 3 vCPU / 12 GiB allocatable capacity after the 0.5 vCPU / 2 GiB per-node system allowance, safely covering the 1.5 vCPU / 3 GiB peak aggregate workload if one node fails.
2. Reducing per-node boot disk from 100 GiB to 50 GiB retains 15 GiB of headroom per node above the 35 GiB boot footprint while keeping the 3-node count, us-central1 region, runtime, SQL HA, and service scope unchanged.
3. Under fixed illustrative pricing (730 hours/node/month), the baseline monthly total is USD 420.00 (USD 300.00 nodes + USD 30.00 disks + USD 80.00 SQL + USD 10.00 storage) compared to a candidate monthly total of USD 285.00 (USD 180.00 nodes + USD 15.00 disks + USD 80.00 SQL + USD 10.00 storage).
4. This right-sizing yields an illustrative saving of USD 135.00/month, which is 32.14% of the USD 420.00 baseline total.
5. These figures use fixed synthetic teaching rates rather than live GCP pricing or measured production savings, exclude network/tax/observability/backup costs, require new disk replacement/migration (since Persistent Disks cannot shrink in place), and must be validated with real allocatable resource, latency/load, failover, and disk performance tests.

