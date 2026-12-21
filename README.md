# F5 BIG-IP Automation

Ansible playbooks for common F5 BIG-IP work: upgrades, failover, health checks,
configuration sync, certificates, virtual servers and pools.

> **Test in a lab first.** These playbooks reboot devices, move traffic and
> overwrite boot volumes. They come with no warranty.

## Playbooks

Paths are relative to `playbooks/`.

| Playbook | What it does | Affects traffic? |
|---|---|---|
| `operations/health_check.yml` | Records version, failover state and virtual server/pool availability | No |
| `ltm_upgrades/upgrade_ltm.yml` | Upgrades standby LTM units | No, if a healthy active peer exists |
| `gtm_upgrades/upgrade_gtm.yml` | Upgrades BIG-IP DNS (GTM) units one at a time | **Yes** for units without an HA peer |
| `gtm_upgrades/gtm_sync_restore.yml` | Returns upgraded DNS units to their sync group | Changes DNS peers |
| `ssl_cert_renewals/certificate_report.yml` | Lists certificates that expire soon and where they are used | No |
| `ssl_cert_renewals/certificate_renew.yml` | Installs a renewed certificate and updates its client SSL profile | **Yes**, new connections use it at once |
| `vip_pool_changes/pool_member.yml` | Enables, disables or forces offline pool members | **Yes** |
| `vip_pool_changes/virtual_server.yml` | Creates, changes or removes virtual servers and pools | **Yes** |
| `asm_upgrades/upgrade_asm.yml` | Upgrades standby ASM / Advanced WAF units | No, if a healthy active peer exists |
| `ltm_upgrades/upgrade_vcmp_guest.yml` | Upgrades standby vCMP guests | No, if a healthy active peer exists |
| `operations/failover.yml` | Moves traffic from the active unit to its peer | **Yes** |
| `operations/failover_vcmp_guest.yml` | The same, for multi-slot vCMP guests | **Yes** |
| `operations/config_sync.yml` | Syncs the active unit's configuration to its device group | Changes peers |
| `operations/renew_license.yml` | Reactivates the license with the existing registration key | **Can** |
| `operations/apply_baseline.yml` | Applies optional banner, SSH, web interface and database settings | No |
| `operations/mac_masquerade.yml` | Adds a masquerade MAC address to a traffic group | **Can** |

See the [roadmap](docs/ROADMAP.md) for what is planned.

## Requirements

- A Linux, macOS or WSL control node. Ansible does not run natively on Windows.
- `ansible-core` 2.16 or later.
- `openssl` on the control node, for certificate renewal.
- HTTPS access from the control node to each BIG-IP management address.
- A BIG-IP account with the Administrator role.

## Set up

```bash
git clone https://github.com/sudaykumar/f5-bigip-automation.git
cd f5-bigip-automation
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml

# List your devices
cp inventory/hosts.yml.example inventory/hosts.yml

# Add credentials, then encrypt them
cp inventory/group_vars/bigip/vault.yml.example inventory/group_vars/bigip/vault.yml
ansible-vault encrypt inventory/group_vars/bigip/vault.yml
```

Edit both copied files before you continue. Git ignores them. Instead of a vault
file you can export `BIGIP_USERNAME` and `BIGIP_PASSWORD`, and leave out
`--ask-vault-pass` below.

Try the read-only playbook first:

```bash
ansible-playbook playbooks/operations/health_check.yml --ask-vault-pass
```

Run commands from the repository root. Limit any playbook to some devices with
`-l`, for example `-l ltm-01`.

## Upgrade an HA pair

Before you start:

- Copy the image to `/shared/images` on each device and verify its checksum.
- Check F5's supported upgrade path and the license service check date for your
  target version. Run `renew_license.yml` first if the license needs reactivating.
- Make sure the inactive boot volume is free. **It will be overwritten.**

```bash
# 1. Upgrade the standby unit. The active unit is skipped.
ansible-playbook playbooks/ltm_upgrades/upgrade_ltm.yml -l ltm --ask-vault-pass \
  -e bigip_upgrade_image=BIGIP-x.x.x-x.x.x.iso

# 2. Move traffic to the upgraded unit.
ansible-playbook playbooks/operations/failover.yml -l ltm --ask-vault-pass

# 3. Test your applications, then repeat step 1 for the other unit.

# 4. When both units run the same version, sync them.
ansible-playbook playbooks/operations/config_sync.yml -l ltm --ask-vault-pass
```

Do not sync while the units run different versions.

For each unit, the upgrade:

1. Checks the unit's state, the image and the target volume.
2. Records virtual server and pool availability.
3. Saves the configuration and creates a UCS backup on the device.
4. Isolates the unit from traffic (not for ASM).
5. Installs the image, reboots and checks the active volume.
6. Verifies the configuration, then returns the unit to service.
7. Fails if a virtual server or pool that was available before no longer is.

If a step fails, the playbook stops, shows the device's error and tells you how to
end the isolation. To roll back, boot the previous volume, for example
`tmsh reboot volume HD1.1`.

## Upgrade BIG-IP DNS (GTM)

