# Configuração Rápida - Easypanel

## 🚀 Deploy em 5 Passos

### 1️⃣ Criar Projeto no Easypanel

```
1. Login no Easypanel
2. Click "Create Service"
3. Selecione "Deploy from Git"
```

### 2️⃣ Conectar Repositório

```
Repository: https://github.com/SynkraAI/aios-core
Branch: main (ou sua branch)
Source Path: apps/dashboard
```

### 3️⃣ Configurar Build

```yaml
Build Method: Dockerfile
Dockerfile: apps/dashboard/Dockerfile
Port: 3000
```

### 4️⃣ Variáveis de Ambiente

Adicione no Easypanel → Environment Variables:

```env
NODE_ENV=production
PORT=3000
NEXT_TELEMETRY_DISABLED=1
```

### 5️⃣ Deploy!

```
Click "Deploy" → Aguarde 3-5 min → Acesse a URL
```

## 🔑 Gerar API Key (Opcional - Para CI/CD)

### No Easypanel Dashboard:

1. **Settings** (ícone de engrenagem)
2. **API Tokens**
3. **"Create New Token"**
4. Configurar:
   - **Name**: `aios-deploy`
   - **Permissions**:
     - ✅ `deployments:create`
     - ✅ `deployments:read`
     - ✅ `services:read`
     - ✅ `services:update`
5. **Copy Token** (guarde em local seguro!)

### Adicionar no GitHub (para auto-deploy):

```
GitHub Repo → Settings → Secrets → Actions
→ New repository secret

Name: EASYPANEL_API_KEY
Value: [cole o token aqui]
```

## 📍 URLs Importantes

| Recurso | URL |
|---------|-----|
| **Dashboard Easypanel** | https://app.easypanel.io |
| **Docs API** | https://easypanel.io/docs/api |
| **Status** | https://status.easypanel.io |

## ✅ Checklist Deploy

- [ ] Projeto criado no Easypanel
- [ ] Repositório conectado
- [ ] Dockerfile path correto: `apps/dashboard/Dockerfile`
- [ ] Port configurada: `3000`
- [ ] Variáveis de ambiente adicionadas
- [ ] Build concluído com sucesso
- [ ] Aplicação acessível via URL
- [ ] (Opcional) API Key gerada para CI/CD

## 🆘 Problemas Comuns

| Erro | Solução |
|------|---------|
| Build falha | Verificar logs, aumentar memória para 1GB |
| Port não responde | Verificar variável `PORT=3000` |
| Assets 404 | Verificar `output: 'standalone'` em `next.config.ts` |

## 🔄 Webhook Auto-Deploy

Easypanel cria automaticamente um webhook no GitHub. Cada push na branch configurada dispara um novo deploy.

**Desabilitar**: Settings → GitHub Integration → Disable Webhook

---

**Tempo médio de deploy**: 3-5 minutos
**Custo**: Conforme plano Easypanel (Free tier disponível)
