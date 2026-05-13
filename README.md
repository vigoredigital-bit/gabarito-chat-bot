# 🤖 Gabarito ChatBot — WhatsApp + Claude AI

> Guia completo para replicar o chatbot de IA para WhatsApp usando Evolution API + Chatwoot + n8n + Claude AI em qualquer empresa.

---

## 📋 Stack Utilizada

| Componente | Tecnologia | Função |
|-----------|-----------|--------|
| Mensageria | Evolution API | Recebe/envia mensagens WhatsApp |
| CRM | Chatwoot | Registra conversas e clientes |
| Automação | n8n | Orquestra o fluxo de dados |
| IA | Claude (Anthropic) | Gera respostas inteligentes |
| Infraestrutura | VPS Ubuntu 22.04 | Hospeda todos os serviços via Docker |
| Proxy | Nginx | Roteamento e SSL |

---

## 🚀 Passo a Passo Completo

### PASSO 1 — Preparar o VPS

```bash
apt update && apt upgrade -y
curl -fsSL https://get.docker.com | sh
apt install docker-compose-plugin -y
mkdir -p /opt/chatbot && cd /opt/chatbot
```

---

### PASSO 2 — Docker Compose

Criar `/opt/chatbot/docker-compose.yml`:

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:14
    container_name: chatwoot_postgres
    environment:
      POSTGRES_DB: chatwoot_production
      POSTGRES_USER: chatwoot
      POSTGRES_PASSWORD: SENHA_POSTGRES
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - chatbot_network

  redis:
    image: redis:alpine
    container_name: chatbot_redis
    networks:
      - chatbot_network

  chatwoot:
    image: chatwoot/chatwoot:latest
    container_name: magrass_chatwoot
    depends_on: [postgres, redis]
    environment:
      RAILS_ENV: production
      SECRET_KEY_BASE: CHAVE_SECRETA_64_CHARS
      DATABASE_URL: postgres://chatwoot:SENHA_POSTGRES@postgres/chatwoot_production
      REDIS_URL: redis://redis:6379
      FRONTEND_URL: https://SEU_DOMINIO
    command: bundle exec rails s -p 3000 -b 0.0.0.0
    networks:
      - chatbot_network
    ports:
      - "3000:3000"

  chatwoot_worker:
    image: chatwoot/chatwoot:latest
    container_name: magrass_chatwoot_worker
    depends_on: [postgres, redis]
    environment:
      RAILS_ENV: production
      SECRET_KEY_BASE: MESMA_CHAVE_SECRETA
      DATABASE_URL: postgres://chatwoot:SENHA_POSTGRES@postgres/chatwoot_production
      REDIS_URL: redis://redis:6379
    command: bundle exec sidekiq -C config/sidekiq.yml
    networks:
      - chatbot_network

  evolution_api:
    image: atendai/evolution-api:latest
    container_name: magrass_evolution
    environment:
      AUTHENTICATION_API_KEY: SUA_API_KEY_EVOLUTION
      CHATWOOT_ENABLED: "true"
      CHATWOOT_ACCOUNT_ID: "1"
      CHATWOOT_TOKEN: TOKEN_DO_CHATWOOT
      CHATWOOT_URL: http://chatwoot:3000
    networks:
      - chatbot_network
    ports:
      - "8080:8080"

  n8n:
    image: n8nio/n8n:latest
    container_name: magrass_n8n
    environment:
      N8N_BASIC_AUTH_ACTIVE: "true"
      N8N_BASIC_AUTH_USER: admin@suaempresa.com
      N8N_BASIC_AUTH_PASSWORD: SENHA_N8N
      WEBHOOK_URL: http://IP_VPS:5678/
      N8N_HOST: 0.0.0.0
      N8N_PORT: 5678
    volumes:
      - n8n_data:/home/node/.n8n
    networks:
      - chatbot_network
    ports:
      - "5678:5678"

networks:
  chatbot_network:
    driver: bridge

volumes:
  postgres_data:
  n8n_data:
