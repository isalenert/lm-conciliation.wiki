<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏠 LM Conciliation - Wiki</h1>
<p>Bem-vindo à documentação oficial do <strong>LM Conciliation</strong>, um sistema de conciliação bancária automatizada.</p>
<hr>
<h2>📚 Índice da Documentação</h2>
<h3>Visão Geral</h3>
<ul>
<li><a href="https://claude.ai/chat/f5724f6a-4204-4f21-8270-ca9a7ac1768e#sobre-o-projeto">Sobre o Projeto</a></li>
<li><a href="https://claude.ai/chat/f5724f6a-4204-4f21-8270-ca9a7ac1768e#links-importantes">Links Importantes</a></li>
</ul>
<h3>Especificação</h3>
<ul>
<li>[[Requisitos Funcionais]]</li>
<li>[[Requisitos Não-Funcionais]]</li>
<li>[[Casos de Uso]]</li>
</ul>
<h3>Arquitetura</h3>
<ul>
<li>[[Arquitetura]] (Diagramas C4)</li>
<li>[[Stack Tecnológica]]</li>
</ul>
<h3>Guias</h3>
<ul>
<li>[[Instalação Local]]</li>
<li>[[Deploy]]</li>
<li>[[Guia do Usuário]]</li>
</ul>
<h3>Desenvolvimento</h3>
<ul>
<li>[[Contribuindo]]</li>
<li>[[Padrões de Código]]</li>
</ul>
<hr>
<h2>📖 Sobre o Projeto</h2>
<p>O <strong>LM Conciliation</strong> é uma plataforma web que automatiza o processo de conciliação bancária, permitindo que analistas financeiros comparem extratos bancários com relatórios internos de forma inteligente e eficiente.</p>
<h3>Problema Resolvido</h3>
<p>A conciliação bancária manual é um processo:</p>
<ul>
<li>⏰ <strong>Demorado</strong> - Horas de trabalho repetitivo</li>
<li>❌ <strong>Propenso a erros</strong> - Comparação linha a linha</li>
<li>😓 <strong>Tedioso</strong> - Trabalho monótono para analistas</li>
</ul>
<h3>Solução</h3>
<p>O LM Conciliation oferece:</p>
<ul>
<li>📤 <strong>Upload simples</strong> de arquivos CSV e PDF</li>
<li>🗂️ <strong>Mapeamento visual</strong> de colunas</li>
<li>⚡ <strong>Algoritmo inteligente</strong> com fuzzy matching</li>
<li>📊 <strong>Dashboard interativo</strong> com resultados categorizados</li>
<li>✋ <strong>Conciliação manual</strong> para casos especiais</li>
</ul>
<hr>
<h2>🔗 Links Importantes</h2>

Recurso | URL
-- | --
🌐 Aplicação (Frontend) | https://d1tbkb02om326z.cloudfront.net
📡 API (Backend) | https://lm-conciliation.duckdns.org
📚 Swagger Docs | https://lm-conciliation.duckdns.org/docs
💻 Repositório GitHub | https://github.com/seu-usuario/lm-conciliation
📋 Kanban (GitHub Projects) | https://github.com/seu-usuario/lm-conciliation/projects


<hr>
<h2>🎯 Casos de Uso</h2>
<pre><code class="language-mermaid">flowchart LR
    subgraph Sistema["🏦 LM Conciliation"]
        UC01["📝 Registrar-se"]
        UC02["🔐 Login"]
        UC03["📤 Upload"]
        UC04["🗂️ Mapear"]
        UC05["⚡ Conciliar"]
        UC06["📊 Dashboard"]
        UC07["✋ Manual"]
        UC08["📜 Histórico"]
    end

    Usuario["👤 Analista"]

    Usuario --&gt; UC01
    Usuario --&gt; UC02
    Usuario --&gt; UC03
    Usuario --&gt; UC04
    Usuario --&gt; UC05
    Usuario --&gt; UC06
    Usuario --&gt; UC07
    Usuario --&gt; UC08
