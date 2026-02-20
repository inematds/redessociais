# Redes Sociais — Publicação Automática

Infraestrutura completa para publicar automaticamente conteúdo (texto, imagem e vídeo) em **Instagram, TikTok, Facebook, YouTube, X (Twitter) e LinkedIn** usando o [Postiz](https://github.com/gitroomhq/postiz-app) self-hosted + Node.js.

---

## Sumário

- [Visão Geral](#visão-geral)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e Configuração](#instalação-e-configuração)
  - [1. Clonar o repositório](#1-clonar-o-repositório)
  - [2. Configurar variáveis de ambiente](#2-configurar-variáveis-de-ambiente)
  - [3. Subir o Postiz com Docker](#3-subir-o-postiz-com-docker)
  - [4. Configurar o painel do Postiz](#4-configurar-o-painel-do-postiz)
  - [5. Instalar dependências Node.js](#5-instalar-dependências-nodejs)
- [Criando Apps nas Redes Sociais](#criando-apps-nas-redes-sociais)
  - [Facebook + Instagram (Meta)](#facebook--instagram-meta)
  - [TikTok](#tiktok)
  - [YouTube (Google)](#youtube-google)
  - [X (Twitter)](#x-twitter)
  - [LinkedIn](#linkedin)
- [Como Publicar](#como-publicar)
  - [Publicar texto](#publicar-texto)
  - [Publicar imagem](#publicar-imagem)
  - [Publicar vídeo / Reels / Shorts](#publicar-vídeo--reels--shorts)
  - [Agendar publicação](#agendar-publicação)
- [API do PostizClient](#api-do-postizjsclient)
- [Limitações Importantes](#limitações-importantes)
- [Parar / Reiniciar os containers](#parar--reiniciar-os-containers)

---

## Visão Geral

```
Você (script Node.js)
       │
       ▼
Postiz API (http://localhost:4007)   ← self-hosted, grátis, open source
       │
       ├─► Instagram (Meta Graph API)
       ├─► TikTok (Content Posting API)
       ├─► Facebook (Meta Graph API)
       ├─► YouTube (YouTube Data API v3)
       ├─► X / Twitter (X API v2)
       └─► LinkedIn (Posts API)
```

O **Postiz** é um agendador de redes sociais open source que cuida de toda a complexidade das APIs de cada plataforma. Você só precisa:
1. Rodar o Postiz localmente com Docker
2. Conectar suas contas via OAuth no painel
3. Usar os scripts Node.js para publicar via API

---

## Estrutura do Projeto

```
redessociais/
├── docker-compose.yml        # Postiz + PostgreSQL + Redis
├── .env.example              # Template de variáveis de ambiente
├── .env                      # Suas credenciais reais (não commitado)
├── .gitignore
├── doc/
│   └── relatorio-redes-sociais-apis.md   # Pesquisa completa de APIs
└── src/
    ├── package.json
    ├── postiz.js             # Classe PostizClient (wrapper da API)
    └── examples/
        ├── post-text.js      # Exemplo: publicar texto
        ├── post-image.js     # Exemplo: publicar imagem
        └── post-video.js     # Exemplo: publicar vídeo / agendar
```

---

## Pré-requisitos

| Ferramenta | Versão mínima | Verificar |
|---|---|---|
| Docker | 24+ | `docker --version` |
| Docker Compose | v2+ | `docker compose version` |
| Node.js | 18+ | `node --version` |
| npm | 9+ | `npm --version` |

---

## Instalação e Configuração

### 1. Clonar o repositório

```bash
git clone https://github.com/inematds/redessociais.git
cd redessociais
```

---

### 2. Configurar variáveis de ambiente

Copie o arquivo de exemplo e preencha com seus dados:

```bash
cp .env.example .env
```

Abra o `.env` e configure:

```env
# Chave secreta — gere uma aleatória:
# openssl rand -hex 32
JWT_SECRET=cole_aqui_uma_chave_aleatoria_segura

# Credenciais das redes sociais (veja a seção abaixo)
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=
TIKTOK_CLIENT_KEY=
TIKTOK_CLIENT_SECRET=
YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=
TWITTER_CLIENT_ID=
TWITTER_CLIENT_SECRET=
LINKEDIN_CLIENT_ID=
LINKEDIN_CLIENT_SECRET=
```

> As URLs, banco de dados e Redis já estão pré-configurados no `.env.example` para uso local. Não é necessário alterar.

---

### 3. Subir o Postiz com Docker

```bash
docker compose up -d
```

Aguarde cerca de 30 segundos na primeira vez (o banco de dados precisa ser inicializado).

Verifique se tudo subiu corretamente:

```bash
docker compose ps
```

Todos os containers devem estar com status `running`:

```
NAME               STATUS
postiz             running
postiz-postgres    running
postiz-redis       running
```

---

### 4. Configurar o painel do Postiz

**a) Acesse:** http://localhost:4007

**b) Crie sua conta admin** no primeiro acesso.

**c) Conecte as redes sociais:**
- Acesse o menu **Channels** (ou Integrações)
- Clique em **Add Channel**
- Selecione a rede desejada e faça login via OAuth
- Repita para cada rede: Instagram, TikTok, Facebook, YouTube, X, LinkedIn

**d) Gere a API Key:**
- Vá em **Settings → API Keys**
- Clique em **Generate**
- Copie a chave gerada — você vai precisar nos scripts

**e) Copie os IDs das integrações:**
- No painel, execute via script ou use o exemplo abaixo para listar:

```bash
cd src
node examples/post-text.js
# Na primeira execução, ele vai listar os IDs disponíveis no console
```

Anote os IDs de cada rede para usar nos exemplos.

---

### 5. Instalar dependências Node.js

```bash
cd src
npm install
```

---

## Criando Apps nas Redes Sociais

Cada rede exige que você crie um "app de desenvolvedor" para obter as credenciais OAuth. Veja como fazer para cada uma:

---

### Facebook + Instagram (Meta)

> **Um único app cobre as duas redes.**

1. Acesse: https://developers.facebook.com
2. Clique em **My Apps → Create App**
3. Tipo: **Business**
4. Adicione os produtos:
   - **Instagram Graph API**
   - **Facebook Login**
5. Em **Settings → Basic**, copie:
   - `App ID` → `FACEBOOK_APP_ID`
   - `App Secret` → `FACEBOOK_APP_SECRET`
6. No Postiz, a URL de callback OAuth será: `http://localhost:4007/oauth/facebook`

> **Requisito:** Sua conta do Instagram precisa ser do tipo **Business ou Creator** e estar vinculada a uma **Facebook Page**.

---

### TikTok

1. Acesse: https://developers.tiktok.com
2. Clique em **Manage Apps → Create App**
3. Adicione o produto: **Content Posting API**
4. Escopos necessários: `video.publish`, `video.upload`
5. Em **App Details**, copie:
   - `Client Key` → `TIKTOK_CLIENT_KEY`
   - `Client Secret` → `TIKTOK_CLIENT_SECRET`

> **Atenção:** Sem aprovação do app pela TikTok, os vídeos publicados ficam **privados** (visíveis só para você). Solicite aprovação no painel do desenvolvedor para tornar os posts públicos.

---

### YouTube (Google)

1. Acesse: https://console.cloud.google.com
2. Crie um novo projeto (ou use um existente)
3. Vá em **APIs & Services → Library**
4. Busque e ative: **YouTube Data API v3**
5. Vá em **APIs & Services → Credentials**
6. Clique em **Create Credentials → OAuth 2.0 Client ID**
7. Tipo: **Web application**
8. URI de redirecionamento autorizado: `http://localhost:4007/oauth/youtube`
9. Copie:
   - `Client ID` → `YOUTUBE_CLIENT_ID`
   - `Client Secret` → `YOUTUBE_CLIENT_SECRET`

> **Atenção:** O YouTube tem cota de **10.000 unidades/dia** (~6 uploads). Para posts automáticos públicos, o Google exige uma **auditoria do app** (processo que pode levar semanas). Sem auditoria, os vídeos ficam **privados**.

---

### X (Twitter)

1. Acesse: https://developer.x.com
2. Clique em **Create Project** e depois **Create App**
3. Em **App Settings → User authentication settings**:
   - Ative **OAuth 2.0**
   - Tipo: **Web App**
   - Callback URL: `http://localhost:4007/oauth/twitter`
   - Escopos: `tweet.write`, `users.read`, `offline.access`
4. Copie as chaves em **Keys and Tokens**:
   - `Client ID` → `TWITTER_CLIENT_ID`
   - `Client Secret` → `TWITTER_CLIENT_SECRET`

> **Plano Free:** 500 posts/mês, sem leitura de timeline. Suficiente para publicação automática básica.

---

### LinkedIn

1. Acesse: https://developer.linkedin.com
2. Clique em **Create App**
3. Associe a uma **LinkedIn Company Page**
4. Em **Products**, solicite acesso a:
   - **Share on LinkedIn**
   - **Sign In with LinkedIn using OpenID Connect**
5. Em **Auth → OAuth 2.0 Settings**:
   - Redirect URL: `http://localhost:4007/oauth/linkedin`
6. Copie:
   - `Client ID` → `LINKEDIN_CLIENT_ID`
   - `Client Secret` → `LINKEDIN_CLIENT_SECRET`

> O LinkedIn precisa **aprovar** o produto "Share on LinkedIn" — pode levar alguns dias.

---

## Como Publicar

Antes de rodar os exemplos, edite o arquivo e substitua:
- `COLE_SUA_API_KEY_AQUI` pela API Key gerada no painel do Postiz
- `ID_DA_INTEGRACAO_X` pelo ID real da rede (listado ao rodar o script)

---

### Publicar texto

```bash
cd src
node examples/post-text.js
```

Publica em **X (Twitter)** e **LinkedIn** (configure os IDs no arquivo).

```js
// src/examples/post-text.js
await client.postNow({
  integrationIds: ['id-twitter', 'id-linkedin'],
  text: 'Meu post automático! 🚀'
})
```

---

### Publicar imagem

```bash
cd src
node examples/post-image.js
```

Faz upload da imagem e publica no **Instagram** e **Facebook**.

```js
// src/examples/post-image.js
const media = await client.uploadMedia('./minha-foto.jpg')
await client.postNow({
  integrationIds: ['id-instagram', 'id-facebook'],
  text: 'Legenda da foto 📸',
  mediaIds: [media.id]
})
```

> Formatos suportados: **JPG, PNG**. Para Instagram, prefira JPEG.

---

### Publicar vídeo / Reels / Shorts

```bash
cd src
node examples/post-video.js
```

Faz upload do vídeo e publica no **TikTok**, **Instagram (Reels)** e **YouTube**.

```js
// src/examples/post-video.js
const media = await client.uploadMedia('./meu-video.mp4')
await client.postNow({
  integrationIds: ['id-tiktok', 'id-instagram', 'id-youtube'],
  text: 'Descrição com #hashtags 🎬',
  mediaIds: [media.id]
})
```

> Formato de vídeo: **MP4** obrigatório.
> Para Reels/Shorts: vídeo vertical (9:16), até 90 segundos.
> Para YouTube longo: sem limite de duração, arquivo até 256 GB.

---

### Agendar publicação

Para agendar um post para uma data futura, use o método `schedulePost`:

```js
import { PostizClient } from './postiz.js'

const client = new PostizClient({
  baseUrl: 'http://localhost:4007',
  apiKey: 'SUA_API_KEY'
})

const media = await client.uploadMedia('./video.mp4')

// Agendar para amanhã às 10h
const data = new Date()
data.setDate(data.getDate() + 1)
data.setHours(10, 0, 0, 0)

await client.schedulePost({
  integrationIds: ['id-instagram', 'id-tiktok'],
  text: 'Post agendado para amanhã! 📅',
  mediaIds: [media.id],
  date: data
})
```

---

## API do PostizClient

Arquivo: `src/postiz.js`

```js
import { PostizClient } from './postiz.js'

const client = new PostizClient({
  baseUrl: 'http://localhost:4007',  // URL do Postiz
  apiKey: 'SUA_API_KEY'             // Gerada no painel
})
```

| Método | Descrição | Retorno |
|---|---|---|
| `getIntegrations()` | Lista todas as redes conectadas com seus IDs | `Array` de integrações |
| `uploadMedia(filePath)` | Envia imagem ou vídeo MP4 | `{ id, path }` |
| `postNow({ integrationIds, text, mediaIds })` | Publica imediatamente | Resultado da publicação |
| `schedulePost({ integrationIds, text, mediaIds, date })` | Agenda para data futura | Resultado do agendamento |

---

## Limitações Importantes

| Rede | Limitação |
|---|---|
| **Instagram** | Apenas JPEG para imagens; requer conta Business/Creator |
| **TikTok** | Sem aprovação do app: posts ficam **privados** |
| **Facebook** | Funciona apenas em **Pages**, não em perfis pessoais |
| **YouTube** | ~6 uploads/dia (cota 10k unidades); posts automáticos públicos exigem auditoria do Google |
| **X (Twitter)** | Plano Free: **500 posts/mês** |
| **LinkedIn** | Token expira em **60 dias** (exige nova autenticação OAuth) |
| **Postiz API** | Limite de **30 requisições/hora** |
| **Vídeo** | Apenas formato **MP4** |

---

## Parar / Reiniciar os containers

```bash
# Parar
docker compose down

# Parar e apagar os dados (banco e uploads)
docker compose down -v

# Reiniciar
docker compose restart

# Ver logs
docker compose logs -f postiz
```

---

## Referências

- [Postiz GitHub](https://github.com/gitroomhq/postiz-app)
- [Postiz Docs](https://docs.postiz.com)
- [Meta for Developers](https://developers.facebook.com)
- [TikTok for Developers](https://developers.tiktok.com)
- [Google Cloud Console](https://console.cloud.google.com)
- [X Developer Portal](https://developer.x.com)
- [LinkedIn Developers](https://developer.linkedin.com)
- [Relatório completo de APIs](doc/relatorio-redes-sociais-apis.md)
