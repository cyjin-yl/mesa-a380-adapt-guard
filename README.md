# Mesa WSI: NULL-swapchain guard for `wsi_common_acquire_next_image2()`

> **Authored by an LLM (Qwen)**, with the owner directing. **USE AT YOUR OWN RISK.**
> Source-only patch: dry-run verified to apply cleanly against pristine Mesa 26.2.8 source;
> **not yet built or hardware-tested.** Back up your system before installing.

## What problem it solves

On Fedora 45 / Mesa 26.2.8 / Intel Arc A380 (DG2, i915) / Wayland, maximizing (or otherwise
resizing) a window of a GTK4 app rendered with the Vulkan renderer — observed with `ptyxis`,
the default terminal — crashes the app with SIGSEGV. Eight identical cores on 2026-12-11:

```
kernel: ptyxis[...]: segfault at 2d0 ip ... in libvulkan_intel.so[125e82f,...]
#0  wsi_common_acquire_next_image2    (src/vulkan/wsi/wsi_common.c)   <- NULL + 0x2d0
#1  anv_AcquireNextImage2KHR
#2  wsi_AcquireNextImageKHR           (the vkAcquireNextImageKHR entry)
#3  gdk_vulkan_context_begin_frame    (GTK4 / GSk Vulkan renderer)
```

Root cause: the client (GTK4's GSk renderer, during a resize that recreates the swapchain)
calls `vkAcquireNextImageKHR` with `swapchain == VK_NULL_HANDLE`. Mesa converts the handle with
a direct pointer cast (`VK_FROM_HANDLE`), so `swapchain` is NULL, and
`wsi_common_acquire_next_image2()` dereferences `swapchain->acquire_next_image` (member offset
`0x2d0`) with no check → SEGV. The fault address being *exactly* `0x2d0` proves the handle was
0 (a dangling/freed handle would fault at a garbage address).

Passing a NULL/destroyed swapchain is undefined behavior per the Vulkan spec — but a driver
must never segfault the client on it. This patch returns `VK_ERROR_OUT_OF_DATE_KHR` instead,
so the client recreates the swapchain on the next frame and rendering recovers. The error code
matches what the WSI backends already return for a retired swapchain
(`wsi_wl_swapchain_acquire_next_image_{explicit,implicit}`: `chain->retired` →
`VK_ERROR_OUT_OF_DATE_KHR`).

The same unguarded pattern exists at 19 other `VK_FROM_HANDLE(wsi_swapchain, ...)` sites in
`wsi_common.c` (all listed in `call-sites.json`); no field crashes were observed at those
sites, so this patch guards only the proven crash site to stay minimal.

## Which Mesa version

- Diff is against pristine **26.2.8** (the Fedora 45 build) and dry-runs cleanly
  (`patch -p1 --dry-run`, zero rejects).
- `wsi_common_acquire_next_image2()` is byte-identical on upstream `main` (checked
  2026-12-12) — still unguarded there. The diff should apply to main unchanged; **not verified**.
- The fix is in common WSI code, so it benefits every Mesa WSI driver (ANV, radv, nouveau, …),
  not just ANV.

## The patch

- `patch/wsi-acquire-next-image-null.patch` — 1 hunk, 1 file. Applies with `patch -p1`
  from the mesa source root.

## Guarded sites

| File | Function | Line | Fix |
|---|---|---|---|
| `src/vulkan/wsi/wsi_common.c` | `wsi_common_acquire_next_image2` | 2284 | on NULL swapchain: return `VK_ERROR_OUT_OF_DATE_KHR` |

## Verification status

- [x] Crash signature + fault arithmetic analyzed (8 identical cores, 2026-12-11)
- [x] Handle semantics confirmed (`VK_FROM_HANDLE` = direct cast; fault at exactly `0x2d0`
      ⇒ the handle was `VK_NULL_HANDLE`, not a freed pointer)
- [x] Both acquire entries (`wsi_AcquireNextImageKHR` 1.1 and `wsi_AcquireNextImage2KHR`)
      funnel through the guarded common function
- [x] Patch dry-runs cleanly against pristine 26.2.8
- [ ] Built (per the owner's mesa build pipeline)
- [ ] Hardware-tested (ptyxis maximize + resize after rebuild)
- [ ] Upstream report filed (GitLab mesa/mesa + Fedora bugzilla)