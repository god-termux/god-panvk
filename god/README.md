# God PanVK

Fork of [zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android):
the open Mesa PanVK Vulkan driver for Android phones with a Mali GPU and the vendor `mali_kbase` kernel driver.
This fork adds one patch for ordinary apps and is the driver inside
[God Terminal](https://github.com/god-termux/god-termux). The original README is in the root of this repository.

## What the patch changes

- Frames are drawn straight into the window's buffers instead of being copied by the CPU, with the right colours.
- About 10 MB less GPU memory in our app (28 → 18 MB without the window's buffers): two heaps that nothing uses on
  Valhall v9 are gone, and command buffers get memory when they are recorded.
- Images imported from another process (dma-buf) are not cleaned from the CPU cache before every submit:
  6.8 → 2.7 ms of CPU time per frame with such a window. Whoever writes a dma-buf with the CPU must use
  `DMA_BUF_IOCTL_SYNC`.
- A job that the kernel did not accept is reported as `VK_ERROR_DEVICE_LOST`, and its frame is not shown.
- The window is given back properly after the fallback that copies frames.

Measured in God Terminal on one phone (Mali-G57 MC2, Valhall v9). **Nothing else is tested.** This is not a conformant
Vulkan driver.

## Using it

`libvulkan_panfrost.so` from [Releases](../../../releases) is an ICD for arm64 Android. An app opens it with `dlopen` and
gets the entry points from `vk_icdGetInstanceProcAddr`; see
[own_driver.rs](https://github.com/god-termux/god-termux/blob/arch-linux-arm/app-rust/vendor/gpui-pre-wgpu/src/own_driver.rs).
It does not replace the system driver and needs no root.

## Building

1. Mesa at `3d8cf514edb55209111fbda3dbc6d6cb48717af0`, then `git apply patches/mesa-27/000[1-689]-*.patch` of this repository
   (see `patches/mesa-27/README.md`).
2. `patch -p1 < god/god-panvk.patch` in the Mesa folder.
3. `god/build.sh` (the variables it needs are described at its top).

## Licence

Mesa and its patches, including `god-panvk.patch`, are MIT. See [NOTICE.md](../NOTICE.md) for the sources of the kbase
patches and for the kernel headers (GPL-2.0 WITH Linux-syscall-note).
