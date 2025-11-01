# 📋 Requisitos de Software

Esta página documenta todos os requisitos funcionais e não-funcionais do sistema LM Conciliation.

---

## 🎯 Requisitos Funcionais (RF)

### RF01 – Upload de Arquivos
**Descrição:** O sistema deve permitir o upload de exatamente 2 arquivos por conciliação (extrato bancário + sistema interno).

**Formatos suportados:**
- CSV (delimitado por vírgula ou ponto-e-vírgula)
- PDF (apenas texto extraível)

**Critérios de aceitação:**
- ✅ Usuário pode fazer upload via drag-and-drop
- ✅ Sistema valida formato do arquivo
- ✅ Rejeita arquivos corrompidos ou inválidos

---

### RF02 – Mapeamento de Colunas
**Descrição:** O usuário deve poder selecionar manualmente quais colunas correspondem a:
- Data da transação
- Valor
- Descrição
- ID Único (opcional)

**Critérios de aceitação:**
- ✅ Interface visual com dropdowns
- ✅ Preview das primeiras 5 linhas
- ✅ Validação de colunas obrigatórias

---

### RF03 – Padronização de Dados
**Descrição:** Conversão automática de dados para formato padrão.

**Conversões:**
- Datas → `YYYY-MM-DD`
- Valores → numérico (ex: `R$ 1.000,50` → `1000.50`)
- Descrições → texto normalizado (maiúsculas, sem espaços extras)

---

### RF04 – Conciliação Automática
**Descrição:** Pareamento inteligente de transações.

**Algoritmo:**
1. **Prioridade 1**: Match por ID Único (se disponível)
2. **Prioridade 2**: Combinação de:
   - Data (±1 dia de tolerância)
   - Valor (±R$ 0,02 de tolerância)
   - Descrição (>70% de similaridade - fuzzy matching)

**Critérios de aceitação:**
- ✅ Taxa de match > 85% em casos reais
- ✅ Tempo de processamento < 30s para 10.000 transações

---

### RF05 – Tolerância a Variações
**Descrição:** Aceitar pequenas divergências configuráveis.

**Tolerâncias padrão:**
- Data: ±1 dia
- Valor: ±R$ 0,02
- Descrição: 70% de similaridade

**Critérios de aceitação:**
- ✅ Usuário pode ajustar tolerâncias
- ✅ Sistema aplica tolerâncias corretamente

---

### RF06 – Relatório de Conciliação
**Descrição:** Gerar relatório detalhado com:
- ✅ Transações conciliadas (matched)
- ✅ Pendentes apenas no banco (bank_only)
- ✅ Pendentes apenas no sistema (internal_only)
- ✅ Divergências (valores/descrições inconsistentes)

**Estatísticas incluídas:**
- Total de transações
- Taxa de match (%)
- Valor total conciliado
- Valor total pendente

---

### RF07 – Exportação de Resultados
**Descrição:** Permitir download do relatório em múltiplos formatos.

**Formatos:**
- CSV
- PDF
- JSON (para integração com outros sistemas)

---

### RF08 – Sugestões de Ajuste
**Descrição:** Identificar transações faltantes e sugerir lançamentos.

**Exemplos:**
- Tarifa bancária não registrada no sistema
- Depósito não compensado
- Cheque pendente

---

### RF09 – Validação de Estrutura
**Descrição:** Rejeitar arquivos que:
- Não contenham colunas obrigatórias (Data e Valor)
- Estejam corrompidos
- Tenham extensão inválida

---

### RF10 – Pré-visualização de Dados
**Descrição:** Exibir as primeiras 5 linhas do arquivo após upload para confirmação do usuário.

---

### RF11 – Suporte a Codificação
**Descrição:** Aceitar arquivos CSV em múltiplas codificações:
- UTF-8
- ISO-8859-1 (Latin-1)
- Detecção automática de encoding

---

## ⚙️ Requisitos Não-Funcionais (RNF)

### RNF01 – Performance
- Processar até 10.000 transações em < 30 segundos
- Tempo de resposta da API < 200ms (endpoints simples)

### RNF02 – Segurança
- Criptografia HTTPS para dados em trânsito
- Criptografia AES-256 para dados em repouso
- Sanitização de inputs para prevenir injeção

### RNF03 – Usabilidade
- Interface intuitiva com upload drag-and-drop
- Mensagens claras de erro/sucesso
- Design responsivo (mobile-friendly)

### RNF04 – Compatibilidade
- Funcionar em Chrome, Firefox, Edge (versões recentes)
- API REST compatível com qualquer cliente HTTP

### RNF05 – Escalabilidade
- Arquitetura modular para futura integração com APIs bancárias
- Suporte a processamento assíncrono para grandes volumes

### RNF06 – Tratamento de PDF
- Usar bibliotecas robustas (PyPDF2)
- Alertas claros para PDFs com falha de extração
- Suporte a múltiplos layouts de extrato

### RNF07 – Limite de Tamanho
- Rejeitar arquivos maiores que 5MB
- Mensagem clara ao usuário

### RNF08 – Logs de Processamento
- Registrar tentativas de upload
- Registrar erros para auditoria
- Logs estruturados em JSON

---

## 📊 Diagrama de Casos de Uso
```
┌─────────────────────────────────────┐
│   Sistema LM Conciliation           │
│                                     │
│   ┌─────────────────────┐          │
│   │ Upload de Arquivos  │          │
│   └─────────────────────┘          │
│            ↓                        │
│   ┌─────────────────────┐          │
│   │ Mapeamento Colunas  │  ←─── Usuário
│   └─────────────────────┘          │   (Analista
│            ↓                        │    Financeiro)
│   ┌─────────────────────┐          │
│   │ Conciliação Auto    │          │
│   └─────────────────────┘          │
│            ↓                        │
│   ┌─────────────────────┐          │
│   │ Visualizar Relatório│          │
│   └─────────────────────┘          │
│            ↓                        │
│   ┌─────────────────────┐          │
│   │ Exportar Resultados │          │
│   └─────────────────────┘          │
└─────────────────────────────────────┘
```

---

## 🎯 Priorização (MoSCoW)

### Must Have (Obrigatório)
- ✅ RF01, RF02, RF03, RF04, RF06
- ✅ RNF01, RNF02

### Should Have (Importante)
- ✅ RF05, RF07, RF09, RF10
- ✅ RNF03, RNF04

### Could Have (Desejável)
- RF08, RF11
- RNF05, RNF06, RNF07, RNF08

### Won't Have (Não terá nesta versão)
- Integração direta com APIs bancárias
- Conciliação de cartões de crédito
- Múltiplas contas simultâneas

---

**[[⬅️ Voltar para Home|Home]]** | **[[Próximo: Arquitetura →|Arquitetura C4]]**