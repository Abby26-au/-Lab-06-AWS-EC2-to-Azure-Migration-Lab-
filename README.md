# Lab 06: AWS EC2 to Azure Migration Lab

Cross-cloud migration of a Windows Server 2022 EC2 instance to Azure, built with **Terraform** and **Azure Migrate**. Discovery and assessment worked end to end; replication was blocked by an 8-physical-core requirement that no VM size available to my subscription could meet, which I proved with quota and SKU data.

![Architecture](AWS-to-Azure-Migration-Architecture.png)

## Video walkthrough

[![Lab 06 walkthrough](https://cdn.loom.com/sessions/thumbnails/3b52e691d9a74e93b560e1c943428a23-with-play.gif)](https://www.loom.com/share/3b52e691d9a74e93b560e1c943428a23)

## What I built

- **AWS source (us-east-1):** VPC, subnet, security group, IAM role and service user, Windows Server 2022 EC2 (t3.medium), 14 resources in Terraform
- **Azure target (East US):** resource groups, VNet, storage, Log Analytics, Recovery Services vault, discovery and replication appliance VMs
- **Discovery:** Azure Migrate found the EC2 server over WinRM 5985, locked to the appliance IP only
- **Assessment:** ready for Azure, lift and shift to Standard_D2as_v5 + StandardSSD_E4, about $95.65/month

## Problems I solved

| Problem | Fix |
| --- | --- |
| Appliance sign-in blocked by Security Defaults (AADSTS530035) | Certificate-based Entra ID app registration (BYOAAD), Contributor on one resource group |
| WinRM "Access denied" | Test-WSMan showed a workgroup server needs `COMPUTERNAME\user` |
| Installer needed 600 GB free on C: | Resized the OS disk 127 → 1024 GB in Terraform, extended C: with Resize-Partition |
| Recovery Services vault "already exists" | `soft_delete_enabled = true`, then `terraform import` |
| Replication appliance needs 8 physical CPU cores | D4s_v4 showed 2 cores / 4 logical; Standard_DS4_v2 was NotAvailableForSubscription. Documented and stopped |
| Resource group would not destroy | Removed Azure Migrate's own leftovers, re-ran destroy to sync state |

## Skills

Terraform (AWS + AzureRM providers, state, import, drift) · Azure Migrate · Azure Site Recovery appliance · Microsoft Entra ID (Security Defaults, app registrations, certificate auth) · AWS IAM and security groups · Windows Server (WinRM, firewall, disk management) · Azure CLI quota and SKU analysis

## Files

| File | What it is |
| --- | --- |
| `AWS-to-Azure-Migrate-Lab-Report.pdf` | Full lab report with redacted screenshots |
| `AWS-to-Azure-Migration-Architecture.png` | Architecture diagram |
| `AWS-to-Azure-Migrate-Lab-Command-Notes.txt` | Every command with its purpose |

## Security notes

- No secrets in this repo: state files, `.tfvars` and key exports are blocked by `.gitignore`
- Screenshots are redacted (IPs, account IDs, keys, tenant and subscription IDs)
- Security Defaults restored, IAM permissions removed and access keys deleted at teardown
