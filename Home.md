# 🏠 LM Conciliation - Wiki

Bem-vindo à documentação oficial do **LM Conciliation**, um sistema de conciliação bancária automatizada.

---

## 📚 Índice da Documentação

### Visão Geral
- [Sobre o Projeto](#sobre-o-projeto)
- [Links Importantes](#links-importantes)

### Especificação
- [Requisitos Funcionais](Requisitos-Funcionais)
- [Casos de Uso](Casos-de-Uso)

### Arquitetura
- [Arquitetura](Arquitetura) (Diagramas C4)

### Guias
- [Deploy](Deploy)

---

## 📖 Sobre o Projeto

O **LM Conciliation** é uma plataforma web que automatiza o processo de conciliação bancária, permitindo que analistas financeiros comparem extratos bancários com relatórios internos de forma inteligente e eficiente.

### Problema Resolvido

A conciliação bancária manual é um processo:
- ⏰ **Demorado** - Horas de trabalho repetitivo
- ❌ **Propenso a erros** - Comparação linha a linha
- 😓 **Tedioso** - Trabalho monótono para analistas

### Solução

O LM Conciliation oferece:
- 📤 **Upload simples** de arquivos CSV e PDF
- 🗂️ **Mapeamento visual** de colunas
- ⚡ **Algoritmo inteligente** com fuzzy matching
- 📊 **Dashboard interativo** com resultados categorizados
- ✋ **Conciliação manual** para casos especiais

---

## 🔗 Links Importantes

| Recurso | URL |
|---------|-----|
| 🌐 Aplicação (Frontend) | https://d1tbkb02om326z.cloudfront.net |
| 📡 API (Backend) | https://lm-conciliation.duckdns.org |
| 📚 Swagger Docs | https://lm-conciliation.duckdns.org/docs |
| 💻 Repositório GitHub | https://github.com/isalenert/lm-conciliation |

---

## 🛠️ Stack Tecnológica

### Backend
- Python 3.10+ / FastAPI
- PostgreSQL 15+
- SQLAlchemy / Alembic
- PyPDF2 / Pandas / Fuzzywuzzy

### Frontend
- React 18+ / Vite
- TailwindCSS
- React Router / Recharts

### DevOps
- Docker
- GitHub Actions (CI/CD)
- AWS (EC2, S3, CloudFront)
- Let's Encrypt (SSL)

---

## 📊 Métricas do Projeto

| Métrica | Valor |
|---------|-------|
| Cobertura de Testes (Backend) | >75% |
| Cobertura de Testes (Frontend) | >25% |
| SonarCloud Quality Gate | ✅ Pass |
| Uptime | 99% |

---

## 👩‍💻 Autora

**Isabela Lenert**
- Email: isalenert@icloud.com
- GitHub: [@isalenert](https://github.com/isalenert)

---

> 📅 Última atualização: Novembro 2025