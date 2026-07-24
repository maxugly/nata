
## 2024-05-18 - Eliminating kzalloc in Kernel Hotpaths
**Learning:** Using `kzalloc` inside a highly active network data path (`sim_tx_packet` and `sim_rx_one_packet`) causes significant overhead, introducing unnecessary memory allocation/deallocation latency and fragmentation.
**Action:** Always attempt to read/write directly to destination buffers or shared memory (e.g., using direct `memcpy` instead of intermediate allocated buffers) when in the hotpath of kernel modules, especially for high-frequency operations like packet processing.

## 2024-05-19 - NAPI Polling Context SKB Allocation
**Learning:** Using `dev_alloc_skb` within a NAPI polling context bypasses per-CPU cache optimizations, increasing memory allocation latency for SKBs.
**Action:** Use `napi_alloc_skb` instead of `dev_alloc_skb` or `netdev_alloc_skb` when allocating buffers inside `napi_poll` or functions called directly from it, to leverage per-CPU caches and improve RX path performance.
