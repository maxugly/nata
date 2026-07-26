
## 2024-05-18 - Eliminating kzalloc in Kernel Hotpaths
**Learning:** Using `kzalloc` inside a highly active network data path (`sim_tx_packet` and `sim_rx_one_packet`) causes significant overhead, introducing unnecessary memory allocation/deallocation latency and fragmentation.
**Action:** Always attempt to read/write directly to destination buffers or shared memory (e.g., using direct `memcpy` instead of intermediate allocated buffers) when in the hotpath of kernel modules, especially for high-frequency operations like packet processing.
## 2026-07-26 - NAPI Allocator for sk_buff
**Learning:** The generic `dev_alloc_skb` does not use per-CPU caches, which creates contention and hurts performance in a polling RX path. `napi_alloc_skb` is a much faster alternative for NAPI contexts.
**Action:** When working on RX paths inside `napi_struct` context, always use `napi_alloc_skb` instead of `dev_alloc_skb`. Also, ensure manual alignment (like `skb_reserve`) is dropped because `napi_alloc_skb` handles `NET_IP_ALIGN` automatically.
