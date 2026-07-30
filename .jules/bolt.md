
## 2024-05-18 - Eliminating kzalloc in Kernel Hotpaths
**Learning:** Using `kzalloc` inside a highly active network data path (`sim_tx_packet` and `sim_rx_one_packet`) causes significant overhead, introducing unnecessary memory allocation/deallocation latency and fragmentation.
**Action:** Always attempt to read/write directly to destination buffers or shared memory (e.g., using direct `memcpy` instead of intermediate allocated buffers) when in the hotpath of kernel modules, especially for high-frequency operations like packet processing.

## 2024-07-28 - NAPI Polling Context SKB Allocation
**Learning:** In NAPI polling context, `napi_alloc_skb` is preferred over generic `dev_alloc_skb`. `napi_alloc_skb` leverages per-CPU caches for efficiency in high-throughput network receive paths. Also, `napi_alloc_skb` automatically handles `NET_IP_ALIGN`, removing the need for manual `skb_reserve(skb, 2)`.
**Action:** Use `napi_alloc_skb(napi, len)` when allocating SKBs in a NAPI poll loop or SoftIRQ context, and remove manual alignment reserves.

## 2024-07-30 - Batching NAPI TX Wakeups
**Learning:** Calling producer wakeups (like `netif_wake_queue` / `nata_wake_tx_peer`) inside a spinlock and a polling loop causes severe lock contention overhead and CPU spikes.
**Action:** When implementing NAPI poll logic, set a flag during the poll loop when dequeuing succeeds, and call the wakeup function exactly once outside both the loop and the spinlock.
