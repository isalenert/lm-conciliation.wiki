# 🏗️ Arquitetura do Sistema (Modelo C4)

Esta página apresenta os diagramas arquitetônicos do sistema LM Conciliation seguindo o modelo C4 (Context, Containers, Components, Code).

---

## 📊 Nível 1: Contexto

O diagrama de contexto mostra como o sistema se encaixa no ambiente, interagindo com usuários e outros sistemas.
```
                    ┌─────────────┐
                    │   Usuário   │
                    │  (Analista  │
                    │ Financeiro) │
                    └──────┬──────┘
                           │
                    Usa    │ [HTTP/HTTPS]
                           │
                           ↓
             ┌─────────────────────────────┐
             │  Sistema LM Conciliation    │
             │   [Software System]         │
             │                             │
             │ Sistema principal que       │
             │ gerencia conciliação de     │
             │ extratos bancários          │
             └─────────────────────────────┘
```

**Descrição:**
- **Usuário (Analista Financeiro)**: Pessoa responsável pela conciliação bancária
- **Sistema LM Conciliation**: Sistema web que automatiza o processo de conciliação

---

## 🐳 Nível 2: Contêineres

O diagrama de contêineres detalha os principais blocos de construção da aplicação.
```
┌────────────────────────────────────────────────────────┐
│              Sistema de Conciliação                    │
│                                                        │
│   ┌─────────────────────────────────────────┐        │
│   │       Aplicação React [React]           │        │
│   │       Frontend web                      │        │
│   └────────────────┬────────────────────────┘        │
│                    │                                   │
│            Consome API [REST/HTTP]                    │
│                    │                                   │
│                    ↓                                   │
│   ┌─────────────────────────────────────────┐        │
│   │    API Python [Python/FastAPI]          │        │
│   │    Backend da aplicação                 │        │
│   └─────┬──────────────────────┬────────────┘        │
│         │                      │                       │
│    Lê/Escreve              Armazena                  │
│      [SQL]               arquivos [S3]                │
│         │                      │                       │
│         ↓                      ↓                       │
│ ┌──────────────┐    ┌──────────────────┐            │
│ │  PostgreSQL  │    │ Sistema Arquivos │            │
│ │ [PostgreSQL] │    │     [AWS S3]     │            │
│ │              │    │                  │            │
│ │ Banco dados  │    │ Armazenamento    │            │
│ │  relacional  │    │    de objetos    │            │
│ └──────────────┘    └──────────────────┘            │
└────────────────────────────────────────────────────────┘
```

**Legenda:**
- 👤 person
- □ container
- □ system boundary

### Descrição dos Contêineres

| Contêiner | Tecnologia | Responsabilidade |
|-----------|------------|------------------|
| **Frontend React** | React 18, Vite, TailwindCSS | Interface do usuário, upload de arquivos, visualização de resultados |
| **API Python** | Python 3.12, FastAPI, Pandas | Processamento de arquivos, algoritmo de conciliação, endpoints REST |
| **PostgreSQL** | PostgreSQL 15 | Persistência de histórico de conciliações e configurações |
| **Sistema de Arquivos** | AWS S3 / Local | Armazenamento temporário de arquivos enviados |

---

## 🧩 Nível 3: Componentes (Backend)

Detalhamento dos componentes do backend:
```
┌──────────────────────────────────────────────┐
│         API Backend (FastAPI)                │
│                                              │
│  ┌────────────────────────────────────┐    │
│  │      API Controllers               │    │
│  │  - upload_controller.py            │    │
│  │  - reconciliation_controller.py    │    │
│  └──────────────┬─────────────────────┘    │
│                 │                            │
│                 ↓                            │
│  ┌────────────────────────────────────┐    │
│  │     Business Logic (Core)          │    │
│  │  - ReconciliationProcessor         │    │
│  │  - CSVProcessor                    │    │
│  │  - PDFProcessor                    │    │
│  │  - DataStandardizer                │    │
│  └──────────────┬─────────────────────┘    │
│                 │                            │
│                 ↓                            │
│  ┌────────────────────────────────────┐    │
│  │      Data Access Layer             │    │
│  │  - ReconciliationRepository        │    │
│  │  - TransactionRepository           │    │
│  └────────────────────────────────────┘    │
└──────────────────────────────────────────────┘
```

### Componentes Principais

#### 1. **ReconciliationProcessor** 🧠
**Responsabilidade:** Lógica central de conciliação

**Métodos principais:**
- `reconcile(bank_df, internal_df, config)` → Executa conciliação
- `_calculate_match_score()` → Calcula similaridade
- `_normalize_dataframes()` → Padroniza dados

**Dependências:**
- FuzzyWuzzy (matching de strings)
- Pandas (manipulação de dados)

#### 2. **CSVProcessor** 📄
**Responsabilidade:** Processamento de arquivos CSV

**Métodos:**
- `read_csv(file_path)` → Lê CSV com encoding automático
- `standardize_data(df)` → Padroniza datas e valores

#### 3. **PDFProcessor** 📑
**Responsabilidade:** Extração de texto de PDFs

**Métodos:**
- `extract_text_from_pdf(file_path)` → Extrai texto
- `parse_bank_statement(text)` → Identifica transações

---

## 🔒 Arquitetura de Segurança
```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │ HTTPS (TLS 1.3)
       ↓
┌─────────────┐
│   Nginx     │ ← Certificado SSL/TLS
│  (Proxy)    │
└──────┬──────┘
       │ HTTP (rede interna)
       ↓
┌─────────────┐
│   FastAPI   │ ← Validação de inputs
│   Backend   │ ← Rate limiting
└──────┬──────┘
       │ Conexão criptografada
       ↓
┌─────────────┐
│ PostgreSQL  │ ← Dados criptografados
│   Database  │   em repouso (AES-256)
└─────────────┘
```

---

## 📈 Fluxo de Dados

### Upload e Conciliação
```
1. Usuário → Upload (Frontend)
           ↓
2. Frontend → POST /upload/csv (API)
           ↓
3. API → CSVProcessor.read_csv()
           ↓
4. API → Armazena em /tmp/
           ↓
5. Usuário → Mapeia colunas (Frontend)
           ↓
6. Frontend → POST /reconcile (API)
           ↓
7. API → ReconciliationProcessor.reconcile()
           ↓
8. API → Salva resultado (PostgreSQL)
           ↓
9. API → Retorna JSON (Frontend)
           ↓
10. Frontend → Exibe resultados
```

---

## 🚀 Decisões Arquiteturais

### Por que FastAPI?
- ✅ Performance (async/await nativo)
- ✅ Validação automática com Pydantic
- ✅ Documentação OpenAPI automática
- ✅ Tipagem forte com Python 3.10+

### Por que React?
- ✅ Componentização
- ✅ Ecossistema rico
- ✅ Performance com Virtual DOM
- ✅ Hooks para estado

### Por que PostgreSQL?
- ✅ ACID compliant
- ✅ Escalável
- ✅ Suporte a JSON (flexível)
- ✅ Open source e maduro

---

**[[⬅️ Voltar: Requisitos|Requisitos Funcionais]]** | **[[Próximo: API →|API Documentation]]**