```

```bash
docker compose up -d
```

---

### PASSO 3 — Nginx

`/etc/nginx/sites-available/chatbot`:

```nginx
server {
    listen 80;
    server_name SEU_DOMINIO;
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        # OBRIGATORIO para WebSocket do Chatwoot
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
server {
    listen 80;
    server_name evolution.SEU_DOMINIO;
    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
ln -s /etc/nginx/sites-available/chatbot /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
apt install certbot python3-certbot-nginx -y
certbot --nginx -d SEU_DOMINIO
```

---

### PASSO 4 — Chatwoot

1. Acessar https://SEU_DOMINIO e criar conta admin
2. Criar Inbox do tipo "API"
3. Copiar o Access Token da inbox
4. Ir em Settings → Integrations → Webhooks
5. Adicionar: http://IP_VPS:5678/webhook/chatwoot-webhook
6. Marcar evento: message_created

---

### PASSO 5 — Evolution API

```bash
# Criar instância
curl -X POST http://localhost:8080/instance/create \
  -H "apikey: SUA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "instanceName": "nome-empresa",
    "chatwootAccountId": 1,
    "chatwootToken": "TOKEN_CHATWOOT",
    "chatwootUrl": "https://SEU_DOMINIO",
    "chatwootSignMsg": false,
    "chatwootReopenConversation": true,
    "chatwootConversationPending": false
  }'

# Conectar WhatsApp (gera QR Code)
curl http://localhost:8080/instance/connect/nome-empresa \
  -H "apikey: SUA_API_KEY"
```

Escanear o QR Code com o WhatsApp do número que será o bot.

---

### PASSO 6 — Claude API Key

1. Acessar https://console.anthropic.com
2. Criar conta e adicionar créditos
3. Gerar API Key em "API Keys"
4. Guardar: sk-ant-api03-...

---

### PASSO 7 — Workflow n8n

Acessar http://IP_VPS:5678, menu (≡) → Import from JSON:

```json
{
  "name": "ChatBot WhatsApp Claude",
  "nodes": [
    {
      "id": "node-webhook",
      "name": "Webhook Chatwoot",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [240, 300],
      "webhookId": "chatwoot-webhook-ID-UNICO",
      "parameters": {
        "path": "chatwoot-webhook",
        "httpMethod": "POST",
        "responseMode": "responseNode"
      }
    },
    {
      "id": "node-filter",
      "name": "Filtrar Mensagens",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [460, 300],
      "parameters": {
        "conditions": {
          "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "loose"},
          "conditions": [
            {
              "id": "cond1",
              "leftValue": "={{ $json.body.message_type }}",
              "rightValue": "incoming",
              "operator": {"type": "string", "operation": "equals"}
            }
          ],
          "combinator": "or"
        }
      }
    },
    {
      "id": "node-claude",
      "name": "Chamar Claude API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [680, 300],
      "parameters": {
        "method": "POST",
        "url": "https://api.anthropic.com/v1/messages",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {"name": "x-api-key", "value": "SUA_CLAUDE_API_KEY"},
            {"name": "anthropic-version", "value": "2023-06-01"},
            {"name": "content-type", "value": "application/json"}
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({model:'claude-haiku-4-5',max_tokens:1024,system:'Voce e um assistente da EMPRESA. Responda em portugues de forma cordial e profissional.',messages:[{role:'user',content:$('Filtrar Mensagens').item.json.body.content||$('Filtrar Mensagens').item.json.content||'Ola'}]}) }}"
      }
    },
    {
      "id": "node-evo",
      "name": "Enviar via Evolution API",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [900, 300],
      "parameters": {
        "jsCode": "const d = $('Filtrar Mensagens').first().json;
const body = d.body || d;
const sender = body.sender || body.meta?.sender || d.sender;
const identifier = sender?.identifier || sender?.phone_number;
const claudeText = $('Chamar Claude API').first().json.content?.[0]?.text;
if (!identifier) throw new Error('No identifier. keys=' + Object.keys(body).join(','));
if (!claudeText) throw new Error('No claude text');
const r = await this.helpers.httpRequest({
  method: 'POST',
  url: 'http://CONTAINER_EVOLUTION:8080/message/sendText/NOME_INSTANCIA',
  headers: {'apikey': 'SUA_API_KEY_EVOLUTION', 'Content-Type': 'application/json'},
  body: {number: identifier, text: claudeText},
  json: true
});
return [{json: r}];"
      }
    },
    {
      "id": "node-respond",
      "name": "Responder Webhook",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.1,
      "position": [1120, 300],
      "parameters": {"respondWith": "text", "responseBody": "ok"}
    }
  ],
  "connections": {
    "Webhook Chatwoot": {"main": [[{"node": "Filtrar Mensagens", "type": "main", "index": 0}]]},
    "Filtrar Mensagens": {"main": [[{"node": "Chamar Claude API", "type": "main", "index": 0}], []]},
    "Chamar Claude API": {"main": [[{"node": "Enviar via Evolution API", "type": "main", "index": 0}]]},
    "Enviar via Evolution API": {"main": [[{"node": "Responder Webhook", "type": "main", "index": 0}]]}
  }
}
```

Substituir todas as variáveis em MAIUSCULAS pelas suas credenciais. Salvar e ativar o workflow.

---

## ⚠️ Pontos Críticos (Erros Comuns)

**1. Filter bloqueando mensagens**
message_type pode vir como string "incoming" ou número 0. Usar typeValidation: loose no nó IF.

**2. Evolution API 400 Bad Request**
HTTP Request node com jsonBody não avalia expressoes ={{ }}. Solucao: usar Code Node com this.helpers.httpRequest().

**3. $helpers is not defined**
Dentro do Code Node usar this.helpers (nao $helpers nem fetch() nativo).

**4. sender undefined**
Chatwoot real envia sender no nivel raiz do payload. Solucao: body.sender || body.meta?.sender || d.sender

**5. WebSocket Chatwoot nao funciona**
Nginx sem headers WebSocket. Adicionar no Nginx:
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";

**6. Loop infinito**
Bot respondendo as proprias mensagens. Filtrar somente message_type = "incoming".

---

## 🔄 Fluxo Completo

```
Cliente envia mensagem no WhatsApp
         ↓
