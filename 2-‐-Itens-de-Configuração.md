## Tarefa:
1. Listar os itens de configuração (IC's) do seu projeto
2. Especificar as diretrizes para identificação dos IC's do projeto
3. Especificar as regras para organização dos IC's no repositório do projeto
4. Especifique as regras para o controle de mudanças e de versionamento dos IC's.
5. Envie o link do repositório do seu projeto (Git hub - WIKI)


Slides Tópico 4

## 1 - Modelo de arquitetura Hexagonal para Aplicação
* Autor: Equipe de Desenvolvedores
* Objetivo: Estabelecer a estrutura de organização do código-fonte para a plataforma, utilizando o padrão Hexagonal (Ports and Adapters) para separar a lógica de negócio, a apresentação e o controle da aplicação.
* Descrição das alterações: Adoção do modelo Hexagonal na codificação da aplicação, proporcionando uma melhor organização do código e facilitando futuras atualizações e manutenções. O modelo Hexagonal ajudará a separar as preocupações relacionadas ao gerenciamento de informações financeiras, à interface do usuário e à manipulação de dados, tornando o aplicativo mais escalável e fácil de entender.
* Responsável pela revisão: Tech Lead

## 2 - Integração com APIs de instituições financeiras
* Autor: Equipe de Desenvolvedores
* Objetivo: Integrar APIs de instituições financeiras para permitir que os usuários tenham todas as informações bancárias diretamente atreladas em tempo real à plataforma
* Descrição das alterações: Desenvolvimento e integração de APIs bancárias para possibilitar que a plataforma consuma os dados do cliente como extrato, incluindo as receitas e todos os seus gastos (para quem pagou e qual finalidade). Isso ampliará a utilidade do aplicativo, resultando em um menor esforço por parte do usuário, uma vez que ele não precisará cadastrar essas informações manualmente na plataforma.
* Responsável pela revisão: Tech Lead

## 3 - Dashboard para visualização dos dados na plataforma
* Autor: Equipe de Desenvolvedores
* Objetivo: Permitir que os usuários visualizem de forma clara e interativa seus dados financeiros consolidados dentro da plataforma.
* Descrição das alterações: Implementação de um painel central que apresenta gráficos, indicadores e relatórios com base nos dados bancários e de consumo dos usuários. O dashboard permitirá filtros por período, categorias de gastos e metas financeiras, oferecendo uma experiência personalizada e facilitando a análise da situação financeira.
* Responsável pela revisão: Tech Lead

## 4 - Cadastro na plataforma
* Autor: Equipe de Desenvolvedores
* Objetivo: Habilitar o registro de novos usuários na plataforma, garantindo a segurança e integridade das informações inseridas.
* Descrição das alterações: Desenvolvimento do fluxo de cadastro com autenticação por e-mail e senha, validação de dados obrigatórios (como CPF/CNPJ, e-mail e número de telefone) e aceite dos termos de uso e política de privacidade. O processo garante o controle de acesso à plataforma e possibilita a personalização da experiência para cada usuário.
* Responsável pela revisão: Product Owner

## 5 - Validação da documentação da empresa
* Autor: Equipe de Desenvolvedores
* Objetivo: Validar automaticamente os dados cadastrais das empresas que utilizam a plataforma, assegurando conformidade e autenticidade.
* Descrição das alterações: Integração com serviços de validação de CNPJ, como Receita Federal e Serpro, para conferência de situação cadastral, razão social, endereço e atividades econômicas. Esta funcionalidade aumenta a confiabilidade da plataforma e reduz a entrada de dados inválidos ou fraudulentos.
* Responsável pela revisão: Tech Lead

## 6 - Configurações dos alertas recebidos pelos usuários
* Autor: Equipe de Desenvolvedores
* Objetivo: Oferecer aos usuários a possibilidade de personalizar quais tipos de alertas desejam receber e por quais canais.
* Descrição das alterações: Implementação de um módulo de preferências onde o usuário poderá escolher receber alertas sobre gastos excessivos, metas não cumpridas, saldo em queda, entre outros. As notificações poderão ser enviadas por e-mail, push notification ou dentro da própria plataforma. A funcionalidade respeita as preferências individuais e melhora o engajamento com o sistema.
* Responsável pela revisão: Product Owner