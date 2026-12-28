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
```

## Etapas do Pipeline

1. **Gmail Trigger:** Executa diariamente às **19h30**, buscando até 30 e-mails de alerta do LinkedIn, Catho e Infojobs.
2. **Code in JavaScript:** Extrai assunto, remetente e corpo dos e-mails, removendo tags HTML, `<style>` e `<script>` para reduzir o consumo de tokens.
3. **Google Drive + Extract from File:** Baixa o currículo em Google Docs convertido para `text/plain` e extrai o texto.
4. **GitHub API + Resumo GitHub:** Consulta os 15 repositórios atualizados recentemente, descarta *forks* e monta um resumo com nome, linguagem, tags, descrição e URL.
5. **Basic LLM Chain (Gemini + Structured Output Parser):** Avalia cada vaga individualmente frente ao perfil alvo (Analista de Dados Pleno / Engenheiro de Dados Jr e Pleno), descarta vagas fora de escopo e retorna um JSON estruturado (`quantidade_aprovadas` e `resumo_html`) com *Retry on Fail* (5 tentativas, intervalo de 5 s).
6. **If + Gmail:** Caso haja pelo menos 1 vaga aprovada (`>= 70%`), envia o resumo em HTML formatado para o e-mail de destino.

## Stack Tecnológica

| Tecnologia | Papel no Projeto |
| --- | --- |
| **GCP (`e2-micro` / Ubuntu)** | Hospedagem em nuvem 24/7 com custo otimizado (1 GB RAM) |
| **Docker & Docker Compose** | Containerização e orquestração dos serviços |
| **Caddy + DuckDNS** | Proxy reverso, domínio dinâmico e HTTPS automático |
| **n8n (Self-Hosted)** | Orquestração visual do pipeline e agendamento diário |
| **SQLite** | Banco interno leve para persistência de workflows e execuções |
| **Gmail & Google Drive API (OAuth 2.0)** | Coleta de alertas, leitura do currículo e envio do resumo |
| **GitHub REST API** | Leitura dinâmica dos projetos públicos do portfólio |
| **Google Gemini API (`gemini-3.8-flash`)** | Classificação semântica e cálculo de aderência das vagas |

## Estrutura do Repositório

```text
radar-vagas-n8n/
├── workflows/
│   └── radar-vagas.json   # Workflow do n8n sanitizado (sem credenciais)
├── .env.example           # Modelo das variáveis de ambiente
├── .gitignore             # Bloqueia .env, volumes e bancos SQLite
├── Caddyfile              # Configuração do proxy reverso e HTTPS
├── docker-compose.yml     # Orquestração (n8n + caddy)
└── README.md              # Documentação do projeto
```

## Decisão de Arquitetura e Otimizações (1 GB de RAM)

A primeira versão rodava 4 containers simultâneos (incluindo Evolution API e PostgreSQL para envio via WhatsApp). Em uso contínuo em uma `e2-micro` (1 GB de RAM), essa pilha gerava pressão de memória e *locks* no SQLite (`Database is not ready!`).

Para priorizar estabilidade e baixo custo, o ambiente foi consolidado em apenas **2 containers** (`n8n` + `caddy`) com entrega via Gmail e os seguintes ajustes:

* `DB_SQLITE_POOL_SIZE=1` — evita concorrência e *locks* de escrita no SQLite.
* `N8N_RUNNERS_ENABLED=false` — reduz o uso de RAM ao desativar processos extras.
* `NODE_OPTIONS=--max-old-space-size=512` — limita o heap do Node.js para evitar OOM.
* `EXECUTIONS_DATA_PRUNE=true` e `EXECUTIONS_DATA_MAX_AGE=48` — limpeza automática de execuções antigas.

## Como Executar

### Pré-requisitos
* Servidor Linux (ou máquina local) com **Docker** e **Docker Compose** instalados.
* Domínio apontado para o IP da máquina (ex.: DuckDNS) com as portas `80` e `443` liberadas no firewall.
* Credenciais OAuth 2.0 no Google Cloud (Gmail API e Google Drive API) e uma chave da **Google Gemini API**.

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Lguilerme/radar-vagas-n8n.git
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

## Segurança

Nenhum segredo é versionado neste repositório. O arquivo `.env`, volumes locais e bancos SQLite são ignorados pelo `.gitignore`, e o workflow exportado em `workflows/radar-vagas.json` está sanitizado sem credenciais ou dados pessoais.