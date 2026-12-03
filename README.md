**Stele — Apple Silicon macOS on x86-64 PCs**

Stele is an experimental project that runs **ARM64 macOS on x86-64 hardware** by translating ARM64 code into x86-64 instructions and modelling the Apple M2 hardware macOS expects.

Its foundation is **NK, my Rust kernel, combined with LKL—the Linux Kernel Library**. NK provides the host environment, while LKL brings unmodified Linux drivers into the kernel. Device bridges connect the emulated Apple hardware to Linux-backed hardware interfaces.

**Why Linux drivers?**

One of the biggest obstacles facing Hackintoshes is **hardware compatibility**. Booting macOS is only part of the problem: storage, networking, audio and graphics also need working drivers.

Stele's approach is to **bridge macOS-facing devices to Linux's driver support**, reducing the need to write and maintain a separate macOS driver (kext) for every PC component. The goal is a bridge per device class, with Linux handling the underlying hardware.

This is an architecture for expanding compatibility as bridges are implemented, not a claim that every Linux-supported device already works.

**Why target Apple Silicon macOS?**

Native x86-64 macOS execution avoids ARM translation overhead. Its long-term limitation is dependence on Intel-compatible macOS kernels, drivers and system components.

Stele instead targets **the Apple Silicon platform**, accepting translation overhead to pursue compatibility beyond the Intel transition. Future releases will still require updates to the translator and hardware models.

Compared with a standalone translator and custom PC drivers, Stele's main architectural change is **NK + LKL as the hardware foundation**: preserve the Apple-facing platform, and bridge it to Linux's driver ecosystem.


**How does Stele differ?**

- **Compared with native x86-64 boot approaches:** Stele accepts translation overhead in exchange for targeting Apple Silicon macOS rather than depending on Intel builds.
- **Compared with standalone translation projects:** Stele builds on an existing translator and Apple hardware model, with its main architectural change being the move toward **NK + LKL for host hardware support**.
- **Compared with traditional Hackintoshes:** Stele aims to move PC hardware compatibility into Linux-backed device bridges, reducing dependence on macOS-specific drivers and narrowly supported components.

**Current status**

Stele **reaches the macOS desktop in QEMU, with full Metal support.**

Current reported performance is approximately **37.8% of native performance in testing**. Further translator and runtime optimizations are intended to improve that figure; results depend on the workload and test configuration.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/514adbc5-c2e1-4ebb-adef-8428a2f5397a" />

**Stele remains experimental.** Desktop boot in QEMU is a milestone toward broader PC support, with hardware enablement, compatibility and performance still under development.


