Welcome to the Tele-visao wiki!

# TeleVisao - Fluxo da aplicação Mobile

### Protótipo

O protótipo foi realizado no projeto prévio, dando forma ao que foi elaborado durante os requisitos. Assim, determinou-se o que seria o MVP. Os arquivos de product vision, requisitos e mockups podem ser fornecidos a título de prover os dados que forma utilizados para basear esta pesquisa.

### Stack

- React utilizando node.js
- Uso do EXPO para facilitar os testes do aplicativo em browser, dispositivos android e dispositivos IOS.

### Fluxo do App

## Introdução

Este documento representa um documento técnico abrangente para o aplicativo móvel, meticulosamente desenvolvido utilizando React (JavaScript) e Expo. Aqui, descrevemos detalhadamente a arquitetura, as tecnologias adotadas e as funcionalidades essenciais.

### Stack Tecnológica

O aplicativo é fundamentado nas seguintes tecnologias de vanguarda:

- **React Native:** A escolha para o desenvolvimento de aplicativos móveis nativos, baseado flexibilidade do React.
- **JavaScript:** A linguagem escolhida pode gerar códigos eficientes através de sua sintaxe.
- **Expo:** Uma plataforma para simplificar as complexidades do desenvolvimento React Native, desde a construção e teste, até a distribuição.

## Funcionalidades Principais

### 1. Autenticação de Usuários

[imagem da tela]()

#### Descrição Técnica

A autenticação do usuário é garantida por meio da implementação de uma tela de Login informando as credenciais: usuário (email) e senha. Essa tela de login utilizará os dados informados através da tela de Cadastro (e.g. nome, data de nascimento, email).

O Firebase utiliza um serviço de autenticação que simplifica o processo ao integrar o Firebase Authentication em um aplicativo, podemos fazer esta autenticação por e-mail/senha.

O armazenamento seguro de credenciais é realizado pelo próprio banc. Ele também  oferece suporte a tokens JWT (utilizado se precisamos identificar usuários autenticados) e facilita a implementação de práticas de segurança definidas pelas LGPD. O Firebase lida com as complexidades da autenticação de forma eficiente.

#### Fluxo de Funcionamento

1. O usuário submete suas credenciais (e-mail/senha) através do formulário de login.
2. As credenciais são transmitidas ao servidor de forma segura.
3. O servidor irá validar as credenciais e emite um token.
4. O token é armazenado com segurança no aplicativo.
5. O usuário autenticado obtém acesso às funcionalidades restritas do aplicativo ao seu tipo de usuário.

#### 1.2 Tipos de usuário

#### Descrição dos casos de uso

- Médico requisitante: Responsável por definir a necessidade de um exame de fundo de olho. Essa pessoa terá o contato com o paciente, precisará solicitar que um examinador realize o exame e que o oftalmologista retorne o laudo.
- Examinador (Coleta): Responsável por coletar as imagens de coletas pendentes e torná-las disponíveis ao oftalmologista
- Médico Oftalmologista: Responsável por laudar as alterações ou características encontradas nas amostras de imagens de uma coleta feita
- Administrador (Médico Responsável): Responsável por cadastrar novos locais, selecionar pessoa coletora, verificar usuários e autorizá-los.


#### Fluxo de Funcionamento:

1. O usuário origina uma nova tarefa no aplicativo.
2. Os dados da tarefa são encaminhados ao servidor.
3. O servidor atualiza a base de dados e notifica todos os dispositivos conectados.
4. As alterações propagam-se instantaneamente em todos os dispositivos autenticados.

### Usuário: Requisitante | Solicitar exames

[Imagem da tela]()

#### Descrição Técnica:

A implementação da funcionalidade de solicitar exames inclui um formulário de dados (e.g. nome completo, sexo, data de nascimento, local, matrícula, leito atual, histórico do paciente). É importante que o requisitante informe limites de tempo que o paciente possui para realizar a coleta e retorno.

#### Fluxo de Funcionamento:

1. O requisitante envia o pedido de exame
2. Examinador que está disponível, poderá realizar o exame conforme disponibilidade
3. Esse exame é enviado para laudar e volta para o nosso requisitante com os dados, o que trás a próxima funcionalidade relacionada.

### Usuário: Requisitante | Ver laudos

[imagem da tela]()

#### Descrição Técnica:

A funcionalidade de ver laudos tem como objetivo proporcionar ao nosso usuário requisitante o overview de dados da análise da coleta de cada um dos pacientes das suas unidades vinculadas.

#### Fluxo de Funcionamento

1. O usuário requisitante irá aguardar após solicitar o exame
2. O aplicativo utiliza os dados das coletas realizadas que já foram analisadas
3. Os dados ficam em Ver Laudos para acesso.

### Usuário: Examinador | Coletas em andamento

[imagem da tela]()

