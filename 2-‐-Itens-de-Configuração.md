## Tarefa:
1. Listar os itens de configuração (IC's) do seu projeto
2. Especificar as diretrizes para identificação dos IC's do projeto
3. Especificar as regras para organização dos IC's no repositório do projeto
4. Especifique as regras para o controle de mudanças e de versionamento dos IC's.
5. Envie o link do repositório do seu projeto (Git hub - WIKI)


Slides Tópico 4

### 🧾 Itens de Configuração de Software (ICS)

| Nome do IC                             | Autor / Responsável       | Objetivo / Finalidade                                                                 | Documento de Especificação               | Descrição das Alterações / Revisor                            |
|----------------------------------------|----------------------------|----------------------------------------------------------------------------------------|-------------------------------------------|---------------------------------------------------------------|
| Código-fonte da aplicação              | Equipe de Desenvolvimento | Implementar a lógica da aplicação conforme os requisitos do sistema                   | Documento de requisitos, Documento técnico| Alterações versionadas via Git; Revisor: Líder técnico        |
| Scripts de banco de dados              | DBA / Desenvolvedor        | Criar e manter a estrutura do banco (tabelas, procedures, índices)                    | Modelo de dados, Documento técnico        | Revisor: DBA responsável; alterações em changelog             |
| Documentação técnica do projeto        | Analista / Desenvolvedor   | Registrar decisões técnicas, arquitetura e padrões utilizados                         | Documento técnico                         | Alterações por mudanças técnicas; Revisor: Analista de sistemas |
| Documento de requisitos                | Analista de Requisitos     | Definir funcionalidades, regras de negócio e escopo                                   | Documento de requisitos                   | Revisado por PO e equipe técnica                              |
| Manual do usuário                      | Analista de Testes / PO    | Orientar o usuário sobre o uso da aplicação                                           | Manual do usuário                         | Revisor: PO / equipe de testes após validações                |
| Plano e casos de testes                | Analista de Testes         | Validar o sistema conforme requisitos                                                 | Plano de testes                           | Atualizações conforme novas features; Revisor: QA             |
| Artefatos de modelagem (UML, BPMN etc) | Analista de Sistemas       | Representar arquitetura, fluxos, dados e processos                                    | Diagramas UML, DER, BPMN                  | Revisado por equipe técnica a cada mudança                    |
| Scripts de implantação                 | DevOps / Desenvolvedor     | Automatizar o processo de deploy do sistema                                           | Procedimentos de Deploy                   | Revisor: DevOps; alterações por versão                        |
| Ambientes (dev, hom, prod)             | Infraestrutura / DevOps    | Configurar ambientes para cada etapa do desenvolvimento                               | Documento de Ambientes / Configuração     | Revisor: Equipe de Infraestrutura                             |


## 1 - Estrutura Técnica do Sistema
* Autor: Equipe de Desenvolvimento
* Objetivo: Definir a base estrutural do sistema, garantindo que ele seja fácil de manter, evoluir e integrar com outras soluções.
* Descrição das Alterações:
Implementação de uma organização modular do sistema, com separação entre as partes responsáveis por processamento de dados, visualização na tela e comunicação entre componentes.
* Responsável pela Revisão: Desenvolvedor Sênior

## 2 - Integração com APIs de instituições financeiras
* Autor: Equipe de Desenvolvedores
* Objetivo: Integrar APIs de instituições financeiras para permitir que os usuários tenham todas as informações bancárias diretamente atreladas em tempo real à plataforma
* Descrição das alterações: Desenvolvimento e integração de APIs bancárias para possibilitar que a plataforma consuma os dados do cliente como extrato, incluindo as receitas e todos os seus gastos (para quem pagou e qual finalidade). Isso ampliará a utilidade do aplicativo, resultando em um menor esforço por parte do usuário, uma vez que ele não precisará cadastrar essas informações manualmente na plataforma.
* Responsável pela revisão: Tech Lead

## 3 - Protótipo Funcional (Versão Inicial do Sistema)
