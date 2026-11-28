# Umami Analytics — Plataforma Soberana (Cloud & Vercel)

[![Deploy with Vercel](https://vercelbadge.vercel.app/api/MateusCelestinoProX/umami)](https://umami-chi-topaz.vercel.app)
[![Neon Database](https://img.shields.io/badge/Database-Neon%20Postgres%20(sa--east--1)-00E599.svg)](https://neon.tech)
[![Next.js](https://img.shields.io/badge/Next.js-15-black.svg)](https://nextjs.org)
[![Author](https://img.shields.io/badge/Author-Mateus%20Celestino-red.svg)](https://github.com/MateusCelestinoProX)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Instância oficial do **Umami Analytics** para o ecossistema digital unificado **Mateus Celestino Pro X**. Hospedada na infraestrutura serverless da **Vercel** com banco de dados **Neon PostgreSQL Serverless (AWS sa-east-1)**.

---

## 🌐 URLs de Produção & Infraestrutura

- **Produção Vercel Principal**: `https://umami-chi-topaz.vercel.app`
- **Domínio de Equipe**: `https://umami-mcp-team.vercel.app`
- **Endpoint do Tracker**: `https://umami-chi-topaz.vercel.app/script.js`
- **Endpoint de Ingestão**: `https://umami-chi-topaz.vercel.app/api/send`
- **Banco de Dados**: Neon PostgreSQL Serverless em `sa-east-1` (São Paulo) com pooler PgBouncer de alta concorrência.

---

## ⚡ Remodelação de Telemetria: Pages & Sources Universal

O backend foi reestruturado para suportar simultaneamente a versão Web Desktop e o aplicativo móvel nativo Android, eliminando falhas de "No data available":

### 1. Normalização de Parâmetros de Métricas (`/api/websites/{websiteId}/metrics`)
- **Páginas**: Os aliases `url`, `page` e `pages` são automaticamente mapeados e convertidos para `path` (`url_path`), garantindo compatibilidade reversa com clientes Umami v1 e apps legados.
- **Fontes (Sources)**: Os aliases `source` e `sources` são mapeados para `referrer` (`referrer_domain`).

### 2. Atribuição de Tráfego Direto (`(direct)`)
- Por padrão, requisições de tráfego direto gravavam `referrer_domain` nulo ou string vazia, sendo expurgadas pela query SQL original (`referrer_domain != ''`).
- Foi introduzida a atribuição canônica via `COALESCE(NULLIF(referrer_domain, ''), '(direct)')`, consolidando acessos diretos nos dashboards e preservando domínios externos (`google.com`, `instagram.com`, `linkedin.com`, `github.com`).
- Tratamento no componente desktop `MetricLabel.tsx` para renderizar `(direct)` com ícone e sem links externos quebrados.

### 3. Captura Abrangente de Campanhas & Parâmetros de Visitantes
- **UTMs**: `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`.
- **Click IDs**: `gclid`, `fbclid`, `msclkid`, `ttclid`, `li_fat_id`, `twclid`.
- **Dispositivo & Sessão**: Browser, OS, Device (`mobile`, `laptop`, `desktop`, `tablet`), tela (`screen`), idioma (`language`), país e cidade.
- **Eventos Customizados**: Disparos `event_type = 2` com persistência em `event_data`.

---

## 🎯 Sites Cadastrados no Ecossistema

| Website ID | Nome do Projeto | Domínio Monitorado |
|---|---|---|
| `7d08aa9c-5f3e-4c86-b6d0-b8094230b543` | **MCP SOCIAL PRO** | `social-matrix-brown.vercel.app` |
| `482f25fc-b97b-41da-80da-4f780f093655` | **MCP BUSINESS OS** | `mcp-business-os.vercel.app` |
| `393e9cb4-76d0-4c44-8fac-13b8d0f2fcca` | **SITE FOTOGRAFIA** | `mcp-photo.vercel.app` |
| `25aa84f9-10ba-4b4e-806f-f931c5ca6c51` | **SITE VISUALS** | `mcp-visuals.vercel.app` |
| `f4cb9526-35ff-4975-9e7b-1691b79800c2` | **MCP OS EXECUTIVE** | `mcpos-xxx-os-eight.vercel.app` |

---

## 📦 Como Integrar nos Projetos

Adicione a tag assíncrona oficial no `<head>` do seu site ou componente de layout:

```html
<script
  defer
  src="https://umami-chi-topaz.vercel.app/script.js"
  data-website-id="SEU_WEBSITE_ID_AQUI"
></script>
```

Em projetos Next.js (App Router):
```tsx
import Script from 'next/script';

<Script
  strategy="afterInteractive"
  src="https://umami-chi-topaz.vercel.app/script.js"
  data-website-id="482f25fc-b97b-41da-80da-4f780f093655"
/>
```

---

## 🛡️ Governança & Git

- **Repositório Oficial**: `https://github.com/MateusCelestinoProX/umami.git`
- **Identidade de Commit Homologada**: `Mateus Celestino <202405039459@alunos.estacio.br>`
- **Deploy Automático**: Vercel CI/CD integrado ao branch `master`.
