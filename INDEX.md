# Debian Systemd Example Services — Superproject Index

* **Repository:** `https://github.com/Kdacones94/Debian-Systemd-Example-Services.git`
* **Last Re-Indexed (UTC):** `2027-01-01T13:42:51Z`

| Script ID | Submodule Directory | Name | Action | Subsystem | Package Dependencies | Path |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `AUD-0202.001` | `submodules/AUD-0202.001-systemd-unit-audit` | systemd-unit-audit | Audit | Boot & Init (systemd) | `systemd, coreutils` | `submodules/AUD-0202.001-systemd-unit-audit/bin/AUD-0202.001-systemd-unit-audit.sh` |
| `AUD-0301.001` | `submodules/AUD-0301.001-lvm-capacity` | lvm-capacity | Audit | Storage & Filesystems | `lvm2, gawk, coreutils, systemd` | `submodules/AUD-0301.001-lvm-capacity/bin/AUD-0301.001-lvm-capacity.sh` |
| `CFG-0101.001` | `submodules/CFG-0101.001-sysctl-hardening` | sysctl-hardening | Configure | Kernel & Hardware | `procps, sed, coreutils, systemd` | `submodules/CFG-0101.001-sysctl-hardening/bin/CFG-0101.001-sysctl-hardening.sh` |
| `CFG-0201.001` | `submodules/CFG-0201.001-apparmor-hardening` | apparmor-hardening | Configure | Boot & Init (systemd) | `apparmor, apparmor-utils, auditd, systemd, coreutils, grep` | `submodules/CFG-0201.001-apparmor-hardening/bin/CFG-0201.001-apparmor-hardening.sh` |
| `CFG-0401.001` | `submodules/CFG-0401.001-sudoers-policy` | sudoers-policy | Configure | Users, Groups & Auth | `sudo, coreutils, systemd` | `submodules/CFG-0401.001-sudoers-policy/bin/CFG-0401.001-sudoers-policy.sh` |
| `CFG-0402.001` | `submodules/CFG-0402.001-polkit-rules` | polkit-rules | Configure | Users, Groups & Auth | `polkitd, gawk, coreutils, grep, systemd` | `submodules/CFG-0402.001-polkit-rules/bin/CFG-0402.001-polkit-rules.sh` |
| `CFG-0501.001` | `submodules/CFG-0501.001-wireguard-audit` | wireguard-audit | Configure | Networking & DNS | `wireguard-tools, iproute2, coreutils, systemd` | `submodules/CFG-0501.001-wireguard-audit/bin/CFG-0501.001-wireguard-audit.sh` |
| `CFG-0502.001` | `submodules/CFG-0502.001-chrony-ntp-hardening` | chrony-ntp-hardening | Configure | Networking & DNS | `chrony, apt, coreutils, systemd` | `submodules/CFG-0502.001-chrony-ntp-hardening/bin/CFG-0502.001-chrony-ntp-hardening.sh` |
| `CFG-0601.001` | `submodules/CFG-0601.001-nftables-baseline` | nftables-baseline | Configure | Firewall & Packet Filter | `nftables, systemd, coreutils, grep` | `submodules/CFG-0601.001-nftables-baseline/bin/CFG-0601.001-nftables-baseline.sh` |
| `CFG-0701.001` | `submodules/CFG-0701.001-unattended-upgrades` | unattended-upgrades | Configure | Packages & Patching | `unattended-upgrades, apt-listchanges, apt, coreutils, systemd` | `submodules/CFG-0701.001-unattended-upgrades/bin/CFG-0701.001-unattended-upgrades.sh` |
| `CFG-0802.001` | `submodules/CFG-0802.001-auditd-baseline` | auditd-baseline | Configure | Logs & Telemetry | `auditd, audispd-plugins, coreutils, gawk, systemd` | `submodules/CFG-0802.001-auditd-baseline/bin/CFG-0802.001-auditd-baseline.sh` |
| `MNT-0302.001` | `submodules/MNT-0302.001-tmpfiles-cleanup` | tmpfiles-cleanup | Maintenance | Storage & Filesystems | `systemd, coreutils, gawk` | `submodules/MNT-0302.001-tmpfiles-cleanup/bin/MNT-0302.001-tmpfiles-cleanup.sh` |
| `MNT-0801.001` | `submodules/MNT-0801.001-journald-retention-watchdog` | journald-retention-watchdog | Maintenance | Logs & Telemetry | `systemd, coreutils` | `submodules/MNT-0801.001-journald-retention-watchdog/bin/MNT-0801.001-journald-retention-watchdog.sh` |
