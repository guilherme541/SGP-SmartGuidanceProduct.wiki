# Itens de Configuração

## IC01 - Bussiness Model Canvas

**Objetivo:**  
Apresentar uma visão abrangente do modelo de negócios do aplicativo, contemplando os principais elementos estratégicos, tais como proposta de valor, segmentos de clientes, premissas e riscos do projeto.

**Descrição:**  
Desenvolvimento e validação do Business Model Canvas em conjunto com os stakeholders, visando o alinhamento das expectativas e dos objetivos de negócio ao escopo do projeto.

---

## IC02 - Diagrama de Casos de Uso

**Objetivo:**  
Representar de forma clara e estruturada as interações entre os usuários do sistema e suas respectivas funcionalidades, com o intuito de facilitar o entendimento dos requisitos funcionais e apoiar o desenvolvimento, a validação e os testes do sistema.

**Descrição:**  
Elaboração do Diagrama de Casos de Uso conforme os requisitos definidos, destacando os principais atores do sistema e suas ações. O material foi validado pela equipe de desenvolvimento, garantindo aderência ao escopo funcional e consistência com os demais artefatos de análise.

---

## IC03 - Modelo To-Be

**Objetivo:**  
Representar o modelo de processos futuros (To-Be) do sistema SGP, descrevendo como as atividades e interações ocorrerão após a implementação do sistema, com foco na automação, eficiência e suporte à tomada de decisões financeiras em PMEs.

**Descrição:**  
Este caso de uso consiste na modelagem dos processos esperados após a implantação do SGP. Através da representação do fluxo otimizado, o Modelo To-Be evidenciará as melhorias em relação ao estado atual (As-Is), como a redução de tarefas manuais, integração entre módulos e geração automática de relatórios e recomendações financeiras. Essa modelagem servirá como base para o desenvolvimento funcional do sistema e permitirá o alinhamento com os objetivos de negócio do projeto.

---

## IC04 - Documentação das Regras de Negócio

**Objetivo:**  
Identificar, descrever e registrar todas as regras de negócio que regem o funcionamento do sistema SGP, garantindo conformidade com os objetivos organizacionais e suporte à lógica do sistema.

**Descrição:**  
Este caso de uso tem como finalidade formalizar as regras de negócio que impactam o comportamento do SGP. Isso inclui diretrizes sobre análises financeiras, geração de alertas, critérios de avaliação de desempenho financeiro e políticas de acesso à informação. A documentação clara das regras de negócio assegura consistência na implementação, facilita a manutenção do sistema e garante que todas as funcionalidades estejam alinhadas às expectativas e restrições dos usuários e do negócio.

---

## IC05 - Documentação dos Requisitos Não Funcionais

**Objetivo:**  
Especificar os requisitos não funcionais do sistema SGP, estabelecendo critérios de qualidade relacionados a desempenho, segurança, usabilidade, escalabilidade e confiabilidade.

**Descrição:**  
Este caso de uso tem como foco a elaboração de uma documentação técnica que descreva os requisitos não funcionais do sistema, que são essenciais para garantir a robustez e eficiência da solução. A documentação incluirá aspectos como tempo de resposta, disponibilidade, compatibilidade com dispositivos, requisitos de segurança da informação e critérios de manutenção. Esses requisitos complementam os funcionais e são fundamentais para atender às expectativas dos usuários e assegurar a viabilidade técnica do projeto.

---

## IC06 - Backlog

**Autor:** Gerente de Projeto  
**Objetivo:**  
Registrar e organizar as funcionalidades, melhorias e correções previstas para o sistema SGP, priorizando de acordo com o valor para o usuário e a complexidade de implementação.

**Descrição:**  
O Backlog contém todas as demandas identificadas para o projeto, descritas em forma de histórias de usuário ou tarefas técnicas. Cada item é detalhado com critérios de aceitação, esforço estimado e prioridade. Esse artefato é dinâmico e evolui ao longo do desenvolvimento, sendo atualizado conforme surgem novas necessidades ou mudanças de escopo. Ele é essencial para o planejamento ágil e para garantir a entrega de valor contínuo ao cliente.

---

## IC07 - Quadro Kanban

**Autor:** Equipe de Desenvolvimento  
**Objetivo:**  
Visualizar e gerenciar o fluxo de trabalho do projeto em tempo real, promovendo transparência, colaboração e acompanhamento contínuo do progresso das atividades.

**Descrição:**  
O Quadro Kanban é utilizado para representar visualmente as etapas do processo de desenvolvimento, como "A Fazer", "Em Progresso" e "Concluído". As tarefas do backlog são movimentadas entre as colunas à medida que avançam no fluxo. Esse artefato permite à equipe identificar gargalos, monitorar prazos e manter um ritmo de entrega constante, alinhado às práticas de desenvolvimento ágil.

---

## IC08 - Análise de Custos PUC

**Autor:** Gerente de Projeto  
**Objetivo:**  
Estimar o custo e o esforço necessário para o desenvolvimento do sistema SGP, utilizando a técnica de Pontos por Casos de Uso (PUC), com o intuito de garantir o planejamento orçamentário, a viabilidade econômica e apoiar processos de financiamento e tomada de decisão.

**Descrição:**  
A Análise de Custos baseada em Pontos por Casos de Uso (PUC) considera o tamanho funcional do sistema a partir da forma como os usuários interagem com ele, a complexidade das funcionalidades requeridas e a quantidade de passos envolvidos na execução de cada tarefa. A técnica avalia cada caso de uso do sistema atribuindo uma pontuação proporcional à sua complexidade (simples, média ou complexa), e a partir dessa pontuação, estima-se o esforço em horas/homem necessário para sua implementação. Posteriormente, essa estimativa é convertida em valor monetário, considerando os perfis profissionais envolvidos e seus respectivos custos. Esta abordagem possibilita uma estimativa realista de custos e prazos, essencial para a gestão do projeto.

---

# Regras para Controle de Mudanças e Versionamento dos Itens de Configuração (ICs)

## Controle de Mudanças

As alterações nos Itens de Configuração (ICs) deverão ser realizadas por meio de *commits* na plataforma GitHub, garantindo o registro histórico das versões anteriores. 

Cada *commit* deve conter uma mensagem clara e objetiva, descrevendo a modificação realizada. Recomenda-se o uso de um padrão para as mensagens, como:


**Exemplos:**
- `doc: atualização da descrição do IC03 - Modelo To-Be`
- `fix: correção na estrutura do Diagrama de Casos de Uso`
- `feat: inclusão do IC08 - Análise de Custos (PUC)`

Dessa forma, o versionamento dos ICs será mantido de forma organizada e rastreável ao longo do desenvolvimento do projeto.

