# 📋 Requisitos Funcionais

## RF01 - Autenticação de Usuários
- Registro de novos usuários com email único
- Login com email/senha gerando token JWT (24h)
- Logout com invalidação de sessão
- Recuperação de senha por email
- Proteção de rotas autenticadas

## RF02 - Upload de Arquivos
- Aceitar 2 arquivos por conciliação
- Formatos: CSV e PDF
- Limite: 10MB por arquivo
- Interface drag-and-drop
- Feedback visual de progresso

## RF03 - Preview e Mapeamento
- Exibir primeiras 10 linhas
- Colunas obrigatórias: Data, Valor, Descrição
- Detecção automática de encoding

## RF04 - Padronização de Dados
- Datas → ISO 8601 (YYYY-MM-DD)
- Valores → Remover R$, converter separadores
- Descrições → Limpar espaços e caracteres especiais

## RF05 - Conciliação Automática
**Critérios de Matching:**
- Data: Tolerância ±1 dia (configurável 0-5)
- Valor: Tolerância ±2% (configurável 0-5%)
- Descrição: Similaridade 80% (Fuzzywuzzy)

**Lógica:** Match = Data OK AND Valor OK AND Descrição OK

## RF06 - Configurações de Tolerância
| Configuração | Padrão | Range |
|--------------|--------|-------|
| Data | 1 dia | 0-5 dias |
| Valor | 2% | 0-5% |
| Similaridade | 80% | 70-95% |

## RF07 - Dashboard de Resultados
**Categorias:**
- 🟢 Conciliadas (match encontrado)
- 🟡 Pendentes Banco (só no extrato)
- 🔴 Pendentes Sistema (só no interno)

**Componentes:**
- Gráficos (pizza e barras)
- Cards de estatísticas
- Tabela com filtros, ordenação e busca

## RF08 - Conciliação Manual
- Interface lado a lado
- Comparação de diferenças
- Justificativa obrigatória
- Atualização em tempo real

## RF09 - Histórico
- Lista cronológica de conciliações
- Filtros por data e nome de arquivo
- Acesso a resultados anteriores

## RF10 - Configurações de Usuário
- Edição de perfil
- Persistência de preferências

## RF11 - Validações
- Rejeitar arquivos inválidos
- Mensagens de erro claras
- Sugestões de correção

# 📋 Requisitos Não-Funcionais

## RNF01 - Performance
| Métrica | Meta |
|---------|------|
| 10.000 transações | < 30 segundos |
| First Contentful Paint | < 3 segundos |
| Time to Interactive | < 5 segundos |
| Resposta API | < 200ms |

## RNF02 - Segurança
- Senhas: Bcrypt com salt
- Tokens: JWT 24h, HMAC-SHA256
- Comunicação: HTTPS obrigatório
- Validação: Pydantic em todas rotas
- SQL Injection: Proteção via SQLAlchemy
- CORS: Domínios específicos

## RNF03 - Usabilidade
- Responsivo (desktop, tablet, mobile)
- Feedback visual (loading, sucesso, erro)
- TailwindCSS para estilização
- Contraste mínimo 4.5:1 (WCAG AA)
- Navegação por teclado
- Idioma: Português brasileiro

## RNF04 - Compatibilidade
| Componente | Versão |
|------------|--------|
| Chrome/Firefox/Edge | 100+ |
| Safari | 15+ |
| Python | 3.10+ |
| Node.js | 18+ |
| PostgreSQL | 12+ |

## RNF05 - Escalabilidade
- Arquitetura modular (frontend/backend separados)
- Deploy independente
- Paginação em listagens

## RNF06 - Manutenibilidade
- Python: PEP 8
- React: Componentes reutilizáveis
- Documentação: Docstrings, JSDoc
- Cobertura de testes: > 50%

## RNF07 - Disponibilidade
- Uptime: 99%
- Backup: Diário (7 dias)
- Logs: 30 dias
- Health Check: /api/health

## RNF08 - Portabilidade
- Docker containerização
- Variáveis de ambiente
- Deploy: AWS, GCP, Azure, Heroku

## RNF09 - Testabilidade
- Testes unitários isolados
- Fixtures para dados de teste
- Coverage report automático

## RNF10 - Observabilidade
- Logs JSON estruturado
- Níveis: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Contexto: timestamp, user_id, request_id