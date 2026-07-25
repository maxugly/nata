
## 2024-05-18 - Eliminating kzalloc in Kernel Hotpaths
**Learning:** Using `kzalloc` inside a highly active network data path (`sim_tx_packet` and `sim_rx_one_packet`) causes significant overhead, introducing unnecessary memory allocation/deallocation latency and fragmentation.
**Action:** Always attempt to read/write directly to destination buffers or shared memory (e.g., using direct `memcpy` instead of intermediate allocated buffers) when in the hotpath of kernel modules, especially for high-frequency operations like packet processing.

## 2024-05-19 - NAPI-specific allocators for performance
**Learning:** Using `dev_alloc_skb` in the NAPI polling context misses out on per-CPU caches.
**Action:** Always use NAPI-specific allocators (e.g., `napi_alloc_skb`) instead of generic slab allocators (e.g., `dev_alloc_skb`) in RX paths.
