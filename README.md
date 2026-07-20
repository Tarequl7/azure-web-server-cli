# Azure Web Server Deployment via CLI

Deployed a production-style nginx web server on an Azure virtual machine entirely through the Azure CLI — no portal clicks. Built as hands-on practice for the **Azure Administrator Associate (AZ-104)** certification.

## 🏗️ Architecture

```
                    Internet
                       │
                       ▼
             ┌──────────────────┐
             │ Static Public IP │  (Standard SKU)
             └────────┬─────────┘
                      │
                      ▼
        ┌───────────────────────────┐
        │  Network Security Group   │
        │  ── Allow SSH  (port 22)  │
        │  ── Allow HTTP (port 80)  │
        └────────────┬──────────────┘
                     │
                     ▼
          ┌────────────────────┐
          │  Ubuntu 24.04 VM   │
          │  (Standard_B2ats_v2)│
          │        │           │
          │        ▼           │
          │   nginx web server │
          └────────────────────┘
```

## 🛠️ Tech Stack

- **Azure CLI** — entire deployment scripted from the terminal
- **Ubuntu 24.04 LTS** — VM operating system
- **nginx** — web server
- **Standard_B2ats_v2** — cost-efficient burstable VM size
- **Network Security Group (NSG)** — inbound firewall rules
- **Static Public IP (Standard SKU)** — stable public endpoint
- **ARM Template** — exported Infrastructure-as-Code blueprint

## 📋 What I Built

- Created a resource group (`rg-portfolio-web`) to contain and manage all resources
- Deployed an Ubuntu VM with a single `az vm create` command, including SSH key generation and a Standard SKU public IP
- Configured NSG firewall rules to allow HTTP traffic on port 80 alongside SSH on port 22
- Installed and verified nginx on the VM over SSH
- Deployed a custom HTML landing page to the VM via `scp` into the nginx web root
- Exported the full infrastructure as an ARM template for reproducible Infrastructure-as-Code

## 💡 Key Concepts Demonstrated

- **IaaS compute** — provisioning and managing Azure virtual machines
- **NSG security rules & priority** — how inbound rules are evaluated and ordered
- **Public vs. private IP addressing** — VM networking fundamentals
- **Static vs. dynamic IP allocation** — why a Standard SKU static IP matters for web workloads
- **SSH key authentication** — passwordless, key-based access instead of passwords
- **Infrastructure-as-Code** — exporting live infrastructure to an ARM template
- **Cost management** — right-sized burstable VM and full resource cleanup after documentation

## 📸 Screenshots

| | |
|---|---|
| **Live website** | ![Live Site](screenshots/01_live_website.png) |
| **VM creation via CLI** | ![az vm create](screenshots/02_az_vm_create.png) |
| **NSG rules** | ![NSG rules](screenshots/03_nsg_rules.png) |
| **nginx running** | ![nginx running](screenshots/03_nginx_running.png) |
| **Deployment workflow** | ![Workflow](screenshots/05_claude_code.png) |

## 📁 Files

| File | Description |
|------|-------------|
| [`commands.md`](commands.md) | Every Azure CLI and shell command used, in order, from resource group creation to cleanup |
| [`arm-template.json`](arm-template.json) | Exported ARM template — the Infrastructure-as-Code blueprint of the deployed resources |
| [`index.html`](index.html) | The custom landing page deployed to the nginx web root |

## 🧹 Cost Management

All resources were deleted after documentation with a single command:

```bash
az group delete --name rg-portfolio-web --yes --no-wait
```

Grouping everything under one resource group made teardown a one-liner — a core Azure cost-management practice: nothing left running, nothing left billing.
