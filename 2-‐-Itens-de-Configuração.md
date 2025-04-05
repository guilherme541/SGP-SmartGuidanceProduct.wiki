# Itens de Configuração

## IC01 - Canvas
* Autor: Gerente de Projeto
* Objetivo: Apresentar uma visão abrangente do modelo de negócios do aplicativo, contemplando os principais elementos estratégicos, tais como proposta de valor, segmentos de clientes, canais de distribuição, fontes de receita e estrutura de custos.
* Descrição das Alterações: Desenvolvimento e validação do Business Model Canvas em conjunto com os stakeholders, visando o alinhamento das expectativas e dos objetivos de negócio ao escopo do projeto.
* Responsável pela revisão: Tech Lead

## IC02 - Diagrame de Casos de Uso
* Autor: Gerente de Projeto
* Objetivo: Integrar APIs de instituições financeiras para permitir que os usuários tenham todas as informações bancárias diretamente atreladas em tempo real à plataforma
* Descrição das alterações: Desenvolvimento e integração de APIs bancárias para possibilitar que a plataforma consuma os dados do cliente como extrato, incluindo as receitas e todos os seus gastos (para quem pagou e qual finalidade). Isso ampliará a utilidade do aplicativo, resultando em um menor esforço por parte do usuário, uma vez que ele não precisará cadastrar essas informações manualmente na plataforma.
* Responsável pela revisão: Tech Lead

## IC03 - Modelo To-Be
* Autor: Gerente de Projeto
* Objetivo: Permitir que os usuários visualizem de forma clara e interativa seus dados financeiros consolidados dentro da plataforma.
* Descrição das alterações: Implementação de um painel central que apresenta gráficos, indicadores e relatórios com base nos dados bancários e de consumo dos usuários. O dashboard permitirá filtros por período, categorias de gastos e metas financeiras, oferecendo uma experiência personalizada e facilitando a análise da situação financeira.
* Responsável pela revisão: Tech Lead

## IC04 - Documentação das Regras de Negócio 
* Autor: Gerente de Projeto
* Objetivo: Habilitar o registro de novos usuários na plataforma, garantindo a segurança e integridade das informações inseridas.
* Descrição das alterações: Desenvolvimento do fluxo de cadastro com autenticação por e-mail e senha, validação de dados obrigatórios (como CPF/CNPJ, e-mail e número de telefone) e aceite dos termos de uso e política de privacidade. O processo garante o controle de acesso à plataforma e possibilita a personalização da experiência para cada usuário.
* Responsável pela revisão: Product Owner

## IC05 - Documentação dos Requisitos Não Funcionais
* Autor: Gerente de Projeto
* Objetivo: Validar automaticamente os dados cadastrais das empresas que utilizam a plataforma, assegurando conformidade e autenticidade.
* Descrição das alterações: Integração com serviços de validação de CNPJ, como Receita Federal e Serpro, para conferência de situação cadastral, razão social, endereço e atividades econômicas. Esta funcionalidade aumenta a confiabilidade da plataforma e reduz a entrada de dados inválidos ou fraudulentos.
* Responsável pela revisão: Tech Lead


# Regras para Controle de Mudanças e Versionamento dos Itens de Configuração (ICs)

## Controle de Mudanças
Realização de Commits pela plataforma GitHub, mantendo as versões antigas armazenadas com o objetivo de controlar as alterações na IC ao longo do tempo. 