# GopFramebuffer

UEFI GOP framebuffer and MobileFramebuffer integration. The driver presents the firmware GOP framebuffer through the selected MobileFramebuffer ABI; board hooks supply display policy and scanout.

This tree is the iOS 16.7.16 (`20H392`) snapshot used by the OnePlus 8T port. `NativeLegacyDisplay.cpp` implements selector 74 with the 20H392 user-client dispatch, which passes `(index, count, key)` and has no mask argument. Official [UniXNU/GopFramebuffer](https://github.com/UniXNU/GopFramebuffer) at `9c23b508716d5aef18e2cbc319fcb7c8c1e00444` is a later tree: it adds `NativeDpuBackend.h` and extra tests, and it does not contain this 20H392 ABI.

Landed sources keep the official filenames that this snapshot already uses: `NativeGOPPresenter.cpp`, `NativeLegacyDisplay.cpp`, `NativeMobileDisplay.cpp`, the matching headers, and the `Test/` checks present in the snapshot. Official-only files from the later tree were not mixed in.

Build and interface details: [documentation](https://unixnu.com/drivers/gop-framebuffer). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
