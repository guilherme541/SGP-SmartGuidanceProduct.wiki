# Itens de Configuração

## IC01 - Modelo de arquitetura Hexagonal para Aplicação
* Autor: Equipe de Desenvolvedores
* Objetivo: Estabelecer a estrutura de organização do código-fonte para a plataforma, utilizando o padrão Hexagonal (Ports and Adapters) para separar a lógica de negócio, a apresentação e o controle da aplicação.
* Descrição das alterações: Adoção do modelo Hexagonal na codificação da aplicação, proporcionando uma melhor organização do código e facilitando futuras atualizações e manutenções. O modelo Hexagonal ajudará a separar as preocupações relacionadas ao gerenciamento de informações financeiras, à interface do usuário e à manipulação de dados, tornando o aplicativo mais escalável e fácil de entender.
* Responsável pela revisão: Tech Lead

## IC02 - Integração com APIs de instituições financeiras
* Autor: Equipe de Desenvolvedores
* Objetivo: Integrar APIs de instituições financeiras para permitir que os usuários tenham todas as informações bancárias diretamente atreladas em tempo real à plataforma
* Descrição das alterações: Desenvolvimento e integração de APIs bancárias para possibilitar que a plataforma consuma os dados do cliente como extrato, incluindo as receitas e todos os seus gastos (para quem pagou e qual finalidade). Isso ampliará a utilidade do aplicativo, resultando em um menor esforço por parte do usuário, uma vez que ele não precisará cadastrar essas informações manualmente na plataforma.
* Responsável pela revisão: Tech Lead

## IC03 - Dashboard para visualização dos dados na plataforma
* Autor: Equipe de Desenvolvedores
* Objetivo: Permitir que os usuários visualizem de forma clara e interativa seus dados financeiros consolidados dentro da plataforma.
* Descrição das alterações: Implementação de um painel central que apresenta gráficos, indicadores e relatórios com base nos dados bancários e de consumo dos usuários. O dashboard permitirá filtros por período, categorias de gastos e metas financeiras, oferecendo uma experiência personalizada e facilitando a análise da situação financeira.
* Responsável pela revisão: Tech Lead

## IC04 - Cadastro na plataforma
* Autor: Equipe de Desenvolvedores
* Objetivo: Habilitar o registro de novos usuários na plataforma, garantindo a segurança e integridade das informações inseridas.
* Descrição das alterações: Desenvolvimento do fluxo de cadastro com autenticação por e-mail e senha, validação de dados obrigatórios (como CPF/CNPJ, e-mail e número de telefone) e aceite dos termos de uso e política de privacidade. O processo garante o controle de acesso à plataforma e possibilita a personalização da experiência para cada usuário.
* Responsável pela revisão: Product Owner

## IC05 - Validação da documentação da empresa
* Autor: Equipe de Desenvolvedores
* Objetivo: Validar automaticamente os dados cadastrais das empresas que utilizam a plataforma, assegurando conformidade e autenticidade.
* Descrição das alterações: Integração com serviços de validação de CNPJ, como Receita Federal e Serpro, para conferência de situação cadastral, razão social, endereço e atividades econômicas. Esta funcionalidade aumenta a confiabilidade da plataforma e reduz a entrada de dados inválidos ou fraudulentos.
* Responsável pela revisão: Tech Lead

## IC06 - Configurações dos alertas recebidos pelos usuários
* Autor: Equipe de Desenvolvedores
* Objetivo: Oferecer aos usuários a possibilidade de personalizar quais tipos de alertas desejam receber e por quais canais.
* Descrição das alterações: Implementação de um módulo de preferências onde o usuário poderá escolher receber alertas sobre gastos excessivos, metas não cumpridas, saldo em queda, entre outros. As notificações poderão ser enviadas por e-mail, push notification ou dentro da própria plataforma. A funcionalidade respeita as preferências individuais e melhora o engajamento com o sistema.
* Responsável pela revisão: Product Owner

# Regras para Controle de Mudanças e Versionamento dos Itens de Configuração (ICs)

## Controle de Mudanças
Toda alteração em um IC existente deve iniciar com a criação de uma Issue no GitHub.

A Issue deve conter:
* Descrição clara da mudança;
* Justificativa;
* Impacto esperado;
* Arquivos e módulos afetados.

## Branches para ICs
Cada mudança relacionada a um IC deve ser feita em uma branch específica com o seguinte padrão de nomenclatura:
* [icXX-descricao-resumida]

## Pull Requests
As alterações devem ser submetidas por meio de um Pull Request para a branch principal (main ou dev).
O Pull Request deve:

* Referenciar a Issue relacionada;
* Incluir detalhes técnicos da modificação;
* Listar os arquivos e ICs impactados;
* Ser revisado por pelo menos:
  - 1 revisor técnico (desenvolvedor ou arquiteto);
  - 1 revisor funcional (analista de requisitos ou PO).