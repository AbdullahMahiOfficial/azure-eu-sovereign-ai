# Azure EU Sovereign AI & Private RAG Platform

Self-hosted, GDPR-friendly AI Chat & Document RAG platform running entirely inside **Microsoft Azure (`westeurope`)** with zero external LLM API calls.

## Stack
- **Compute:** Azure `Standard_E64ds_v5` (64 vCPU, 512 GiB RAM) provisioned with Terraform
- **LLM Runtime:** Ollama (self-hosted open-weights models)
- **Vector Database:** Qdrant (Docker, internal network only)
- **UI & RAG Engine:** Open WebUI (upload PDFs/docs & chat privately)
- **Edge Proxy:** Caddy (`tls internal`) behind Cloudflare SSL (`Full`)
- **Live URL:** https://ai.iit-ju.tech
