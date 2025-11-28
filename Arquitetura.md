# 🏗️ Arquitetura do Sistema

Esta página documenta a arquitetura do LM Conciliation utilizando o modelo C4.

---

## Visão Geral

O sistema segue uma arquitetura de **três camadas** (3-tier):

| Camada | Tecnologia | Hospedagem |
|--------|------------|------------|
| Apresentação | React SPA | AWS S3 + CloudFront |
| Aplicação | FastAPI (Python) | AWS EC2 + Nginx |
| Dados | PostgreSQL | AWS EC2 |

---

## Diagrama C4 - Nível 1: Contexto

```mermaid
flowchart TB
    Usuario["👤 Analista Financeiro"]
    
    subgraph Sistema["LM Conciliation"]
        App["💰 Sistema de Conciliação Bancária Automatizada"]
    end

    subgraph Externos["Sistemas Externos"]
        SendGrid["📧 SendGrid"]
        DuckDNS["🌐 DuckDNS"]
        LetsEncrypt["🔒 Let's Encrypt"]
    end

    Usuario -->|"Upload, Conciliação, Resultados"| App
    App -->|"Emails"| SendGrid
    App -->|"DNS"| DuckDNS
    App -->|"SSL"| LetsEncrypt
```

---

## Diagrama C4 - Nível 2: Contêineres

```mermaid
flowchart TB
    Usuario["👤 Usuário"]

    subgraph AWS["☁️ Amazon Web Services"]
        Frontend["🖥️ Frontend<br/>React SPA<br/>S3 + CloudFront"]
        Backend["⚙️ Backend<br/>FastAPI<br/>EC2 + Nginx"]
        DB[("🗄️ PostgreSQL<br/>EC2")]
    end

    Usuario -->|"HTTPS"| Frontend
    Frontend -->|"REST API"| Backend
    Backend -->|"SQL"| DB
```

---

## Diagrama C4 - Nível 3: Componentes

```mermaid
flowchart TB
    subgraph Routers["API Layer"]
        R1["🔐 Auth Router"]
        R2["📤 Upload Router"]
        R3["⚡ Reconcile Router"]
        R4["📜 History Router"]
    end

    subgraph Services["Service Layer"]
        S1["🔑 AuthService"]
        S2["📧 EmailService"]
    end

    subgraph Core["Processing Layer"]
        C1["📄 CSVProcessor"]
        C2["📑 PDFProcessor"]
        C3["🔄 ReconciliationProcessor"]
    end

    subgraph Models["Data Layer"]
        M1["👤 User"]
        M2["📊 Reconciliation"]
        M3["🔗 Match"]
        M4["⚙️ Settings"]
    end

    DB[("🗄️ PostgreSQL")]

    R1 --> S1
    R2 --> C1
    R2 --> C2
    R3 --> C3
    S1 --> M1
    C3 --> M2
    C3 --> M3
    M1 --> DB
    M2 --> DB
    M3 --> DB
    M4 --> DB
```

---

## Modelo de Dados (ER)

```mermaid
erDiagram
    users {
        int id PK
        string email UK
        string hashed_password
        string name
        datetime created_at
    }

    settings {
        int id PK
        int user_id FK
        int date_tolerance
        float value_tolerance
        int similarity_threshold
    }

    reconciliations {
        int id PK
        int user_id FK
        string bank_file_name
        string system_file_name
        int total_bank
        int total_system
        int matched_count
        json results_json
        datetime created_at
    }

    matches {
        int id PK
        int reconciliation_id FK
        json bank_transaction
        json system_transaction
        string match_type
        float confidence_score
        string justification
    }

    users ||--o| settings : "has"
    users ||--o{ reconciliations : "creates"
    reconciliations ||--o{ matches : "contains"
```

---

## Fluxo de Dados

```mermaid
flowchart LR
    A["📤 Upload"] --> B["👁️ Preview"]
    B --> C["🗂️ Mapear"]
    C --> D["⚡ Processar"]
    D --> E["📊 Resultado"]
```

---

## Arquitetura de Deploy

```mermaid
flowchart TB
    Internet["🌐 Internet"]
    
    subgraph CloudFront["AWS CloudFront"]
        CDN["🚀 CDN + HTTPS"]
    end

    subgraph S3["AWS S3"]
        Static["📦 React Build"]
    end

    subgraph EC2["AWS EC2"]
        Nginx["🔀 Nginx + SSL"]
        FastAPI["⚙️ FastAPI:8000"]
        Postgres[("🗄️ PostgreSQL:5432")]
    end

    Internet --> CDN
    CDN --> Static
    Internet --> Nginx
    Nginx --> FastAPI
    FastAPI --> Postgres
```

---

## Pipeline CI/CD

```mermaid
flowchart LR
    A["📤 Push main"] --> B["🧪 Testes"]
    B --> C["🔍 SonarCloud"]
    C --> D["🔨 Build"]
    D --> E["🚀 Deploy EC2"]
    D --> F["🚀 Deploy S3"]
    F --> G["🔄 Invalidate CloudFront"]
```

---

## Decisões Arquiteturais

### ADR-001: Separação Frontend/Backend

| | |
|---|---|
| **Decisão** | SPA React + API REST FastAPI |
| **Motivo** | Deploy independente, escalabilidade |

### ADR-002: PostgreSQL

| | |
|---|---|
| **Decisão** | PostgreSQL 15 no EC2 |
| **Motivo** | ACID, JSON support, ferramentas maduras |

### ADR-003: AWS

| | |
|---|---|
| **Decisão** | EC2 + S3 + CloudFront |
| **Motivo** | Free Tier, HTTPS, alta disponibilidade |

### ADR-004: Fuzzy Matching

| | |
|---|---|
| **Decisão** | Fuzzywuzzy (Levenshtein) |
| **Motivo** | Tolerância a erros, threshold configurável |