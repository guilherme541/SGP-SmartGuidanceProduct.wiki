# Análise de Pontos por Caso de Uso - Projeto SGP

## Análise de PNAs - Projeto SGP (Smart Guidance Product)

### UC-01: Cadastrar Empresa
- **Tipo de Interação** → Média e Complexa → Interface de Usuário e API → 5
- **Complexidade RNs** → Complexa → Cadastro único por CNPJ, Conformidade com LGPD → 3
- **Número de Entidades** → Média → Empresa, Usuário, Setor → 2
- **Manipulação de Dados** → Média → Criação e validação de cadastro → 2
- **Total PNAs**: 5 + 3 + 2 + 2 = 12

### UC-02: Realizar Login
- **Tipo de Interação** → Média → Interface de Usuário e autenticação → 3
- **Complexidade RNs** → Simples → Acesso restrito às funcionalidades → 1
- **Número de Entidades** → Simples → Usuário → 1
- **Manipulação de Dados** → Simples → Verificação de credenciais → 1
- **Total PNAs**: 3 + 1 + 1 + 1 = 6

### UC-03: Analisar dados financeiros
- **Tipo de Interação** → Complexa → Dashboard interativo com múltiplos gráficos → 5
- **Complexidade RNs** → Média → Dados mínimos para análise → 2
- **Número de Entidades** → Complexa → Transações, Contas, Categorias, Métricas → 3
- **Manipulação de Dados** → Complexa → Processamento de dados financeiros → 3
- **Total PNAs**: 5 + 2 + 3 + 3 = 13

### UC-04: Tirar dúvidas via chatbot
- **Tipo de Interação** → Média e Complexa → Interface conversacional → 5
- **Complexidade RNs** → Média → Conformidade LGPD para conversas → 2
- **Número de Entidades** → Média → Usuário, Perguntas, Respostas → 2
- **Manipulação de Dados** → Média → Processamento de linguagem natural → 2
- **Total PNAs**: 5 + 2 + 2 + 2 = 11

### UC-05: Receber alertas financeiros
- **Tipo de Interação** → Média → Notificações e dashboard → 3
- **Complexidade RNs** → Complexa → Priorização de alertas em três níveis → 3
- **Número de Entidades** → Média → Alertas, Métricas, Limites → 2
- **Manipulação de Dados** → Média → Monitoramento e geração de alertas → 2
- **Total PNAs**: 3 + 3 + 2 + 2 = 10

### UC-06: Receber sugestões financeiras
- **Tipo de Interação** → Complexa → Dashboard interativo com recomendações → 5
- **Complexidade RNs** → Complexa → Dados mínimos para análise, priorização → 3
- **Número de Entidades** → Complexa → Transações, Categorias, Recomendações, Métricas → 3
- **Manipulação de Dados** → Complexa → Análise preditiva → 3
- **Total PNAs**: 5 + 3 + 3 + 3 = 14

### UC-07: Realizar planejamento estratégico
- **Tipo de Interação** → Complexa → Interface interativa de planejamento → 5
- **Complexidade RNs** → Complexa → Planejamento vinculado a metas → 3
- **Número de Entidades** → Média → Metas, Prazos, Indicadores → 2
- **Manipulação de Dados** → Complexa → Criação e monitoramento de planos → 3
- **Total PNAs**: 5 + 3 + 2 + 3 = 13

### UC-08: Gerenciar controle de gastos
- **Tipo de Interação** → Média e Complexa → Dashboard interativo com categorias → 5
- **Complexidade RNs** → Média → Categorização e limites → 2
- **Número de Entidades** → Média → Gastos, Categorias, Limites → 2
- **Manipulação de Dados** → Média → Categorização e alertas → 2
- **Total PNAs**: 5 + 2 + 2 + 2 = 11

### UC-09: Gerar relatórios personalizados
- **Tipo de Interação** → Complexa → Interface de configuração de relatórios → 5
- **Complexidade RNs** → Média → Dados mínimos para análise → 2
- **Número de Entidades** → Complexa → Dados financeiros, Métricas, Formatos, Templates → 3
- **Manipulação de Dados** → Complexa → Geração de relatórios complexos → 3
- **Total PNAs**: 5 + 2 + 3 + 3 = 13

## Tabela de PUCs

| UC | Tipo de interação | Regras de Negócio | Entidades | Tipos de Manipulação | Total PNAs | PA | DA | PUC |
|---|---|---|---|---|---|---|---|---|
| UC-01: Cadastrar Empresa | 5 | 3 | 2 | 2 | 12 | 12 | 18 | 6 |
| UC-02: Realizar Login | 3 | 1 | 1 | 1 | 6 | 6 | 18 | 3 |
| UC-03: Analisar dados financeiros | 5 | 2 | 3 | 3 | 13 | 13 | 18 | 7 |
| UC-04: Tirar dúvidas via chatbot | 5 | 2 | 2 | 2 | 11 | 11 | 18 | 6 |
| UC-05: Receber alertas financeiros | 3 | 3 | 2 | 2 | 10 | 10 | 18 | 5 |
| UC-06: Receber sugestões financeiras | 5 | 3 | 3 | 3 | 14 | 14 | 18 | 7 |
| UC-07: Realizar planejamento estratégico | 5 | 3 | 2 | 3 | 13 | 13 | 18 | 7 |
| UC-08: Gerenciar controle de gastos | 5 | 2 | 2 | 2 | 11 | 11 | 18 | 6 |
| UC-09: Gerar relatórios personalizados | 5 | 2 | 3 | 3 | 13 | 13 | 18 | 7 |
| **TOTAL PUCs** | | | | | | | | **54** |

## Estimativa de esforço, prazo e custo

### Parâmetros do projeto:
- **Produtividade**: 20h/PUC
- **Jornada de trabalho**: 8 horas/dia
- **Valor hora/homem**: R$ 70,00/h
- **Tamanho da equipe**: 3 pessoas (Guilherme Gomes, Pedro Algodoal, Samir Costa)

### Cálculos:
- **Pontos totais**: 54 PUCs
- **Horas totais**: 54 PUCs × 20h = 1.080h
- **Capacidade diária da equipe**: 3 pessoas × 8h = 24h/dia
- **Dias de trabalho necessários**: 1.080h ÷ 24h/dia = 45 dias
- **Custo total estimado**: 1.080h × R$ 70,00 = R$ 75.600,00