# Roadmap

## Tools

| Tool | Use it for |
|---|---|
| Ansible with `f5networks.f5_modules` | Step-by-step operations: upgrades, failover, checks, certificates |
| AS3 (Application Services 3) | Complete application definitions: virtual server, pool, monitors, TLS |
| Ansible with `f5networks.f5os` | rSeries and VELOS: F5OS upgrades, tenants, interfaces |
| Python with the iControl REST API | Reports and logic that is awkward in Ansible |

Manage each application with either AS3 or individual modules, not both. AS3
overwrites changes made to its objects by other means.

## Available now

LTM, ASM and vCMP guest upgrades, failover, health checks, configuration sync,
license reactivation, configuration baseline and MAC masquerading.

## Planned

| Priority | Playbook | Purpose |
|---|---|---|
| 1 | `operations/backup.yml` | Scheduled UCS backups with retention |
| 1 | `ssl_cert_renewals/certificate_report.yml` | List certificates that expire soon, and where they are used |
| 1 | `ssl_cert_renewals/certificate_renew.yml` | Import a certificate and key, update the client SSL profile, verify |
| 1 | `vip_pool_changes/pool_member.yml` | Enable, disable or drain pool members for maintenance |
| 2 | `gtm_upgrades/upgrade_gtm.yml` | Upgrade BIG-IP DNS (GTM) units, with sync group and iQuery checks |
| 2 | `vip_pool_changes/virtual_server.yml` | Create, change or remove a virtual server, pool and monitor |
| 2 | `vip_pool_changes/as3_deploy.yml` | Deploy AS3 declarations stored in Git |
| 2 | `ltm_upgrades/upgrade_ha_pair.yml` | Upgrade both units in one run, with approval before failover |
| 2 | `operations/image_upload.yml` | Copy an image to the device and verify its checksum |
| 2 | `operations/rollback.yml` | Boot the previous volume and check health |
| 3 | `waf_policy.yml` | Export, import and apply ASM / Advanced WAF policies |
| 3 | `waf_signatures.yml` | Update attack signatures |
| 3 | `irule_deploy.yml` | Deploy iRules from Git |
| 3 | `dns_gtm.yml` | Manage wide IPs and GTM pools |
| 3 | `user_accounts.yml` | Manage local accounts and rotate passwords |
| 3 | `compliance_audit.yml` | Report differences from the configuration baseline |
| 3 | `unused_objects_report.yml` | List unused pools, nodes, profiles and certificates |
| 4 | `upgrade_f5os.yml` | Upgrade F5OS on rSeries and VELOS |
| 4 | `f5os_tenant.yml` | Create and manage BIG-IP tenants |