#### Descrição Técnica

O examinador da semana possuirá uma tag atribuída ao seu usuário e visível através deste perfil. A partir do momento que uma coleta é aceita em Exames Pendentes, o examinador terá ela em coletas em andamento. A ideia também é ter um controle de tempo de até que momento a coleta poderá ser realizada.

#### Fluxo de Funcionamento

1. Aceita uma Coleta Pendente
2. A coleta se torna Coleta em Andamento
3. O usuário pode selecionar a coleta em andamento para preencher os dados do paciente.
4. Identificar as imagens através do formulário.
5. A coleta se torna Coleta Feita.
6. A coleta irá para o oftalmologista

### Usuário: Examinador | Exames Pendentes

[imagem da tela]()

#### Descrição Técnica

O usuário examinador pode ver a lista de coletas pendentes à serem realizadas.

#### Fluxo de Funcionamento

1. O requisitante envia a necessidade de uma coleta
2. Ela se torna uma Coleta Pendente
3. Aguarda ser escolhida pelo examinador


### Usuário: Examinador | Coletas feitas

[imagem da tela]()

#### Descrição Técnica

Após os dados serem preenchidos durante a Coleta em Andamento, o examinador terá essa coleta como uma coleta feita. Essa coleta aguardará o laudo.

#### Fluxo de Funcionamento

1. Uma coleta em andamento é concluída
2. Se torna uma coleta feita
3. Aguarda laudo do oftalmologista

### Usuário: Examinador | Coletas feitas

[imagem da tela]()

#### Descrição Técnica

Após os dados serem preenchidos durante a Coleta em Andamento, o examinador terá essa coleta como uma coleta feita. Essa coleta aguardará o laudo.

#### Fluxo de Funcionamento

1. Uma coleta em andamento é concluída
2. Se torna uma coleta feita
3. Aguarda laudo do oftalmologista

### Usuário: Oftalmologista | Exames Pendentes

[imagem da tela]()

#### Descrição Técnica

Após uma coleta ser realizada com sucesso, ela se torna um exame pendente ao oftalmologista. Com isso, temos uma abordagem a qual o oftalmologista precisará laudar as imagens coletadas. No futuro, é esperado que se tenha um fluxo ao qual o oftalmologista indique o laudo sem precisar escolher se fará.

#### Fluxo de Funcionamento

1. Uma coleta feita passa para o oftalmologista
2. Acessa a aba de Exames Pendentes.
3. Preenche os dados do laudo
4. Este laudo será um laudo concluído em Ver Laudos.

### Usuário: Oftalmologista | Ver Laudos

[imagem da tela]()

#### Descrição Técnica

Os dados preenchidos no formulário ficam disponíveis para acesso do usuário. Assim, temos um controle de quais laudos foram realizados

#### Fluxo de Funcionamento

1. Laudo é concluído e encaminhado para Ver Laudos
2. Laudo é enviado para o requisitante referente à necessidade do paciente

### Usuário: Administrador | Cadastrar Local

[imagem da tela]()

#### Descrição Técnica

Pensando que os centros médicos envolvidos no processo de análise das imagens podem expandir, a funcionalidade visa cadastrar novos locais. 

#### Fluxo de Funcionamento

1. Inserir o nome do local a ser cadastrado 

### Usuário: Administrador | Autorizar usuários

[imagem da tela]()

#### Descrição Técnica

Pensando que novas pessoas podem ser adicionadas em um local como parte da equipe de saúde, essa funcionalidade visa autorizar os 3 diferentes perfis existentes na aplicação.

#### Fluxo de Funcionamento

1. Inserir os dados referentes ao novo integrante da equipe. 
2. Definir de qual local é a pessoa
3. Autorizar seu perfil

### Usuário: Administrador | Verificar usuários

[imagem da tela]()

#### Descrição Técnica

Pensando que pessoas podem estar ou não adicionadas em um local como parte da equipe de saúde, essa funcionalidade visa exibir os usuários com acesso à aplicação.

#### Fluxo de Funcionamento

1. O administrador pode visualizar o nome dos usuários autorizados

### Usuário: Administrador | Selecionar examinador da semana 

[imagem da tela]()

#### Descrição Técnica

A funcionalidade permite determinar quem será o responsável pela coleta da semana.

#### Fluxo de Funcionamento

1. A funcionalidade mostra a lista de examinadores disponíveis
2. Ao selecionar, essa informação será disponível para o examinador também


## Conclusão

Este documento ofereceu uma visão de pontos importantes do funcionamento do app Tele-Visao. A ideia é que essa documentação irá permanecer viva para poder ser sempre atualizada com novos links, funcionalidades e updates que possam ocorrer no funcionamento do projeto. Para mais detalhes técnicos, também podemos realizar uma call detalhada sobre o código, estrutura e práticas realizadas.