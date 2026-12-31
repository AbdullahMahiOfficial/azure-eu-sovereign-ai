# Azure EU Sovereign AI — Private RAG Platform

![Azure](https://img.shields.io/badge/Azure-Spain%20Central%20(EU)-0078D4?logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Containers-Docker%20Compose-2496ED?logo=docker&logoColor=white)
![Ollama](https://img.shields.io/badge/LLM-Ollama%20(llama3.1%3A8b)-000000)
![Qdrant](https://img.shields.io/badge/Vector%20DB-Qdrant-DC244C)
![Open WebUI](https://img.shields.io/badge/UI-Open%20WebUI-111827)

A self-hosted, zero-data-egress **Sovereign AI & Private RAG (Retrieval-Augmented Generation)** platform deployed inside the European Union on Microsoft Azure. Every prompt, embedding, and uploaded document stays strictly within EU infrastructure—no external LLM API calls required.

* **Live Demo:** [https://ai.iit-ju.tech](https://ai.iit-ju.tech)
* **GitHub Repository:** [AbdullahMahiOfficial/azure-eu-sovereign-ai](https://github.com/AbdullahMahiOfficial/azure-eu-sovereign-ai)

---

## Architecture Overview

```text
User Browser
     │
     ▼
Cloudflare Edge (DNS + Proxy + Full SSL/TLS)
     │
     ▼  HTTPS (443)
Azure Linux VM — spaincentral (Standard_D48ds_v4 | Ubuntu 24.04 LTS)
  ├── NSG: Ports 80/443 (Public), Port 22 (Admin CIDR only)
  ├── Caddy 2 (Reverse Proxy & TLS Termination)
  ├── Open WebUI (Chat Interface, Auth, RBAC & RAG Orchestrator)
  ├── Qdrant (Vector Database for Document Embeddings)
  └── Ollama (Local LLM Inference & Embedding Engine)
        ├── llama3.1:8b (4.9 GB — Chat & RAG Synthesis)
        └── nomic-embed-text:latest (274 MB — Vector Embeddings)
```

---

## Key Features

* **EU Data Sovereignty:** Hosted in Azure **Spain Central (`spaincentral`)** with zero third-party AI API dependencies.
* **Infrastructure as Code (IaC):** Fully automated VNet (`10.50.0.0/16`), Subnet (`10.50.1.0/24`), NSG, Static IP, NIC, and Linux VM provisioning via Terraform.
* **Private Document RAG:** Upload PDFs, resumes, or internal docs directly into Open WebUI; parsed text is embedded via `nomic-embed-text` and indexed in Qdrant for grounded, source-cited answers.
* **Tuned Context & Retrieval:** Configured with `num_ctx: 16384`, `Top K: 10`, `PDF Loader Mode: Single`, and OCR extraction enabled for reliable multi-page PDF comprehension.
* **Secure Edge Exposure:** Traffic is routed through Cloudflare Proxy (`Full` SSL mode) to Caddy reverse proxy—internal services (Ollama `11434`, Qdrant `6333/6334`, Open WebUI `8080`) are never exposed publicly.
* **Role-Based Access Control:** Multi-user setup with dedicated Admin and user accounts managed inside Open WebUI.

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Cloud & Region** | Microsoft Azure (`spaincentral`) | EU-resident compute & networking |
| **IaC** | Terraform | Provisioning VNet, Subnet, NSG, Public IP, Linux VM |
| **Compute** | `Standard_D48ds_v4` (48 vCPU, 128 GB Premium SSD) | High-throughput CPU-based LLM inference |
| **Containerization** | Docker & Docker Compose | Service orchestration with persistent volumes |
| **LLM Runtime** | Ollama (`llama3.1:8b`, `nomic-embed-text:latest`) | Local chat inference & embeddings |
| **Vector Database** | Qdrant | High-performance vector storage & retrieval |
| **Frontend / RAG UI** | Open WebUI | Chat interface, document ingestion, RBAC |
| **Reverse Proxy / TLS** | Caddy 2 + Cloudflare | HTTPS termination & edge protection |

---

## Repository Structure

```text
azure-eu-sovereign-ai/
├── infra/
│   ├── main.tf              # Azure RG, VNet, Subnet, NSG, NIC, Linux VM
│   ├── variables.tf         # Location, VM size, admin CIDR variables
│   ├── outputs.tf           # Private/Public IP outputs
│   └── cloud-init.yaml      # Automated Docker & Docker Compose setup
├── app/
│   ├── docker-compose.yml   # Caddy, Open WebUI, Qdrant, Ollama stack
│   └── Caddyfile            # Reverse proxy & TLS config for ai.iit-ju.tech
├── .gitignore
└── README.md
```

---

## Quick Deployment

### 1. Provision Azure Infrastructure
```powershell
\$myIp = (Invoke-RestMethod "[https://api.ipify.org](https://api.ipify.org)").Trim()
terraform -chdir=infra init
terraform -chdir=infra apply `
  -var="location=spaincentral" `
  -var="vm_size=Standard_D48ds_v4" `
  -var="admin_cidr=\$myIp/32"
```

### 2. Upload Application Stack & Start Services
```powershell
\$aiIp = (terraform -chdir=infra output -raw public_ip).Trim()
scp -r .\app "azureuser@\${aiIp}:~/"
ssh "azureuser@\${aiIp}" "cd ~/app && docker compose up -d && docker compose ps"
```

### 3. Pull Local LLM & Embedding Models
```powershell
ssh "azureuser@\${aiIp}" "docker exec sovereign-ollama ollama pull llama3.1:8b && docker exec sovereign-ollama ollama pull nomic-embed-text && docker exec sovereign-ollama ollama list"
```

### 4. Recommended Open WebUI RAG Settings
1. **Embedding Engine:** `Ollama` | **Base URL:** `http://ollama:11434` | **Model:** `nomic-embed-text:latest`
2. **Documents:** `PDF Loader Mode: Single`, `PDF Extract Images (OCR): On`, `Always Use Full Text: Off`, `Top K: 10`, `Full Text Threshold: 50000`
3. **Model (`llama3.1:8b`):** `num_ctx: 16384` (under Advanced Params) + custom system prompt instructing the model to ground answers directly in uploaded context.

---

## Cleanup
```powershell
terraform -chdir=infra destroy -auto-approve
```

---

