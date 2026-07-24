## 2024-07-14 - [Kernel Panic via Malformed NATA Packets]
**Vulnerability:** The NATA virtual network driver's RX handler (`sim_rx_one_packet`) only checked for empty packets (`hdr.len == 0`), allowing packets smaller than an Ethernet header (1-13 bytes) to be passed to `eth_type_trans()`.
**Learning:** `eth_type_trans()` unconditionally pulls `ETH_HLEN` (14 bytes) from the skb. Passing a smaller packet causes a negative length wrap-around and an out-of-bounds memory read, leading to a direct kernel panic. Additionally, `nata_ioctl` was using `spin_lock` instead of `spin_lock_bh` in process context, introducing a local deadlock risk.
**Prevention:** Always validate that incoming raw network frames from untrusted sources are at least `ETH_HLEN` bytes before injecting them into the kernel network stack. In kernel drivers, always use `spin_lock_bh` when locking data shared with softirq contexts (like network transmission).

## 2026-07-24 - [Missing Capability Checks in Ioctl Handlers]
**Vulnerability:** The NATA control device (`/dev/nata_ctl`) allowed any user with write access (e.g., via the `netdev` group) to execute privileged operations like `NATA_IOC_BIND` and `NATA_IOC_UNBIND`.
**Learning:** While the character device had group permissions (`0660`), this is insufficient for operations that reconfigure system-level resources. Device file permissions only gate access to the `open()` syscall; specific ioctls must enforce capability checks to prevent privilege escalation.
**Prevention:** Always use `capable(CAP_NET_ADMIN)` or similar appropriate capability checks in kernel ioctl handlers for any operation that alters system state, network configuration, or bindings, regardless of the device node permissions.