Evolution API (recebe via WebSocket)
         ↓
Chatwoot (registra conversa no CRM)
         ↓
Webhook → n8n (dispara automacao)
         ↓
Filtrar (aceita so "incoming")
         ↓
Claude API (gera resposta com IA)
         ↓
Evolution API (envia resposta WhatsApp)
         ↓
Cliente recebe resposta ✅
```

---

## 📝 Variaveis para Substituir

| Variavel | Descricao | Exemplo |
|----------|-----------|---------|
| IP_VPS | IP publico do servidor | 192.168.1.100 |
| SEU_DOMINIO | Dominio do Chatwoot | chat.empresa.com.br |
| SENHA_POSTGRES | Senha do banco | MinhaS3nha! |
| CHAVE_SECRETA_64_CHARS | Rails secret | openssl rand -hex 64 |
| SUA_API_KEY_EVOLUTION | API key da Evolution | Empresa@Evolution2024! |
| TOKEN_CHATWOOT | Token da inbox Chatwoot | Obtido no Chatwoot |
| SUA_CLAUDE_API_KEY | Chave Anthropic | sk-ant-api03-... |
| CONTAINER_EVOLUTION | Nome do container Docker | magrass_evolution |
| NOME_INSTANCIA | Nome da instancia Evolution | nome-empresa |

---

## ✅ Checklist de Deploy

- [ ] VPS com Ubuntu 22.04+ e Docker instalados
- [ ] docker-compose.yml criado e servicos rodando (docker compose ps)
- [ ] Nginx configurado com headers WebSocket
- [ ] SSL ativo via Certbot
- [ ] Chatwoot acessivel e conta admin criada
- [ ] Inbox criada com webhook configurado
- [ ] Evolution API rodando e instancia criada
- [ ] QR Code escaneado e WhatsApp conectado
- [ ] Claude API Key obtida e com creditos
- [ ] Workflow n8n importado e ativado
- [ ] Teste manual do webhook retornando 200
- [ ] Teste real via WhatsApp funcionando

---

*Criado por Vigore Digital — Gabarito reutilizavel para deploy de chatbots WhatsApp com IA.*
