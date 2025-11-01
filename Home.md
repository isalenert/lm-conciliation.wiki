# 🏦 LM Conciliation - Sistema de Conciliação Bancária

Bem-vindo à documentação oficial do projeto **LM Conciliation**, um sistema automatizado de conciliação bancária desenvolvido como Trabalho de Conclusão de Curso (TCC) do curso de Engenharia de Software.

## 📋 Visão Geral

O LM Conciliation é uma solução que automatiza o processo de conciliação entre extratos bancários e registros de sistemas internos, identificando transações correspondentes, divergências e pendências de forma inteligente.

## 🎯 Objetivo

Eliminar a conciliação manual de extratos bancários, que consome horas de trabalho e é suscetível a erros humanos, através de um sistema que:
- Processa arquivos em múltiplos formatos (CSV e PDF)
- Identifica automaticamente correspondências usando fuzzy matching
- Gera relatórios detalhados de conciliação
- Mantém histórico completo das operações

## 📊 Problema Resolvido

### Desafios Atuais
- ⏱️ **Tempo excessivo**: Horas de trabalho manual para cruzar transações
- ❌ **Erros humanos**: Digitação incorreta, esquecimento de lançamentos
- 📝 **Falta de padronização**: Diferentes formatos entre bancos
- 🔍 **Dificuldade em identificar pendências**: Transações não compensadas
- 📈 **Auditoria ineficiente**: Falta de histórico estruturado

### Solução Proposta
✅ Automação completa do processo de conciliação  
✅ Tolerâncias configuráveis (data, valor, descrição)  
✅ Algoritmo inteligente de matching fuzzy  
✅ Interface web intuitiva  
✅ Relatórios detalhados e exportáveis  

## 🗂️ Estrutura da Documentação

Esta Wiki está organizada nas seguintes seções:

1. **[[Requisitos Funcionais]]** - Lista completa de requisitos (RF e RNF)
2. **[[Arquitetura C4]]** - Diagramas de contexto e contêineres
3. **[[API Documentation]]** - Documentação completa dos endpoints
4. **[[Guia de Instalação]]** - Como rodar o projeto localmente
5. **[[Guia de Deploy]]** - Como fazer deploy em produção

## 🚀 Quick Start
```bash
# Clonar repositório
git clone https://github.com/seu-usuario/lm-conciliation.git

# Subir containers
docker-compose up --build

# Acessar
# Frontend: http://localhost:80
# API: http://localhost:8000/docs
```

## 👩‍💻 Autora

**Isabela Lenert**  
Engenharia de Software 

## 📞 Contato

Para dúvidas ou sugestões:
- 📧 Email: isalenert@icloud.com
- 🐙 GitHub: [@isalenert](https://github.com/isalenert)

---

⭐ **Desenvolvido com TDD, CI/CD e seguindo as melhores práticas de Engenharia de Software**