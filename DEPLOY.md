# AIOS Dashboard - Deploy no Easypanel

Este guia descreve como fazer deploy do AIOS Dashboard no Easypanel.

## 📋 Pré-requisitos

- Conta no Easypanel
- Repositório Git (GitHub, GitLab, etc.)
- Node.js 18+ configurado no projeto

## 🚀 Deploy Automático via Git

### 1. Conectar Repositório ao Easypanel

1. Acesse seu painel Easypanel
2. Clique em **"Create Service"** ou **"New Project"**
3. Selecione **"Deploy from GitHub"** (ou seu provedor Git)
4. Autorize o Easypanel a acessar seu repositório
5. Selecione o repositório `aios-matt`

### 2. Configurar o Serviço

**Configurações básicas:**

| Campo | Valor |
|-------|-------|
| **Name** | `aios-dashboard` |
| **Source Path** | `apps/dashboard` |
| **Build Method** | `Dockerfile` |
| **Dockerfile Path** | `apps/dashboard/Dockerfile` |
| **Port** | `3000` |

### 3. Variáveis de Ambiente

Configure as seguintes variáveis no Easypanel:

```env
# Obrigatórias
NODE_ENV=production
NEXT_TELEMETRY_DISABLED=1
PORT=3000

# Opcionais (configure conforme necessário)
NEXT_PUBLIC_AIOS_API_URL=https://your-api-url.com
NEXT_PUBLIC_ANALYTICS_ID=
```

### 4. Deploy

1. Clique em **"Deploy"**
2. Aguarde o build e deploy (3-5 minutos)
3. Acesse a URL fornecida pelo Easypanel

## 🔑 Gerando API Key para Easypanel

Se você precisa de uma API key para automatizar deploys via API do Easypanel:

### Opção 1: Via Dashboard Easypanel

1. Acesse **Settings** → **API Tokens**
2. Clique em **"Create Token"**
3. Dê um nome: `aios-dashboard-deploy`
4. Selecione permissões necessárias:
   - `deployments:create`
   - `deployments:read`
   - `services:read`
   - `services:update`
5. Copie e guarde o token em local seguro

### Opção 2: Usar GitHub Actions

Adicione a API key como secret no GitHub:

1. No repositório, vá em **Settings** → **Secrets and variables** → **Actions**
2. Clique em **"New repository secret"**
3. Nome: `EASYPANEL_API_KEY`
4. Cole o token gerado no Easypanel

## 🔄 Deploy Automático com GitHub Actions

Crie o arquivo `.github/workflows/deploy-dashboard.yml`:

```yaml
name: Deploy Dashboard to Easypanel

on:
  push:
    branches: [main]
    paths:
      - 'apps/dashboard/**'

  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Easypanel Deploy
        run: |
          curl -X POST https://api.easypanel.io/v1/projects/YOUR_PROJECT_ID/deploy \
            -H "Authorization: Bearer ${{ secrets.EASYPANEL_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{"service": "aios-dashboard"}'
```

## 🏗️ Build Local (Teste antes do deploy)

Para testar o build Docker localmente:

```bash
# No diretório apps/dashboard
docker build -t aios-dashboard .

# Testar localmente
docker run -p 3000:3000 -e NODE_ENV=production aios-dashboard

# Acesse http://localhost:3000
```

## 📊 Monitoramento

Após o deploy, monitore:

1. **Logs**: Acesse logs em tempo real no Easypanel
2. **Métricas**: CPU, RAM, Network
3. **Health Check**: Configure endpoint `/api/health` se disponível

## 🔧 Troubleshooting

### Build falha com erro de memória

Aumente o limite de memória no Easypanel:
- Settings → Resources → Memory: `1GB` ou mais

### Porta 3000 não responde

Verifique se a variável `PORT=3000` está configurada.

### CSS/Assets não carregam

Certifique-se que o build standalone está funcionando:
```bash
npm run build
```

Verifique se `.next/standalone` foi gerado.

## 🌐 Domínio Customizado

1. No Easypanel, vá em **Domains**
2. Adicione seu domínio: `dashboard.aios.app`
3. Configure DNS (Easypanel fornece instruções)
4. Ative SSL automático

## 📦 Estrutura de Arquivos de Deploy

```
apps/dashboard/
├── Dockerfile              # Configuração Docker
├── .dockerignore          # Arquivos ignorados no build
├── .env.production        # Variáveis de produção (template)
└── next.config.ts         # Configuração Next.js (standalone mode)
```

## 🎯 Checklist de Deploy

- [ ] Dockerfile criado em `apps/dashboard/`
- [ ] `.dockerignore` configurado
- [ ] `next.config.ts` com `output: 'standalone'`
- [ ] Repositório conectado ao Easypanel
- [ ] Variáveis de ambiente configuradas
- [ ] Build local testado
- [ ] Deploy realizado com sucesso
- [ ] URL acessível
- [ ] SSL configurado (se domínio customizado)

## 📚 Recursos Adicionais

- [Documentação Easypanel](https://easypanel.io/docs)
- [Next.js Standalone Mode](https://nextjs.org/docs/advanced-features/output-file-tracing)
- [Docker Multi-stage Builds](https://docs.docker.com/build/building/multi-stage/)

---

**Última atualização**: 2024-02-14
**Versão**: 1.0.0
