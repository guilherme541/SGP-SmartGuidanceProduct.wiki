# Análise de Pontos por Caso de Uso - Projeto SGP

## Análise de PNA - Detalhamento Qualitativo

**UC-01: Cadastrar Empresa**
* **Tipo de Interação:** Usuário interagindo através de interface gráfica com formulário complexo.
* **Regras de Negócio:** Três regras (cadastro único por CNPJ, validação de dados empresariais, conformidade com LGPD).
* **Entidades:** Empresa, Usuário, Setor.
* **Tipo de Manipulação:** Criar, Validar.

**UC-02: Realizar Login**
* **Tipo de Interação:** Usuário interagindo através de interface gráfica.
* **Regras de Negócio:** Uma regra (acesso restrito às funcionalidades).
* **Entidades:** Usuário.
* **Tipo de Manipulação:** Ler, Validar.

**UC-03: Analisar dados financeiros**
* **Tipo de Interação:** Usuário interagindo através de dashboard interativo com múltiplos gráficos.
* **Regras de Negócio:** Duas regras (dados mínimos para análise, comparação com benchmarks).
* **Entidades:** Transações, Contas, Categorias, Métricas.
* **Tipo de Manipulação:** Ler, Processar, Visualizar.

**UC-04: Tirar dúvidas via chatbot**
* **Tipo de Interação:** Usuário interagindo através de interface conversacional.
* **Regras de Negócio:** Duas regras (conformidade LGPD para conversas, encaminhamento de questões complexas).
* **Entidades:** Usuário, Perguntas, Respostas.
* **Tipo de Manipulação:** Ler, Criar, Processar.

**UC-05: Receber alertas financeiros**
* **Tipo de Interação:** Sistema enviando notificações ao usuário via múltiplos canais.
* **Regras de Negócio:** Três regras (priorização de alertas em três níveis, limites personalizáveis, frequência de notificações).
* **Entidades:** Alertas, Métricas, Limites.
* **Tipo de Manipulação:** Ler, Criar, Notificar.

**UC-06: Receber sugestões financeiras**
* **Tipo de Interação:** Usuário interagindo através de dashboard com recomendações interativas.
* **Regras de Negócio:** Três regras (dados mínimos para análise, personalização baseada em perfil, priorização de sugestões).
* **Entidades:** Transações, Categorias, Recomendações, Métricas.
* **Tipo de Manipulação:** Ler, Processar, Criar.

**UC-07: Realizar planejamento estratégico**
* **Tipo de Interação:** Usuário interagindo através de interface interativa de planejamento.
* **Regras de Negócio:** Três regras (planejamento vinculado a metas, horizontes temporais definidos, recursos disponíveis).
* **Entidades:** Metas, Prazos, Indicadores.
* **Tipo de Manipulação:** Criar, Atualizar, Monitorar.

**UC-08: Gerenciar controle de gastos**
* **Tipo de Interação:** Usuário interagindo através de dashboard categorizador de despesas.
* **Regras de Negócio:** Duas regras (categorização automática, limites de gastos).
* **Entidades:** Gastos, Categorias, Limites.
* **Tipo de Manipulação:** Ler, Categorizar, Atualizar.

**UC-09: Gerar relatórios personalizados**
* **Tipo de Interação:** Usuário interagindo através de interface de configuração de relatórios.
* **Regras de Negócio:** Duas regras (dados mínimos para análise, formatos de exportação).
* **Entidades:** Dados financeiros, Métricas, Formatos, Templates.
* **Tipo de Manipulação:** Ler, Configurar, Gerar.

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
- **Buffer para riscos: 45 dias × 0,20 = 9 dias
- **Prazo total com riscos: 45 + 9 = 54 dias

