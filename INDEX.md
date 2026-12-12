# Debian-Systemd-Example-Services — Service Index

| Script ID | Submodule Directory | Action | Subsystem | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| `CFG-0101.001` | `submodules/CFG-0101.001-sysctl-hardening` | Configure | Kernel & Hardware | `procps, sed, coreutils, systemd` |
| `CFG-0201.001` | `submodules/CFG-0201.001-apparmor-hardening` | Configure | Boot & Init (systemd) | `apparmor, apparmor-utils, auditd, systemd, coreutils, grep` |
| `AUD-0202.001` | `submodules/AUD-0202.001-systemd-unit-audit` | Audit | Boot & Init (systemd) | `systemd, coreutils` |
| `AUD-0301.001` | `submodules/AUD-0301.001-lvm-capacity` | Audit | Storage & Filesystems | `lvm2, gawk, coreutils, systemd` |
| `MNT-0302.001` | `submodules/MNT-0302.001-tmpfiles-cleanup` | Maintenance | Storage & Filesystems | `systemd, coreutils, gawk` |
| `CFG-0401.001` | `submodules/CFG-0401.001-sudoers-policy` | Configure | Users, Groups & Auth | `sudo, coreutils, systemd` |
| `CFG-0402.001` | `submodules/CFG-0402.001-polkit-rules` | Configure | Users, Groups & Auth | `polkitd, gawk, coreutils, grep, systemd` |
| `CFG-0501.001` | `submodules/CFG-0501.001-wireguard-audit` | Configure | Networking & DNS | `wireguard-tools, iproute2, coreutils, systemd` |
| `CFG-0601.001` | `submodules/CFG-0601.001-nftables-baseline` | Configure | Firewall & Packet Filter | `nftables, systemd, coreutils, grep` |
| `CFG-0701.001` | `submodules/CFG-0701.001-unattended-upgrades` | Configure | Packages & Patching | `unattended-upgrades, apt-listchanges, apt, coreutils, systemd` |
| `MNT-0801.001` | `submodules/MNT-0801.001-journald-retention-watchdog` | Maintenance | Logs & Telemetry | `systemd, coreutils` |
| `CFG-0802.001` | `submodules/CFG-0802.001-auditd-baseline` | Configure | Logs & Telemetry | `auditd, audispd-plugins, coreutils, gawk, systemd` |
