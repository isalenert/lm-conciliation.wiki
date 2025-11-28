# 🎭 Casos de Uso

Esta página documenta os casos de uso do sistema LM Conciliation.

---

## Resumo dos Casos de Uso

| ID | Nome | Descrição |
|----|------|-----------|
| UC01 | Registrar-se | Criar conta no sistema |
| UC02 | Login | Autenticar no sistema |
| UC03 | Upload Arquivos | Enviar extrato e arquivo interno |
| UC04 | Mapear Colunas | Selecionar colunas de Data, Valor, Descrição |
| UC05 | Executar Conciliação | Processar matching automático |
| UC06 | Visualizar Dashboard | Ver resultados e gráficos |
| UC07 | Conciliação Manual | Resolver pendências manualmente |
| UC08 | Consultar Histórico | Ver conciliações anteriores |
| UC09 | Exportar Resultados | Baixar CSV com resultados |
| UC10 | Configurar Sistema | Ajustar tolerâncias |

---

## UC01 - Registrar-se

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário (Analista Financeiro) |
| **Pré-condição** | Usuário não possui conta no sistema |
| **Pós-condição** | Conta criada e usuário pode fazer login |

**Fluxo Principal:**
1. Usuário acessa a tela de registro
2. Usuário preenche nome, email e senha
3. Sistema valida dados (email único, senha forte)
4. Sistema cria conta e hash da senha
5. Sistema redireciona para login

**Fluxo Alternativo - Email já existe:**
- Sistema exibe mensagem de erro
- Usuário corrige email

---

## UC02 - Login

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário |
| **Pré-condição** | Usuário possui conta ativa |
| **Pós-condição** | Usuário autenticado com token JWT |

**Fluxo Principal:**
1. Usuário acessa tela de login
2. Usuário informa email e senha
3. Sistema valida credenciais
4. Sistema gera token JWT (24h)
5. Sistema redireciona para dashboard

**Fluxo Alternativo - Credenciais inválidas:**
- Sistema exibe "Email ou senha inválidos"
- Usuário pode tentar novamente

---

## UC03 - Upload de Arquivos

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário autenticado |
| **Pré-condição** | Usuário logado no sistema |
| **Pós-condição** | 2 arquivos carregados |

**Fluxo Principal:**
1. Usuário acessa tela de upload
2. Usuário arrasta/seleciona arquivo do extrato bancário
3. Sistema valida formato (CSV/PDF) e tamanho (<10MB)
4. Sistema processa e exibe preview
5. Usuário arrasta/seleciona arquivo interno
6. Sistema valida e exibe preview
7. Sistema habilita botão "Continuar"

**Fluxo Alternativo - Arquivo inválido:**
- Sistema exibe "Formato não suportado"
- Usuário seleciona outro arquivo

---

## UC04 - Mapear Colunas

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário autenticado |
| **Pré-condição** | 2 arquivos carregados com sucesso |
| **Pós-condição** | Colunas mapeadas |

**Fluxo Principal:**
1. Sistema exibe preview das 10 primeiras linhas
2. Usuário seleciona coluna de Data
3. Usuário seleciona coluna de Valor
4. Usuário seleciona coluna de Descrição (opcional)
5. Usuário repete para arquivo 2
6. Sistema valida mapeamento
7. Usuário clica em "Executar Conciliação"

---

## UC05 - Executar Conciliação

| Campo | Descrição |
|-------|-----------|
| **Ator** | Sistema (automatizado) |
| **Pré-condição** | Arquivos carregados e colunas mapeadas |
| **Pós-condição** | Transações categorizadas |

**Fluxo Principal:**
1. Sistema padroniza datas para ISO 8601
2. Sistema normaliza valores monetários
3. Sistema limpa descrições
4. Sistema aplica algoritmo de matching
5. Sistema calcula score de confiança
6. Sistema categoriza transações
7. Sistema salva resultados no banco
8. Sistema redireciona para dashboard

---

## UC06 - Visualizar Dashboard

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário autenticado |
| **Pré-condição** | Conciliação executada |
| **Pós-condição** | Usuário visualiza resultados |

**Fluxo Principal:**
1. Sistema exibe cards de estatísticas
2. Sistema exibe gráfico de pizza
3. Sistema exibe gráfico de barras
4. Sistema exibe tabela com transações
5. Usuário pode filtrar por categoria
6. Usuário pode ordenar por qualquer coluna
7. Usuário pode buscar na descrição

---

## UC07 - Conciliação Manual

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário autenticado |
| **Pré-condição** | Existem transações pendentes |
| **Pós-condição** | Match manual criado |

**Fluxo Principal:**
1. Usuário acessa aba de pendentes
2. Sistema exibe transações lado a lado
3. Usuário seleciona transação do banco
4. Usuário seleciona transação do sistema
5. Sistema exibe comparação detalhada
6. Usuário preenche justificativa obrigatória
7. Usuário confirma match manual
8. Sistema atualiza resultados

---

## UC08 - Consultar Histórico

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário autenticado |
| **Pré-condição** | Usuário possui conciliações anteriores |
| **Pós-condição** | Usuário visualiza histórico |

**Fluxo Principal:**
1. Usuário acessa tela de histórico
2. Sistema lista conciliações (mais recentes primeiro)
3. Usuário pode filtrar por data
4. Usuário pode buscar por nome de arquivo
5. Usuário clica em uma conciliação
6. Sistema exibe resultados completos

---

## UC09 - Exportar Resultados

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário autenticado |
| **Pré-condição** | Conciliação com resultados |
| **Pós-condição** | Arquivo CSV baixado |

**Fluxo Principal:**
1. Usuário visualiza resultados no dashboard
2. Usuário clica em "Exportar CSV"
3. Sistema gera arquivo CSV
4. Sistema inicia download

---

## UC10 - Configurar Sistema

| Campo | Descrição |
|-------|-----------|
| **Ator** | Usuário autenticado |
| **Pré-condição** | Usuário logado |
| **Pós-condição** | Preferências salvas |

**Fluxo Principal:**
1. Usuário acessa tela de configurações
2. Usuário ajusta tolerância de data (0-5 dias)
3. Usuário ajusta tolerância de valor (0-5%)
4. Usuário ajusta threshold de similaridade (70-95%)
5. Usuário clica em "Salvar"
6. Sistema persiste configurações
7. Sistema exibe confirmação

---

## User Stories

| ID | Como... | Quero... | Para... |
|----|---------|----------|---------|
| US01 | Analista | Fazer upload de extratos | Iniciar conciliação |
| US02 | Analista | Mapear colunas visualmente | Indicar dados corretos |
| US03 | Analista | Ver resultados categorizados | Identificar pendências |
| US04 | Analista | Fazer match manual | Resolver casos complexos |
| US05 | Analista | Exportar CSV | Compartilhar com equipe |
| US06 | Analista | Consultar histórico | Auditar conciliações |
| US07 | Analista | Configurar tolerâncias | Adaptar às regras |
| US08 | Usuário | Recuperar senha | Acessar conta |
| US09 | Analista | Ver gráficos | Visão geral rápida |
| US10 | Analista | Filtrar tabela | Encontrar transações |