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


## Como Executar

### Pré-requisitos
* Servidor Linux (ou máquina local) com **Docker** e **Docker Compose** instalados.
* Domínio apontado para o IP da máquina (ex.: DuckDNS) com as portas `80` e `443` liberadas no firewall.
* Credenciais OAuth 2.0 no Google Cloud (Gmail API e Google Drive API) e uma chave da **Google Gemini API**.

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/Lguilerme/radar-vagas-n8n.git](https://github.com/Lguilerme/radar-vagas-n8n.git)
   cd radar-vagas-n8n
   ```

2. **Configure as variáveis de ambiente:**
   ```bash
   cp .env.example .env
   chmod 600 .env
   ```
   Edite o `.env` e preencha `N8N_HOST` e `WEBHOOK_URL` com o seu domínio.

3. **Suba os containers:**
   ```bash
   docker compose up -d
   docker compose ps
   ```
   Confirme que `n8n` e `caddy` aparecem com status `Up`.

4. **Importe e configure o workflow no n8n:**
   * Acesse `https://<seu-dominio>`.
   * Vá em **Workflows > Import from File** e selecione `workflows/radar-vagas.json`.
   * Vincule suas credenciais nos nós **Gmail Trigger**, **Download file** (Google Drive), **Google Gemini Chat Model** e **Send a message** (Gmail).
   * Preencha o `fileId` do seu currículo no Google Drive, o seu usuário do GitHub na URL do nó **GitHub API** e o e-mail de destino no nó **Send a message**.

5. **Ative o workflow:**
   Clique em **Save** e ative a chave **Published / Active**. O pipeline passará a rodar automaticamente todos os dias às **19h30**.