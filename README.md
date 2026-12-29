# Caio Farias

**Full-Stack Developer · Automação & Engenharia com Agentes de IA · Dados & BI · Campinas, SP (Remoto / Híbrido)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Caio%20Farias-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/caio-andrade-ad%C3%A3o-farias-a09bb2288)
[![Live Production](https://img.shields.io/badge/Produção-Abba%20Log%20Site-06264D?style=for-the-badge&logo=vercel&logoColor=FFD400)](https://aplicativo-abbalog.vercel.app)
[![PWA Android & iOS](https://img.shields.io/badge/App%20PWA-Android%20%26%20iOS-FFD400?style=for-the-badge&logo=pwa&logoColor=06264D)](https://aplicativo-abbalog.vercel.app/app)
[![CI Status](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/actions/workflows/ci.yml/badge.svg)](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/actions/workflows/ci.yml)

Analista de Dados na **Abba Log Transportes** desde janeiro de 2023 e construtor de **sistemas full-stack e automações com Agentes de IA em produção**. Uno vivência real de operação (fretes, custos, indicadores e atendimento) à engenharia moderna de software — usando agentes de IA para acelerar entrega, com **especificação clara, revisão técnica rigorosa, hardening de segurança/concorrência e testes automatizados**.

Estudante de **Ciências Biológicas na Unicamp** (ingresso via ENEM em março de 2024 · conclusão prevista no 2º semestre de 2028).

---

## O que eu entrego para empresas

- **Do problema de negócio ao produto no ar:** especificação, Design System, frontend (**Next.js / React / TypeScript**), API REST (**Python / Django / DRF**), banco **PostgreSQL** e publicação contínua (**Vercel + GitHub Actions**).
- **Engenharia assistida por Agentes de IA com padrão de produção:** orquestração de agentes para scaffolding, refatoração modular, contratos de API e documentação viva — sempre sob **revisão humana crítica (Human-in-the-Loop)** para eliminar falhas de segurança, corrida de dados e regressões.
- **Automação de fluxos e QA contínuo:** pipelines em **Python** para ETL/BI, suítes automatizadas (`Django TestCase`, `node:test`), validação E2E em produção com **Playwright**, lint rigoroso (`eslint` com 0 avisos) e CI automatizado.
- **Dados que viram software e margem:** modelagem de KPIs operacionais (OTIF, custo/km, margem por rota), rastreamento conforme **LGPD** (GA4 + Google Consent Mode v2) e relatórios auditáveis em **CSV e PDF**.

---

## Case Principal em Produção — [Aplicativo-AbbaLog](https://github.com/CaioScientistTI/Aplicativo-AbbaLog)

Plataforma full-stack construída do zero para uma transportadora real em Campinas/SP, publicada sob um único domínio HTTPS (**Vercel Services**): site comercial focado em conversão, aplicativo operacional **PWA instalável (Android & Apple iOS)**, painel restrito do gestor e API REST `/api/v1`.

| Site Institucional SEO + Cotação Guiada (5 etapas) | Frota Real (`/frota`) | App Operacional PWA (Android & iOS) |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/CaioScientistTI/Aplicativo-AbbaLog/main/docs/screenshots/site-home-desktop.png" alt="Site Institucional S1 da Abba Log" width="320" /> | <img src="https://raw.githubusercontent.com/CaioScientistTI/Aplicativo-AbbaLog/main/docs/screenshots/site-frota-desktop.png" alt="Frota Real da Abba Log" width="320" /> | <img src="https://raw.githubusercontent.com/CaioScientistTI/Aplicativo-AbbaLog/main/docs/screenshots/app-pwa-mobile.png" alt="App Operacional PWA A2 em iPhone" width="150" /> |

**Acesse em produção:** **[Site Oficial](https://aplicativo-abbalog.vercel.app)** · **[App Operacional PWA](https://aplicativo-abbalog.vercel.app/app)** · **[Painel do Gestor](https://aplicativo-abbalog.vercel.app/app/gestor)** · **[API Healthcheck](https://aplicativo-abbalog.vercel.app/api/v1/health/)** · **[Contrato da API](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/API_CONTRACT.md)** · **[Pipeline CI](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/actions/workflows/ci.yml)**

### Prova técnica: auditoria e hardening (P0 / P1 / P2)

Cada risco identificado em revisão técnica virou código defensivo modular + teste automatizado verificável no repositório:

| Desafio real de produção | Solução de engenharia implementada | Código & prova verificável |
| --- | --- | --- |
| **Escalação de privilégio e PIN curto** | Cadastro público bloqueia `GESTOR` (`403`); primeiro gestor só é provisionado via código secreto de uso único (`GESTOR_BOOTSTRAP_CODE`) com lock singleton atômico; PIN com hash PBKDF2, sessões Bearer SHA-256 com TTL (`401 WWW-Authenticate`), rate limiting em banco por conta + origem (IP+UA) com `429 Retry-After` e revogação global de sessões. | [`auth_security.py`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/core/services/auth_security.py) · [`test_security_and_auth.py`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/core/tests/test_security_and_auth.py) |
| **Operação em campo sem 4G (Offline-First)** | PWA instalável (Android & iPhone) com **fila persistente em IndexedDB**, persistência incremental de `localTripRef → serverTripId` após cada etapa, mutex contra flushes concorrentes, recuperação após fechar/reabrir o app e status claros na UI (`Salvo localmente`, `Aguardando envio`, `Sincronizando`, `Sincronizado`, `Falhou`). | [`offline-queue.ts`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/web/src/lib/offline-queue.ts) · [`offline-queue.test.ts`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/web/tests/offline-queue.test.ts) |
| **Concorrência e idempotência de viagens** | `transaction.atomic()` + `select_for_update()` em início, GPS, fotos e encerramento; bloqueio de duplo início (`409`); encerramento idempotente por `stop_sync_id` (`200` no reenvio sem duplicar registros; `409` em encerramento repetido). | [`trips.py`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/core/services/trips.py) · [`test_trips_integrity.py`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/core/tests/test_trips_integrity.py) |
| **Auditoria financeira e GPS ruidoso** | Congelamento da tarifa R$/km e fator regional no início da viagem (`rates_locked_at`) preservando histórico; filtro Haversine contra pontos `mock`, baixa precisão (`>150m`) e saltos impossíveis; ajuste manual auditado para cima ou para baixo; exportação CSV e PDF (ReportLab). | [`trips.py`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/core/services/trips.py) · [`reports.py`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/core/services/reports.py) |
| **Privacidade de fotos (LGPD)** | Validação de MIME, tamanho máximo e **magic bytes** reais (JPEG/PNG/WebP); armazenamento privado fora do banco (PostgreSQL guarda apenas chave, tamanho e SHA-256) com entrega autenticada isolada por dono/gestor. | [`photos.py`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/core/services/photos.py) |
| **SEO técnico, CRM anti-spam e LGPD** | `sitemap.xml`, `robots.txt`, JSON-LD, Google Consent Mode v2 Basic (`denied` por padrão), proteção anti-spam/deduplicação em janela de 2 min e conversão offline `lead_qualified` com telefone em SHA-256. | [`test_crm_and_reports.py`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/core/tests/test_crm_and_reports.py) · [`AnalyticsAndConsent.tsx`](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/web/src/components/AnalyticsAndConsent.tsx) |

> *Transparência:* dados comerciais privados (placas, tarifas reais e chaves) não ficam no código-fonte. Limites conhecidos — como restrição de GPS em segundo plano com tela bloqueada em PWA — são documentados abertamente.

---

## Case 2 (IA Offline & AppSec) — [aegis-local-ai](https://github.com/CaioScientistTI/aegis-local-ai)

[![CI — Aegis Local AI](https://github.com/CaioScientistTI/aegis-local-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/CaioScientistTI/aegis-local-ai/actions/workflows/ci.yml)

Plataforma individual de **Agentes de IA 100% offline (Ollama)**, **Banco de Dados RAG Híbrido local** (SQLite WAL + FTS5 BM25 + embeddings vetoriais com deduplicação SHA-256) e **Auditor AppSec defensivo P0/P1/P2** mapeado para OWASP Top 10/CWE com **exportação de laudo executivo em PDF** e acesso remoto seguro via **Tailscale VPN** (modo remoto fail-closed exigindo Bearer token).

| Workspace Multi-Agentes + RAG Offline | Auditor AppSec P0/P1/P2 + Laudo PDF |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/CaioScientistTI/aegis-local-ai/main/docs/screenshots/aegis-workspace.png" alt="Workspace Multi-Agentes Aegis Local AI" width="380" /> | <img src="https://raw.githubusercontent.com/CaioScientistTI/aegis-local-ai/main/docs/screenshots/aegis-appsec-audit.png" alt="Auditor AppSec Aegis Local AI" width="380" /> |

- **Guardrails verificados em CI:** allowlist obrigatória bloqueando Path Traversal (`../`) e diretórios sensíveis (`403` + `audit_logs`), redação automática de segredos nos laudos, zero `innerHTML` na UI e **auto-auditoria do próprio código com score 100/100** (`9/9 testes pytest` + GitHub Actions CI).

---

## Como opero workflows com Agentes de IA (Human-in-the-Loop)

```text
[1. Especificação]  ──▶  [2. Construção com Agentes]  ──▶  [3. Auditoria P0/P1/P2]  ──▶  [4. Verificação & CI]
 Domínio, Design          Monorepo modular (`views/`,       Segurança, concorrência,      15 testes Django + 3 testes
 Tokens e contrato        `services/`, App Router,          offline IndexedDB, LGPD e     IndexedDB, ESLint 0 avisos,
 `/api/v1` antes          migrations e docs vivas)          validação estrita de inputs   tsc, Playwright E2E e CI
```

Esse método reduz drasticamente o tempo de entrega sem abrir mão de **código legível, modular, seguro e auditável** — exatamente o que empresas precisam ao adotar IA em engenharia de software.

---

## Outros Projetos de Software, Dados e Automação

### Dados, BI & Automação em Python
- **[dashboard-logistica-fretes](https://github.com/CaioScientistTI/dashboard-logistica-fretes)** — modelagem de indicadores logísticos no **Looker Studio** + script Python auditável com testes automatizados sobre dataset fictício de 420 entregas (OTIF, custo/km, margem por rota e ranking de clientes).
- **[inventory-reservation-engine](https://github.com/CaioScientistTI/Python/tree/main/works/inventory-reservation-engine)** — motor em Python para reserva de estoque/item único com expiração e confirmação (`3 testes`).
- **[order-routing-simulator](https://github.com/CaioScientistTI/Python/tree/main/works/order-routing-simulator)** — simulador em Python de roteirização, custo/km, margem e atraso (`2 testes`).
- **[spreadsheet-automation-toolkit](https://github.com/CaioScientistTI/Python/tree/main/works/spreadsheet-automation-toolkit)** — automação em Python de limpeza de CSV e agregação por grupo para BI (`2 testes`).

### Sistemas Web & Protótipos
- **Brechó Desapegos Acessíveis** — sistema web para peças únicas: vitrine, provador interativo, sacola/combo, frete por CEP, reserva com prazo e painel da dona. *Em teste; pagamento/frete reais em validação.* [Landing](https://muse.ai/s/brecho-desapegos-acessiveis-xjxu78xix0xnpxsjxz/cMJq2I_ii6DMBAECxIkD8hTGmyHz1h_sXKK8utgccdM) · [Sistema](https://muse.ai/s/brecho-desapegos-sistema-pxj78xjc1nxvxexl/26iXWSmE7r98-ujxhgnZll8BQmMqxUt_4O8zsmeh144)
- **Presença que Vende** — experiência interativa para pequenos comércios sem site: diagnóstico, jornada Google → Instagram → WhatsApp, oferta piloto e controle de prospects. [Demonstração](https://muse.ai/s/presenca-que-vende-pequenos-negocios-xmxw7axpyxoxowki/mUsqOWIDFmEjyaImWjrFXNP9P9DHn-OzvFcr6vsEPCc)
- **[GeneShield](https://github.com/CaioScientistTI/GeneShield)** — protótipo anti-golpe brasileiro (Pix, WhatsApp, links, QR) e laboratório genômico local. *Protótipo educacional; não é antivírus nem produto médico.*

### Telemetria & Sistemas em Baixo Nível
- **[sensor-telemetry-analyzer](https://github.com/CaioScientistTI/sensor-telemetry-analyzer)** (`Python`) · **[production-oee-tracker](https://github.com/CaioScientistTI/production-oee-tracker)** (`C#`) · **[embedded-thermal-controller](https://github.com/CaioScientistTI/embedded-thermal-controller)** (`C`) · **[can-frame-decoder](https://github.com/CaioScientistTI/can-frame-decoder)** (`C++`)

---

## Stack Técnica

| Camada | Tecnologias e práticas |
| --- | --- |
| **Frontend & PWA** | TypeScript · JavaScript · React 19 · Next.js 16 (App Router) · HTML5/CSS3 · Design Tokens · IndexedDB · Service Workers · PWA (Android & iOS) |
| **Backend & Banco** | Python · Django 5 · Django REST Framework · PostgreSQL (Neon) · SQL · RBAC · Transações & Idempotência · ReportLab (PDF) |
| **Automação, IA & QA** | Engenharia com Agentes de IA (Human-in-the-Loop) · Code Review & Hardening P0/P1/P2 · Playwright (E2E) · Django TestCase · `node:test` · ESLint · GitHub Actions CI · Power Automate |
| **Dados, BI & Cloud** | Power BI · Looker Studio · Excel Avançado · GA4 & Consent Mode v2 (LGPD) · Vercel (Services) · Azure · Git & GitHub |
| **Outras linguagens** | C# · C · C++ *(projetos de telemetria, OEE e protocolos)* |

---

## Princípios de trabalho

> **Problema primeiro, código depois.** Testes, resultado verificável, sem métrica inflada. Protótipo é chamado de protótipo; limite conhecido é documentado.

📫 **Aberto a oportunidades (CLT, PJ ou projetos):** Desenvolvedor Full-Stack · Automação & Agentes de IA · Engenharia de Dados/BI · **Campinas/SP e Remoto** → **[Fale comigo no LinkedIn](https://www.linkedin.com/in/caio-andrade-ad%C3%A3o-farias-a09bb2288)**
