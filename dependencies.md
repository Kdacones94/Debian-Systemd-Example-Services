# Compiled Project Package Dependencies (`dependencies.md`)

* **Superproject:** `https://github.com/Kdacones94/Debian-Systemd-Example-Services.git`
* **Generated (UTC):** `2026-12-12T01:01:44Z`

## 1. Per-Submodule Package Matrix

| Script ID | Submodule Directory | Direct Debian Packages |
| :--- | :--- | :--- |
| `CFG-0101.001` | `submodules/CFG-0101.001-sysctl-hardening` | `procps, sed, coreutils, systemd` |
| `CFG-0201.001` | `submodules/CFG-0201.001-apparmor-hardening` | `apparmor, apparmor-utils, auditd, systemd, coreutils, grep` |
| `AUD-0202.001` | `submodules/AUD-0202.001-systemd-unit-audit` | `systemd, coreutils` |
| `AUD-0301.001` | `submodules/AUD-0301.001-lvm-capacity` | `lvm2, gawk, coreutils, systemd` |
| `MNT-0302.001` | `submodules/MNT-0302.001-tmpfiles-cleanup` | `systemd, coreutils, gawk` |
| `CFG-0401.001` | `submodules/CFG-0401.001-sudoers-policy` | `sudo, coreutils, systemd` |
| `CFG-0402.001` | `submodules/CFG-0402.001-polkit-rules` | `polkitd, gawk, coreutils, grep, systemd` |
| `CFG-0501.001` | `submodules/CFG-0501.001-wireguard-audit` | `wireguard-tools, iproute2, coreutils, systemd` |
| `CFG-0601.001` | `submodules/CFG-0601.001-nftables-baseline` | `nftables, systemd, coreutils, grep` |
| `CFG-0701.001` | `submodules/CFG-0701.001-unattended-upgrades` | `unattended-upgrades, apt-listchanges, apt, coreutils, systemd` |
| `MNT-0801.001` | `submodules/MNT-0801.001-journald-retention-watchdog` | `systemd, coreutils` |
| `CFG-0802.001` | `submodules/CFG-0802.001-auditd-baseline` | `auditd, audispd-plugins, coreutils, gawk, systemd` |

## 2. Unique Debian Packages Across Submodules

| Package | Required By Submodule(s) |
| :--- | :--- |
| `apparmor` | `CFG-0201.001` |
| `apparmor-utils` | `CFG-0201.001` |
| `apt` | `CFG-0701.001` |
| `apt-listchanges` | `CFG-0701.001` |
| `audispd-plugins` | `CFG-0802.001` |
| `auditd` | `CFG-0201.001, CFG-0802.001` |
| `coreutils` | `CFG-0101.001, CFG-0201.001, AUD-0202.001, AUD-0301.001, MNT-0302.001, CFG-0401.001, CFG-0402.001, CFG-0501.001, CFG-0601.001, CFG-0701.001, MNT-0801.001, CFG-0802.001` |
| `gawk` | `AUD-0301.001, MNT-0302.001, CFG-0402.001, CFG-0802.001` |
| `grep` | `CFG-0201.001, CFG-0402.001, CFG-0601.001` |
| `iproute2` | `CFG-0501.001` |
| `lvm2` | `AUD-0301.001` |
| `nftables` | `CFG-0601.001` |
| `polkitd` | `CFG-0402.001` |
| `procps` | `CFG-0101.001` |
| `sed` | `CFG-0101.001` |
| `sudo` | `CFG-0401.001` |
| `systemd` | `CFG-0101.001, CFG-0201.001, AUD-0202.001, AUD-0301.001, MNT-0302.001, CFG-0401.001, CFG-0402.001, CFG-0501.001, CFG-0601.001, CFG-0701.001, MNT-0801.001, CFG-0802.001` |
| `unattended-upgrades` | `CFG-0701.001` |
| `wireguard-tools` | `CFG-0501.001` |
