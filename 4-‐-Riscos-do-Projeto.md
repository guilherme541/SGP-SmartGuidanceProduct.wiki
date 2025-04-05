# Mapeamento de Riscos do Projeto SGP

---

## RISK01 - Problemas no processamento de grandes volumes de dados  
**Fonte:** Tecnologia - Desenvolvimento  
**Probabilidade:** Alto  
**Impacto:** Alto  
**Importância:** Alta

- **Mitigação (Alta):** Utilizar arquitetura escalável com balanceamento de carga e banco de dados distribuído.
- **Mitigação (Média):** Identificar gargalos com monitoramento e otimizar consultas e armazenamento.
- **Mitigação (Baixa):** Executar processamento agendado fora do horário de pico e limitar carga por usuário.
- **Contingência (Alta):** Migrar para infraestrutura em nuvem escalável automaticamente com CDN e filas distribuídas.
- **Contingência (Média):** Escalonar chamadas e notificações para reduzir simultaneidade de uso.
- **Contingência (Baixa):** Avisar usuários sobre lentidão temporária e realizar melhorias progressivas.

---

## RISK02 - Falha na integração com APIs bancárias
**Fonte:** Tecnologia - Desenvolvimento  
**Probabilidade:** Médio  
**Impacto:** Médio  
**Importância:** Alta

- **Mitigação (Alta):** Firmar acordos formais com bancos parceiros, garantir acesso a ambientes de homologação e definir SLAs.
- **Mitigação (Média):** Prototipar integrações com APIs mais relevantes e realizar testes automatizados frequentes.
- **Mitigação (Baixa):** Monitoramento básico e revisão quinzenal das bibliotecas usadas para conexão.
- **Contingência (Alta):** Adotar processamento de fallback e duplicar canais de integração com diferentes bancos.
- **Contingência (Média):** Implementar fallback por importação manual temporária e alertas para usuários afetados.
- **Contingência (Baixa):** Informar usuário da falha e solicitar envio de extrato por e-mail ou atendimento humano.

---

## RISK03 - Dificuldade em desenvolver algoritmos preditivos precisos  
**Fonte:** Tecnologia - Desenvolvimento  
**Probabilidade:** Médio  
**Impacto:** Alto  
**Importância:** Alta

- **Mitigação (Alta):** Recrutar cientistas de dados experientes e realizar validação cruzada com bases de dados amplas.
- **Mitigação (Média):** Realizar testes A/B com diferentes algoritmos e ajustar com base nos resultados.
- **Mitigação (Baixa):** Usar algoritmos simples inicialmente com validações manuais.
- **Contingência (Alta):** Substituir algoritmos por regras de negócio parametrizadas.
- **Contingência (Média):** Coletar feedbacks contínuos e ajustar gradualmente os modelos.
- **Contingência (Baixa):** Permitir que o usuário personalize previsões manualmente.

---

## RISK04 - Custo de desenvolvimento acima do esperado  
**Fonte:** Projeto - Orçamento  
**Probabilidade:** Alto  
**Impacto:** Alto  
**Importância:** Média

- **Mitigação (Alta):** Incluir margem de segurança no orçamento e realizar controle contínuo de gastos.
- **Mitigação (Média):** Priorizar funcionalidades por valor de entrega e custo de implementação.
- **Mitigação (Baixa):** Controlar horas da equipe e limitar escopo.
- **Contingência (Alta):** Buscar fontes adicionais de financiamento e revisar fornecedores.
- **Contingência (Média):** Remanejar recursos e ajustar cronograma para diluir custos.
- **Contingência (Baixa):** Postergar entregas menos críticas para fases futuras.

---

## RISK05 - Mudanças regulatórias em LGPD  
**Fonte:** Projeto - Legislação  
**Probabilidade:** Baixo  
**Impacto:** Médio  
**Importância:** Alta

- **Mitigação (Alta):** Criar núcleo jurídico dentro do projeto para atualização contínua da legislação.
- **Mitigação (Média):** Acompanhar atualizações da ANPD e revisar políticas de privacidade trimestralmente.
- **Mitigação (Baixa):** Manter checklist de conformidade básico com revisão semestral.
- **Contingência (Alta):** Refatorar componentes impactados isoladamente com auditoria jurídica.
- **Contingência (Média):** Realizar treinamentos emergenciais e atualizações rápidas no sistema.
- **Contingência (Baixa):** Criar avisos legais para usuário e aplicar correções em versões posteriores.

