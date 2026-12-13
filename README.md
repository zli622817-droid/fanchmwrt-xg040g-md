# fanchmwrt-xg040g-md

GitHub Actions build of FanchmWrt (snapshot / fanchmwrt-26.11) for Nokia XG-040G-MD
(airoha AN7581), with OpenClash and luci-theme-carbon set as default theme.

Push a commit or run the workflow manually; images land in the release `build-<run>`.

Targets built:
- `nokia_xg-040g-md` (stock partition layout): sysupgrade.bin + factory-kernel.bin + factory-rootfs.bin
- `nokia_xg-040g-md-ubi` (UBI layout): sysupgrade.itb
