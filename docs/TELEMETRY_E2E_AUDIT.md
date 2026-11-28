# Relatório de Auditoria & Validação E2E de Telemetria — Umami Analytics

**Data da Auditoria**: 27 de Novembro de 2026  
**Operador Responsável**: Mateus Celestino Pro X (`202405039459@alunos.estacio.br`)  
**Instância Testada**: `https://umami-chi-topaz.vercel.app` (Vercel Production)  
**Banco de Dados**: Neon PostgreSQL Serverless (`sa-east-1` pooler)  

---

## 1. Escopo da Auditoria
Validação em nível de protocolo e banco de dados de todos os vetores de telemetria coletados a partir dos 5 sites integrados ao ecossistema:
1. `7d08aa9c-5f3e-4c86-b6d0-b8094230b543` — MCP SOCIAL PRO
2. `482f25fc-b97b-41da-80da-4f780f093655` — MCP BUSINESS OS
3. `393e9cb4-76d0-4c44-8fac-13b8d0f2fcca` — SITE FOTOGRAFIA
4. `25aa84f9-10ba-4b4e-806f-f931c5ca6c51` — SITE VISUALS
5. `f4cb9526-35ff-4975-9e7b-1691b79800c2` — MCP OS EXECUTIVE

---

## 2. Metodologia de Teste Executada
Para cada site cadastrado, foram disparadas 4 requisições no endpoint de ingestão `/api/send`:
- **Vetor A (Tráfego Direto)**: Requisição com caminho `/`, sem referrer e User-Agent Desktop Mac OS Chrome.
- **Vetor B (Busca Orgânica)**: Requisição com subrota (`/galeria` ou `/plataforma`), referrer `google.com.br` e User-Agent Mobile iOS Safari.
- **Vetor C (Campanha & Redes Sociais)**: Requisição com rota `/checkout/pro`, referrer `l.instagram.com`, query string completa de UTMs (`utm_source=instagram`, `utm_medium=social_bio`, `utm_campaign=black_friday_2026`, etc.) e User-Agent Android Chrome.
- **Vetor D (Eventos Customizados)**: Disparo de evento `lead_conversion` com payload JSON contendo chaves estruturadas (`plano`, `valor`, `moeda`, `origem`).

---

## 3. Resultados da Persistência (Neon PostgreSQL)

### Tabela `website_event`
- **Total de Eventos Ingeridos**: 21 eventos em menos de 3 minutos.
- **Taxa de Sucesso HTTP**: 100% com status HTTP 200 OK.
- **Rastreamento de Páginas**: 100% de precisão nos caminhos (`/`, `/checkout/pro`, `/plataforma`, `/galeria`, etc.).
- **Rastreamento de Fontes**: Atribuição canônica de `(direct)` para acessos sem referrer e domínios limpos para acessos externos (`google.com.br`, `l.instagram.com`).
- **Parâmetros de Campanha**: Extração automática e preenchimento de todas as colunas de UTM na tabela.

### Tabela `session`
- **Navegadores**: `chrome`, `chromium-webview`, `ios`.
- **Sistemas Operacionais**: `Android OS`, `Mac OS`, `iOS`.
- **Dispositivos**: `mobile`, `laptop`.
- **Telas**: `1080x2400`, `1920x1080`, `390x844`.
- **Idioma**: `pt-BR`.

### Tabela `event_data`
- Eventos customizados registrados com integridade de tipos numéricos (`497.0000`) e alfanuméricos (`Enterprise Pro`, `BRL`, `enxame_ia`).

---

## 4. Validação no App Nativo Android
O pacote `app-release.apk` compilado com a correção foi instalado e executado em dispositivo físico Samsung Galaxy (Android 14) via ADB:
- Os cartões **Pages** e **Sources** agora renderizam imediatamente com carregamento instantâneo.
- O rótulo `📍 (direct)` é exibido com ícone para fontes diretas, eliminando totalmente a tela em branco ou o status "No data available".