---

## RISK06 - Adição de funcionalidades após início do desenvolvimento  
**Fonte:** Pessoas - Cliente  
**Probabilidade:** Baixo  
**Impacto:** Médio  
**Importância:** Alta

- **Mitigação (Alta):** Formalizar escopo com contratos e cláusulas de alteração.
- **Mitigação (Média):** Reavaliar novas demandas em comitês de mudança quinzenais.
- **Mitigação (Baixa):** Validar alterações em reuniões semanais com clientes.
- **Contingência (Alta):** Propor extensões contratuais e redirecionar funcionalidades para entregas futuras.
- **Contingência (Média):** Avaliar replanejamento parcial do cronograma.
- **Contingência (Baixa):** Documentar sugestão do cliente para futuras versões sem impacto imediato.

---

## RISK07 - Aversão a soluções tecnológicas avançadas  
**Fonte:** Pessoas - Mercado  
**Probabilidade:** Médio  
**Impacto:** Alto  
**Importância:** Alta

- **Mitigação (Alta):** Realizar campanhas educativas com vídeos e suporte ativo ao cliente.
- **Mitigação (Média):** Criar tutoriais interativos e canais de suporte em tempo real.
- **Mitigação (Baixa):** Inserir explicações passo a passo dentro da própria interface.
- **Contingência (Alta):** Substituir soluções automatizadas por atendimento humano temporário.
- **Contingência (Média):** Ativar assistente de IA com linguagem simplificada e consultor de backup.
- **Contingência (Baixa):** Encaminhar clientes relutantes para atendimento tradicional por tempo limitado.

---

## RISK08 - Mudanças de escopo sem comunicação efetiva  
**Fonte:** Projeto - Planejamento  
**Probabilidade:** Médio  
**Impacto:** Médio  
**Importância:** Alta

- **Mitigação (Alta):** Estabelecer ferramentas de comunicação padronizadas e workflow de mudança.
- **Mitigação (Média):** Alinhar expectativas e registrar decisões em atas de reunião.
- **Mitigação (Baixa):** Criar canal dedicado para mudanças e esclarecer impacto de cada solicitação.
- **Contingência (Alta):** Reverter alterações com base na última versão estável dos requisitos.
- **Contingência (Média):** Atualizar escopo com stakeholders e renegociar entregas.
- **Contingência (Baixa):** Registrar as mudanças como lições aprendidas para novos ciclos.

---

## RISK09 - Falta de tempo para testes adequados antes do lançamento  
**Fonte:** Projeto - Cronograma  
**Probabilidade:** Médio  
**Impacto:** Alto  
**Importância:** Alta

- **Mitigação (Alta):** Alocar equipe de QA dedicada e definir critérios de aceite rigorosos.
- **Mitigação (Média):** Planejar entregas parciais com ciclos curtos de testes.
- **Mitigação (Baixa):** Garantir pelo menos um ciclo de testes funcionais antes do go-live.
- **Contingência (Alta):** Postergar lançamento e emitir comunicado oficial justificando.
- **Contingência (Média):** Corrigir bugs críticos em atualizações rápidas pós-lançamento.
- **Contingência (Baixa):** Criar canal de suporte para receber e priorizar falhas pós-implantação.

---

## RISK10 - Turnover de membros-chave da equipe  
**Fonte:** Pessoas - Equipe  
**Probabilidade:** Alto  
**Impacto:** Alto  
**Importância:** Alta

- **Mitigação (Alta):** Garantir clima organizacional positivo, plano de carreira e benefícios competitivos.
- **Mitigação (Média):** Registrar procedimentos críticos em documentação clara e acessível.
- **Mitigação (Baixa):** Realizar reuniões de alinhamento frequente e acompanhamento individual.
- **Contingência (Alta):** Reorganizar tarefas de curto prazo e recontratar urgentemente com apoio de RH.
- **Contingência (Média):** Redistribuir funções temporariamente e ajustar prioridades do projeto.
- **Contingência (Baixa):** Utilizar equipe de apoio temporária ou parceiros externos.
