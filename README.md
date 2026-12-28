# Radar de Vagas (n8n + GCP + IA)

Pipeline automatizado em nuvem que coleta alertas diários de vagas no Gmail, cruza as oportunidades com meu currículo (Google Drive) e portfólio no GitHub usando IA (Gemini) e envia um resumo estruturado por e-mail apenas com as vagas aderentes (`>= 70%`).

## Arquitetura do Workflow

```mermaid
flowchart LR
    A[Gmail Trigger<br/>19h30] --> B[Code in JavaScript<br/>Limpeza e consolidação]
    B --> C[Google Drive<br/>Download currículo]
    C --> D[Extract from File<br/>Texto plano]
    D --> E[GitHub API<br/>15 repos recentes]
    E --> F[Resumo GitHub<br/>Filtra não-forks]
    F --> G[Basic LLM Chain<br/>Gemini + Retry 5x]
    G --> H{If<br/>aprovadas > 0?}
    H -- Sim --> I[Gmail<br/>Envia resumo HTML]