</code></pre>
<hr>
<h2>📈 Fluxo de Dados</h2>
<pre><code class="language-mermaid">flowchart LR
    A["📤 Upload"] --&gt; B["👁️ Preview"]
    B --&gt; C["🗂️ Mapear"]
    C --&gt; D["⚡ Processar"]
    D --&gt; E["📊 Resultado"]

    style A fill:#e1f5fe,stroke:#01579b
    style B fill:#e8f5e9,stroke:#1b5e20
    style C fill:#fff3e0,stroke:#e65100
    style D fill:#fce4ec,stroke:#880e4f
    style E fill:#f3e5f5,stroke:#4a148c
</code></pre>
<hr>
<h2>👩‍💻 Autora</h2>
<p><strong>Isabela Lenert</strong></p>
<ul>
<li>Email: isalenert@icloud.com</li>
<li>GitHub: <a href="https://github.com/isalenert">@isalenert</a></li>
</ul>
<hr>
<blockquote>
<p>📅 Última atualização: Novembro 2025</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 🏠 LM Conciliation - Wiki

Bem-vindo à documentação oficial do **LM Conciliation**, um sistema de conciliação bancária automatizada.

---

## 📚 Índice da Documentação

### Visão Geral
- [[Sobre o Projeto](https://claude.ai/chat/f5724f6a-4204-4f21-8270-ca9a7ac1768e#sobre-o-projeto)](#sobre-o-projeto)
- [[Links Importantes](https://claude.ai/chat/f5724f6a-4204-4f21-8270-ca9a7ac1768e#links-importantes)](#links-importantes)

### Especificação
- [[Requisitos Funcionais]]
- [[Requisitos Não-Funcionais]]
- [[Casos de Uso]]

### Arquitetura
- [[Arquitetura]] (Diagramas C4)
- [[Stack Tecnológica]]

### Guias
- [[Instalação Local]]
- [[Deploy]]
- [[Guia do Usuário]]

### Desenvolvimento
- [[Contribuindo]]
- [[Padrões de Código]]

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
| 📋 Kanban (GitHub Projects) | https://github.com/isalenert/lm-conciliation/projects |

---

## 🏗️ Arquitetura Resumida

```mermaid
flowchart LR
    Usuario["👤 Usuário"]
    
    subgraph Frontend["Frontend"]
        SPA["🖥️ React SPA<br/>CloudFront"]
    end
    
    subgraph Backend["Backend"]
        API["⚙️ FastAPI<br/>EC2"]
    end
    
    subgraph Database["Database"]
        DB[("🗄️ PostgreSQL")]
    end

    Usuario -->|HTTPS| SPA
    SPA -->|REST| API
    API -->|SQL| DB

    style SPA fill:#438dd5,stroke:#2e6295,color:#fff
    style API fill:#438dd5,stroke:#2e6295,color:#fff
    style DB fill:#438dd5,stroke:#2e6295,color:#fff
```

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

## 🎯 Casos de Uso

```mermaid
flowchart LR
    subgraph Sistema["🏦 LM Conciliation"]
        UC01["📝 Registrar-se"]
        UC02["🔐 Login"]
        UC03["📤 Upload"]
        UC04["🗂️ Mapear"]
        UC05["⚡ Conciliar"]
        UC06["📊 Dashboard"]
        UC07["✋ Manual"]
        UC08["📜 Histórico"]
    end

    Usuario["👤 Analista"]

    Usuario --> UC01
    Usuario --> UC02
    Usuario --> UC03
    Usuario --> UC04
    Usuario --> UC05
    Usuario --> UC06
    Usuario --> UC07
    Usuario --> UC08
```

---

## 📈 Fluxo de Dados

```mermaid
flowchart LR
    A["📤 Upload"] --> B["👁️ Preview"]
    B --> C["🗂️ Mapear"]
    C --> D["⚡ Processar"]
    D --> E["📊 Resultado"]

    style A fill:#e1f5fe,stroke:#01579b
    style B fill:#e8f5e9,stroke:#1b5e20
    style C fill:#fff3e0,stroke:#e65100
    style D fill:#fce4ec,stroke:#880e4f
    style E fill:#f3e5f5,stroke:#4a148c
```

---

## 👩‍💻 Autora

**Isabela Lenert**
- Email: isalenert@icloud.com
- GitHub: [[@isalenert](https://github.com/isalenert)](https://github.com/isalenert)