This follows F5 article [K11661449](https://my.f5.com/manage/s/article/K11661449).
Read it first. The examples use a `gtm` inventory group.

```bash
# 1. Upgrade the standby units. For units without an HA pair, use
#    -l with one unit and add: -e bigip_upgrade_require_standby=false
ansible-playbook playbooks/gtm_upgrades/upgrade_gtm.yml -l gtm --ask-vault-pass \
  -e bigip_upgrade_image=BIGIP-x.x.x-x.x.x.iso

# 2. For an HA pair, move traffic with failover.yml. Then repeat step 1 for the
#    other units, and update big3d on every BIG-IP they monitor.

# 3. Return all units to the sync group.
ansible-playbook playbooks/gtm_upgrades/gtm_sync_restore.yml -l gtm --ask-vault-pass \
  -e bigip_gtm_sync_big3d_updated=true
```

Each upgraded unit stays in a temporary sync group until step 3, so do not change
the DNS configuration in between.

## Certificates

The report covers all partitions and is also saved as JSON and CSV in `reports/`:

```bash
ansible-playbook playbooks/ssl_cert_renewals/certificate_report.yml --ask-vault-pass \
  -e bigip_certificate_report_warning_days=60
```

To install a renewed certificate, use a new name so the old one stays available for
rollback. Keep the key file outside this repository.

```bash
ansible-playbook playbooks/ssl_cert_renewals/certificate_renew.yml -l ltm --ask-vault-pass \
  -e bigip_certificate_renew_cert_file=/secure/www.crt \
  -e bigip_certificate_renew_key_file=/secure/www.key \
  -e bigip_certificate_renew_name=www.example.com-2027 \
  -e bigip_certificate_renew_profile=www_clientssl \
  -e bigip_certificate_renew_hostname=www.example.com
```

It stops before changing anything if the key does not match, the certificate expires
within 30 days, or the host name is wrong. If the certificate needs intermediate
certificates, also set `bigip_certificate_renew_chain_file` and
`bigip_certificate_renew_chain_name`. Without them, the profile's current chain is
removed.

## Pools and virtual servers

Take a server out for maintenance and wait for its connections to end:

```bash
ansible-playbook playbooks/vip_pool_changes/pool_member.yml -l ltm --ask-vault-pass \
  -e bigip_pool_member_pool=/Common/web_pool \
  -e '{"bigip_pool_member_names": ["192.0.2.101:80"]}' \
  -e bigip_pool_member_state=disabled \
  -e bigip_pool_member_wait_for_drain=true
```

Use `bigip_pool_member_state=enabled` to put it back. The playbook refuses to
disable the last available member.

To create, change or remove virtual servers, copy
[examples/applications.yml](examples/applications.yml), edit it and run:

```bash
ansible-playbook playbooks/vip_pool_changes/virtual_server.yml -l ltm --ask-vault-pass \
  -e @my-applications.yml
```

Certificate, pool and virtual server changes are made on the active unit only. Run
`config_sync.yml` afterwards.

## Compare health before and after a change

```bash
ansible-playbook playbooks/operations/health_check.yml -l ltm-01 --ask-vault-pass \
  -e bigip_health_check_label=before

ansible-playbook playbooks/operations/health_check.yml -l ltm-01 --ask-vault-pass \
  -e bigip_health_check_label=after \
  -e bigip_health_check_baseline_file="$PWD/reports/ltm-01-before.json"
```

## Common settings

Set these in `inventory/group_vars/bigip/main.yml` or with `-e`. Every option is
described in `roles/<role>/defaults/main.yml`.

| Variable | Default | Purpose |
|---|---|---|
| `bigip_validate_certs` | `true` | Set to `false` only for self-signed certificates |
| `bigip_port` | `443` | Management port |
| `bigip_upgrade_image` | none | ISO file name (required for upgrades) |
| `bigip_upgrade_volume` | first inactive | Volume to install on |
| `bigip_upgrade_image_source` | `local` | `vcmp_host` when the image is on the vCMP host |
| `bigip_upgrade_require_standby` | `true` | Set to `false` for standalone devices |
| `bigip_upgrade_fetch_ucs` | `false` | Copy the UCS backup to the control node |
| `bigip_upgrade_apply_baseline` | `false` | Run the baseline role after the upgrade |
| `bigip_config_sync_device_group` | detected | Needed if there are several sync-failover groups |
| `bigip_certificate_report_warning_days` | `30` | Report certificates that expire within this many days |
| `bigip_license_accept_eula` | `false` | Must be `true` to renew a license |

## Limitations

- Check mode (`--check`) is not supported, because `bigip_command` returns no
  output in that mode.
- The certificate report shows only the first certificate of a client SSL profile
  that has several, and does not check server SSL profiles.
- Certificate renewal does not support profiles with several certificates.
- vCMP playbooks do not apply to rSeries or VELOS tenants. Use `upgrade_ltm.yml`
  for a tenant's BIG-IP software. F5OS itself is not covered.
- UCS files and reports can contain sensitive data. Git ignores `backups/` and
  `reports/`.

## AWX / Automation Controller

`awx/job_templates.yml` has example job templates. Your inventory needs a `bigip`
group, and the credential must supply `bigip_username` and `bigip_password`.

## More

- [Roadmap](docs/ROADMAP.md): planned automation
- License: [Apache 2.0](LICENSE)
- Author: Uday Kumar Soma
- First developed in 2023 and rewritten in 2026. The 2023 commits have some names and
  email addresses replaced.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or
supported by F5, Inc. F5, BIG-IP and related names are trademarks of F5, Inc. and
are used here only to identify the products this project works with.

This project does not include F5 software, images or license files. You need your
own F5 licenses and support agreement.
