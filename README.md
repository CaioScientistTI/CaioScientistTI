# Caio Farias

**Desenvolvedor Full-Stack em transição · Dados & BI · Automação e Engenharia com Agentes de IA · Campinas, SP**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Caio%20Farias-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/caio-andrade-ad%C3%A3o-farias-a09bb2288)
[![Projeto em Produção](https://img.shields.io/badge/Live%20Case-Abba%20Log%20Produção-06264D?style=for-the-badge&logo=vercel&logoColor=FFD400)](https://aplicativo-abbalog.vercel.app)
[![PWA Android & iOS](https://img.shields.io/badge/App%20PWA-Android%20%26%20iOS-FFD400?style=for-the-badge&logo=pwa&logoColor=06264D)](https://aplicativo-abbalog.vercel.app/app)

Analista de Dados na **Abba Log Transportes** desde janeiro de 2023, unindo vivência real de operação logística (fretes, custos, indicadores e automação) com **desenvolvimento de software full-stack** e **workflows de engenharia assistidos por Agentes de IA** — sempre com revisão humana rigorosa, arquitetura modular, testes automatizados e resultado verificável em produção.

Estudante de **Ciências Biológicas na Unicamp** (ingresso via ENEM em março de 2024 · conclusão prevista no 2º semestre de 2028).

---

## Case Principal em Produção — [Aplicativo-AbbaLog](https://github.com/CaioScientistTI/Aplicativo-AbbaLog)

Sistema full-stack completo (**Next.js 16 + TypeScript + Django 5 / DRF + PostgreSQL**) construído do zero para uma transportadora real em Campinas/SP, publicado em produção sob um único domínio HTTPS (**Vercel Services**):

| Site Institucional SEO + Cotação Guiada (5 etapas) | Frota Real (`/frota`) | App Operacional PWA (Android & iOS) |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/CaioScientistTI/Aplicativo-AbbaLog/main/docs/screenshots/site-home-desktop.png" alt="Site Institucional S1 da Abba Log" width="320" /> | <img src="https://raw.githubusercontent.com/CaioScientistTI/Aplicativo-AbbaLog/main/docs/screenshots/site-frota-desktop.png" alt="Frota Real da Abba Log" width="320" /> | <img src="https://raw.githubusercontent.com/CaioScientistTI/Aplicativo-AbbaLog/main/docs/screenshots/app-pwa-mobile.png" alt="App Operacional PWA A2 em iPhone" width="150" /> |

**Links ao vivo:** **[Site em produção](https://aplicativo-abbalog.vercel.app)** · **[App Operacional PWA](https://aplicativo-abbalog.vercel.app/app)** · **[Painel do Gestor](https://aplicativo-abbalog.vercel.app/app/gestor)** · **[API Healthcheck](https://aplicativo-abbalog.vercel.app/api/v1/health/)** · **[Arquitetura e Contrato da API](https://github.com/CaioScientistTI/Aplicativo-AbbaLog/blob/main/api/API_CONTRACT.md)**

### Engenharia aplicada (revisão técnica e hardening P0 / P1 / P2)

| Desafio real | Solução técnica implementada | Evidência verificável |
| --- | --- | --- |
| **Segurança de acesso e PIN curto** | Hash PBKDF2 (`make_password`), sessões Bearer SHA-256 com TTL e `401 WWW-Authenticate`, rate limiting em banco por conta + origem (IP+UA) com bloqueio progressivo (`429 Retry-After`), revogação global de sessões e provisionamento protegido de uso único do primeiro Gestor (`GESTOR_BOOTSTRAP_CODE` + lock singleton). | `test_security_and_auth.py` (6 testes) + validação HTTP ao vivo (`403`/`401`) |
| **Operação em campo sem sinal 4G** | PWA instalável (Android & iPhone) com **fila offline persistente em IndexedDB**, persistência incremental do vínculo `localTripRef → serverTripId`, mutex contra flushes simultâneos, recuperação após fechar/reabrir o app e estados explícitos (`Salvo localmente`, `Aguardando envio`, `Sincronizando`, `Sincronizado`, `Falhou`). | `web/tests/offline-queue.test.ts` (3 testes de falha parcial + mutex) |
| **Concorrência e idempotência** | `transaction.atomic()` + `select_for_update()` no início/encerramento de viagens; bloqueio de duplo início (`409`); encerramento idempotente por `stop_sync_id` (`200` no reenvio sem duplicar fotos/pontos/auditoria; `409` em encerramento repetido). | `test_trips_integrity.py` (6 testes críticos) |
| **Auditoria financeira e GPS ruidoso** | Congelamento de tarifa R$/km e fator regional no início da viagem (`rates_locked_at`); filtro Haversine contra pontos `mock`, baixa precisão (`>150m`) e saltos impossíveis; ajuste manual auditado para cima ou para baixo; exportação CSV/PDF (ReportLab). | `services/trips.py` + `services/reports.py` + trilha `AuditLog` |
| **Fotografias com privacidade (LGPD)** | Validação de MIME, tamanho máximo e **magic bytes** (JPEG/PNG/WebP), gravação em storage privado fora do banco (PostgreSQL guarda apenas chave, tamanho e SHA-256) e entrega autenticada com isolamento por dono/gestor. | `/trips/<id>/photos/<photo_id>/content/` + testes de acesso `401`/`403`/`200` |
| **Aquisição mensurável e LGPD** | SEO técnico (`sitemap.xml`, `robots.txt`, JSON-LD), Google Consent Mode v2 Basic (`denied` por padrão), anti-spam/deduplicação de leads e conversão offline `lead_qualified` com telefone em SHA-256. | `test_crm_and_reports.py` + Playwright E2E (0 falhas HTTP/JS) |

> *Transparência:* dados comerciais privados (placas, tarifas, chaves) não ficam no código-fonte. Limites conhecidos — como restrição de GPS em segundo plano com tela bloqueada em PWA — são documentados abertamente no repositório.

---

## Como uso Agentes de IA e Automação no desenvolvimento

Em vez de gerar código sem critério, estruturo o ciclo de entrega com **Agentes de IA sob revisão técnica humana (Human-in-the-Loop)**:

1. **Especificação e arquitetura antes do código:** definição de requisitos de negócio, modelo de dados, Design Tokens únicos e contrato de API (`/api/v1`) antes da implementação.
2. **Aceleração com Agentes de IA + automação de workflows:** uso de agentes para scaffolding full-stack, modularização (`views/` e `services/` por domínio), geração de migrações, automação de pipelines e documentação técnica viva.
3. **Revisão crítica e hardening (P0 → P1 → P2):** auditoria de segurança, concorrência, idempotência, falhas de rede/offline e validação de entradas — transformando cada achado em teste automatizado que prova a correção.
4. **Verificação ponta a ponta:** suítes automatizadas (**15 testes Django + 3 testes de fila offline**), `tsc --noEmit`, `eslint` (0 avisos), build de produção Next.js, checagem visual/HTTP em produção com **Playwright** e pipeline **GitHub Actions CI**.

---

## Outros Projetos e Automação

### Sistemas Web & Protótipos
- **Brechó Desapegos Acessíveis** — sistema web para peças únicas: vitrine, provador interativo, sacola/combo, frete por CEP, reserva com prazo e painel da dona. *Em teste; pagamento/frete reais em validação.* [Landing](https://muse.ai/s/brecho-desapegos-acessiveis-xjxu78xix0xnpxsjxz/cMJq2I_ii6DMBAECxIkD8hTGmyHz1h_sXKK8utgccdM) · [Sistema](https://muse.ai/s/brecho-desapegos-sistema-pxj78xjc1nxvxexl/26iXWSmE7r98-ujxhgnZll8BQmMqxUt_4O8zsmeh144)
- **Presença que Vende** — experiência interativa para pequenos comércios sem site: diagnóstico, jornada Google → Instagram → WhatsApp, oferta piloto e controle de prospects. [Ver demonstração](https://muse.ai/s/presenca-que-vende-pequenos-negocios-xmxw7axpyxoxowki/mUsqOWIDFmEjyaImWjrFXNP9P9DHn-OzvFcr6vsEPCc)
- **[GeneShield](https://github.com/CaioScientistTI/GeneShield)** — protótipo anti-golpe brasileiro (Pix, WhatsApp, links, QR) e laboratório genômico local. *Protótipo educacional; não é antivírus nem produto médico.*

### Dados, BI & Automação em Python
- **[dashboard-logistica-fretes](https://github.com/CaioScientistTI/dashboard-logistica-fretes)** — indicadores de logística documentados no Looker Studio (entregas no prazo, custo por rota, fretes por cliente · dados fictícios).
- **[inventory-reservation-engine](https://github.com/CaioScientistTI/Python/tree/main/works/inventory-reservation-engine)** — motor em Python de reserva de estoque/item único com expiração e confirmação (`3 testes`).
- **[order-routing-simulator](https://github.com/CaioScientistTI/Python/tree/main/works/order-routing-simulator)** — simulador de roteirização, custo/km, margem e atraso (`2 testes`).
- **[spreadsheet-automation-toolkit](https://github.com/CaioScientistTI/Python/tree/main/works/spreadsheet-automation-toolkit)** — automação de limpeza de CSV e agregação por grupo para BI (`2 testes`).

### Telemetria & Exploração em Baixo Nível
- **[sensor-telemetry-analyzer](https://github.com/CaioScientistTI/sensor-telemetry-analyzer)** (`Python`) · **[production-oee-tracker](https://github.com/CaioScientistTI/production-oee-tracker)** (`C#`) · **[embedded-thermal-controller](https://github.com/CaioScientistTI/embedded-thermal-controller)** (`C`) · **[can-frame-decoder](https://github.com/CaioScientistTI/can-frame-decoder)** (`C++`)

---

## Stack Técnica

| Camada | Tecnologias e práticas |
| --- | --- |
| **Frontend & PWA** | TypeScript · JavaScript · React 19 · Next.js 16 (App Router) · HTML5/CSS3 · Design Tokens · IndexedDB · Service Workers · PWA (Android & iOS) |
| **Backend & Banco** | Python · Django 5 · Django REST Framework · PostgreSQL (Neon) · SQL · RBAC · Transações & Idempotência · ReportLab (PDF) |
| **Automação, IA & QA** | Workflows com Agentes de IA (Human-in-the-Loop) · Code Review & Hardening P0/P1/P2 · Playwright (E2E) · Django TestCase · `node:test` · ESLint · GitHub Actions CI · Power Automate |
| **Dados, BI & Cloud** | Power BI · Looker Studio · Excel Avançado · GA4 & Consent Mode v2 (LGPD) · Vercel (Services) · Azure · Git & GitHub |
| **Outras linguagens** | C# · C · C++ *(projetos de telemetria, OEE e protocolos)* |

---

## Princípios de trabalho

> **Problema primeiro, código depois.** Testes, resultado verificável, sem métrica inflada. Protótipo é chamado de protótipo; limite conhecido é documentado.

📫 **Contato e oportunidades (Dev Full-Stack Júnior / Automação & IA / Dados):** [LinkedIn](https://www.linkedin.com/in/caio-andrade-ad%C3%A3o-farias-a09bb2288)
