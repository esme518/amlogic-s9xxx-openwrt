# N1 (S905D) Customization Notes

This branch (`s905d_n1_2026`) maintains Phicomm N1 (Amlogic S905D) ImmortalWrt 25.12 builds on top of upstream `main` (`ophub/amlogic-s9xxx-openwrt`).

## Scope & Footprint
- Keep all upstream files untouched so diffing and rebasing remain conflict-free.
- Limit customizations to:
  - `.github/workflows/build-openwrt-system-image-n1.yml`
  - `config/immortalwrt_openwrt-25.12/` and symlink `config/immortalwrt_rel`
  - `files/`
  - `AGENTS.md`, `.gitattributes`

## Upstream Sync & Provenance Map
Even though all custom files are newly added (0 Git conflicts), several are derived from upstream templates. When syncing with upstream `main`:

1. **Sync safely**: Update `main` from upstream, then check the divergence before rebasing. Upstream has rewritten Git history in the past; if `git merge-base` points further back than expected, replay only custom commits via `git rebase --onto origin/main <previous-upstream-base>` or cherry-pick onto a fresh branch from `origin/main`.
2. **Diff and port template updates** for derived files:

| Custom file | Upstream origin / template | What to check on sync |
| :--- | :--- | :--- |
| `.github/workflows/build-openwrt-system-image-n1.yml` | `.github/workflows/build-openwrt-system-image.yml` | Runner OS, dependency URL, virtual disk setup, `action.yml` inputs, ccache, upload action, board options |
| `config/immortalwrt_openwrt-25.12/diy-part1.sh` & `diy-part2.sh` | `config/immortalwrt_master/diy-part1.sh` & `diy-part2.sh` | IP override, `openwrt_release` fields, ccache config, `luci-app-amlogic` clone |
| `files/etc/config/amlogic` | `make-openwrt/openwrt-files/common-files/etc/config/amlogic` | Newly added UCI options (keep custom `amlogic_firmware_repo` and N1 CPU `500000`–`1512000`) |
| `config/immortalwrt_openwrt-25.12/feeds.conf.default` | `immortalwrt/immortalwrt` (`openwrt-25.12` branch) `feeds.conf.default` | Added/removed feeds when bumping ImmortalWrt branch |

Standalone N1-only files (no upstream template): `config/immortalwrt_openwrt-25.12/config`, `config/immortalwrt_rel`, `files/etc/config/{firewall,network}`, `files/etc/modprobe.d/blacklist-n1-unused.conf`, `files/etc/modules.d/90-bbr`, `files/etc/sysctl.d/99-n1-proxy.conf`, `files/etc/uci-defaults/99-n1-init`, `files/usr/sbin/n1-setup`.

## Build & Packaging Invariants
- **Native Go toolchain**: Do not replace `feeds/packages/lang/golang` in `diy-part2.sh`. ImmortalWrt `openwrt-25.12` ships multi-version Go (`1.26` + `1.27`), and `xray-core` / `tailscale` require `golang1.27/host`.
- **GNU `tar`**: Keep `CONFIG_PACKAGE_xz-utils=y` alongside `CONFIG_PACKAGE_tar=y`; without `xz-utils`, Kconfig silently drops GNU `tar`.
- **Avoid Rust/LLVM host builds**: Keep `CONFIG_RUBY_ENABLE_YJIT=n` and `CONFIG_PACKAGE_luci-app-passwall_INCLUDE_Shadowsocks_Rust_{Client,Server}=n` unless Rust components are explicitly needed (upstream disables `download-ci-llvm` and `rustc` CI LLVM returns 404).
- **Custom files overlay**: Keep `openwrt_files: files` in the packaging step so `files/etc/config/*` takes precedence over upstream `common-files`.
- **Release tag builds**: `immortalwrt_rel` auto-resolves the latest `v25.12.x` tag while `feeds.conf.default` keeps feeds on `openwrt-25.12`. To pin the matching kernel version, inspect `target/linux/generic/kernel-6.12` at that tag and set `openwrt_kernel` + `auto_kernel=false`.
- **Post-install scripts**: Avoid patching upstream `openwrt-tf` or `openwrt-install-amlogic`. Put first-boot persistent tweaks in `files/etc/uci-defaults/99-n1-init` and post-eMMC interactive setup in `files/usr/sbin/n1-setup`.

## Cross-Platform Git Hygiene
- Preserve LF line endings on all scripts and OpenWrt configs (enforced by `.gitattributes`).
- Do not overwrite or replace the `config/immortalwrt_rel` symlink when working on Windows without `core.symlinks=true`.
