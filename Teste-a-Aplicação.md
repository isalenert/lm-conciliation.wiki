## 🧪 Como Testar a Aplicação

Para validar o funcionamento do **LM Conciliation**, pode seguir o roteiro de testes abaixo.

### 📂 Arquivos de Exemplo (Dataset)
Para facilitar a simulação, disponibilizei um conjunto de dados de teste prontos para uso.

👉 **[Baixe os Arquivos de Teste Aqui (Google Drive)](https://drive.google.com/drive/folders/1iZAwI4nSANlqwqysZFKJnoen_J7EPdoL?usp=sharing)** 

> **Nota:** A pasta contém:
> * `extrato_banco_exemplo.csv`: Extrato simulando o formato bancário.
> * `controle_interno.csv`: Planilha financeira interna para comparação.

---

### 🚀 Roteiro de Teste Funcional (Passo a Passo)

1.  **Login/Registo:**
    * Aceda à aplicação e crie uma nova conta (ou utilize as credenciais de teste se configuradas).
2.  **Upload:**
    * Navegue até à aba **Upload**.
    * Carregue o arquivo `extrato_banco_exemplo.pdf` na área de "Extrato Bancário".
    * Carregue o arquivo `controle_interno.csv` na área de "Controle Interno".
3.  **Mapeamento de Colunas:**
    * O sistema solicitará que identifique quais colunas correspondem a **Data**, **Descrição** e **Valor**. Utilize o pré-visualizador para selecionar as colunas corretas dos arquivos de teste.
4.  **Processamento:**
    * Clique em "Conciliar". O algoritmo *fuzzy* irá processar as transações.
5.  **Análise de Resultados:**
    * Verifique o **Dashboard** para ver os gráficos de correspondência.
    * Aceda à aba **Resultados** para ver os itens conciliados automaticamente.
    * Utilize a aba **Conciliação Manual** para resolver as pendências simuladas (diferenças de datas ou valores propositais nos arquivos de teste).

---
