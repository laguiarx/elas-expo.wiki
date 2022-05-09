# **Especificação de Requisitos de Software**

## Projeto: ELAS

**Equipe**:

Lucas Aguiar, Lucas Borges, Matheus Taurino e Patrícia Rodrigues

**Disciplina: Análise de Sistemas II**

Professor: Edinilson da Silva Vida
2022 – Faculdade Cesusc

**SUMÁRIO**

- **1. INTRODUÇÃO**
- 1.1 MOTIVAÇÃO
- 1.2 BUSINESS MODEL CANVAS
- 1.3 VISÃO GERAL DA SOLUÇÃO
- 1.4 DESCRIÇÃO DOS USUÁRIOS
- **2. DETALHAMENTO DO PROCESSO DE DESENVOLVIMENTO DE SOFTWARE**
- **3. ESTRUTURA ANALÍTICA DO PROJETO**
- **4. CRONOGRAMA INICIAL**
- **5. DETALHAMENTO DA PERSISTÊNCIA DE DADOS**
- 5.1 PROJETO CONCEITUAL
- **6. ESPECIFICAÇÃO DE REQUISITOS**
- 6.1 ATORES
- 6.2 REQUISITOS FUNCIONAIS
- 6.3 REQUISITOS NÃO FUNCIONAIS
- 6.4 REGRAS DE NEGÓCIO
- 6.5 MENSAGENS DO SISTEMA
- 6.6 REQUISITOS ADIADOS
- **7. DIAGRAMA DE CASO DE USO**
- **8. DIAGRAMA DE CLASSE**
- **REFERÊNCIAS**

## 1. INTRODUÇÃO

Esta seção tem por objetivo documentar o projeto referente ao Projeto de Conclusão do Curso de Análise e Desenvolvimento de Sistemas da Faculdade Cesusc. Nas próximas seções, serão apresentados os principais problemas que motivaram a realização deste projeto, a ferramenta de planejamento estratégico (Business Model Canvas), a visão geral da solução, e a descrição dos principais usuários da ferramenta.

### 1.1 MOTIVAÇÃO

  Esta seção descreve a situação atual do negócio a ser explorado pelo projeto e o impacto que a nova solução irá prover.
  O Brasil tem anualmente cerca de 66mil casos de estupro, cerca de 180 por dia. Nesse cenário, empoderar Mulheres (Cis e Trans) e travestis na busca por ajuda em casos tentativa de abuso é a motivação do ELAS. O foco é reduzir a quantidade de vítimas desses crimes oferecendo uma plataforma para rápida comunicação com as autoridades competentes. O maior objetivo do ELAS é ajudar pessoas, oferecendo uma solução tecnológica para transmudar um problema antigo.

| O problema é...      | Elevado índice de casos de abuso sexual e a dificuldade de entrar em contato com a polícia e ou autoridades competentes de forma rápida e eficaz.                                                                                                                                                                                                                              |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Que afeta...         | Mulheres (Cis e Trans) e travestis: Que sofrem as tentativas de abuso sexual; Forças policiais: Recebem denúncias com informações imprecisas ou inexatas o que acaba dificultando o atendimento da ocorrência. Estado: Se vê incapaz de cumprir seus deveres de proteção e cuidado, e que devido a grande quantia de vítimas precisa arcar com um grande custo socioeconômico. |
| O impacto disto é... | Números elevados de abuso sexual que gera problemas psicológicos, sociais e econômicos para as vítimas e sociedade de forma geral. Além da incapacidade das forças policiais de prestar suporte mais imediato a esses problemas gera desconfiança social no trabalho da polícia e sentimento de insegurança e impunidade na população.                                         |
| A solução seria...   | Criar um aplicativo capaz de, mediante um cadastro prévio do usuário, oferecer um canal de comunicação específico com a polícia para casos de abuso, alertando a polícia através de um único clique em casos de tentativas de abuso. Maximizando as chances de o crime ser evitado e/ou o culpado seja punido.                                                                 |

### 1.2 Business Model Canvas

  Esta seção apresenta o Business Model Canvas, mais conhecido como Canvas, uma ferramenta de planejamento estratégico formatada em nove blocos, que permite desenvolver, discutir e visualizar o modelo de negócio relacionado ao projeto proposto. Neste sentido, são apresentadas algumas sugestões de operação e geração de valor do negócio ao mercado, e de mapeamento de possíveis fluxos e processos.

![](https://github.com/LucasAguiarr/elas-expo/blob/main/src/assets/images/Canvas.jpeg)

### 1.3 Visão Geral da Solução

  **Esta seção apresenta de maneira detalhada as principais ideias do projeto a ser desenvolvido, destacando as principais funcionalidades que caracterizam o sistema.
  Sumário Executivo:**
  A proposta é desenvolver um Aplicativo de alerta de abuso sexual com geolocalização para notificar imediatamente a polícia de ataques. A função primária dele será cadastrar os usuários vítimas em um banco de dados, onde o cadastro será compartilhado com a Polícia no momento que o botão “PERIGO” for pressionado no aplicativo. A informação enviada deverá conter a localização da vítima, e todos os seus dados cadastrais preenchidos previamente para facilitar o trabalho da Polícia.

### 1.4 Descrição dos Usuários

  **Esta seção descreve os futuros usuários da aplicação e os principais problemas que limitam sua produtividade.**
  Administradores e desenvolvedores do aplicativo: Legalidade do projeto e sua aplicação prática; conhecimento das técnicas e ferramentas necessárias para desenvolvimento do projeto; parceria com o Estado e Polícia para teste e implementação do sistema.
  Vítima, principalmente Mulheres (Cis ou Trans) e Travesti: Acesso a internet para que seja possível gerar a solicitação de “PERIGO”; em casos de violência doméstica, manter o aplicativo no smartphone sem sofrer represálias do abusador.
  Polícia: Atender a quantidade de solicitações geradas pelo aplicativo; identificar as solicitações indevidas; ter efetivo para processar as solicitações e despachar viaturas.
  Estado: Fazer a compra da licença e dos serviços de manutenção do aplicativo; viabilizar legalmente a utilização do Aplicativo.

## 2. DETALHAMENTO DO PROCESSO DE DESENVOLVIMENTO DE SOFTWARE
  **Esta seção descreve as diversas fases, tarefas e atividades que compreendem o desenvolvimento do produto de software. Um processo é um conjunto estruturado de atividades necessárias para desenvolver um sistema de software.**

### 2.1 Especificação de Requisitos de Software
- Processo de desenvolvimento de Software: Scrum
- Concepção inicial da ideia no Modelo Canvas
### 2.2 Projeto
- Desenvolvimento do Termo de Abertura do Projeto
- EAP
- Projeto conceitual, MER
- Definição dos Frameworks: Mobile: React Native + JavaScript e Firebase, Web: Html+CSS, JavaScript e Firebase
- Identidade Visual: Definição da UI e padrões desejados para UX
- Criação dos Wireframes, planta baixa e protótipo final.
### 2.3 Codificação das aplicações
- Codificação do ambiente Mobile
- Codificação do ambiente WEB
### 2.4 Lançamento da versão Alfa
### 2.5 Testagem
### 2.6 Lançamento da Versão Beta
### 2.7 Coleta de feedback e refinamento do protótipo
### 2.8 Lançamento da versão Final (1.0)
### 2.9 Implantação:
- Manuais do sistema
- Importação dos dados
- Treinamento dos usuários

## 3. ESTRUTURA ANALÍTICA DO PROJETO

  **Esta seção descreve a EAP (Estrutura Analítica do Projeto), uma subdivisão hierárquica do trabalho do projeto em partes menores, mais facilmente gerenciáveis. Nela, está organizado o que deve ser feito para produzir as entregas do projeto.**

![](https://github.com/LucasAguiarr/elas-expo/blob/main/src/assets/images/erp.png)

## 4. CRONOGRAMA INICIAL

  **Esta seção apresenta um cronograma inicial para o projeto, destacando quais serão os principais marcos do projeto, o que conterão e quando eles ocorrerão.**

  | Etapas da EAP | Fases/Marcos do Projeto        | Entregáveis                                                                                                            | Data de Início Prevista | Data de Término Prevista |
  | ------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------- | ----------------------- | ------------------------ |
  | 1.1           | Concepção da ideia             | Ideia geral do projeto                                                                                                 | 01/08/2020              | 07/08/2020               |
  |               | Criação do Canvas              | Painel do Canvas                                                                                                       | 15/09/2020              | 23/08/2020               |
  |               | Levantamento de Requisitos     | Doc. Especificação de requisitos                                                                                       | 24/10/2020              | 25/10/2020               |
  |               | Desenvolvimento da EAP         | Fluxograma da EAP                                                                                                      | 10/10/2020              | 29/10/2020               |
  |               | Desenvolvimento da MER         | Fluxograma da MER                                                                                                      | 25/10/2020              | 25/10/2020               |
  | 1.2           | Modelagem da identidade Visual | Mapa da empatia, Personas, Protótipo de baixa fidelidade (wireframe), Guia de estilo UI e protótipo de alta fidelidade | 25/10/2020              | 25/10/2020               |
  |               | Codificação Mobile - etapa 1   | Versão Alfa: Tela de login, tela principal (com a funcionalidade central).                                             | 01/03/2021              | 31/03/2021               |
  |               | Codificação Mobile - etapa 2   | Versão Alfa: cadastro das vítimas, menu de telas.                                                                      | 01/04/2021              | 30/04/2021               |
  |               | Codificação Mobile - etapa 3   | Versão Alfa: tela de configurações (com os dados editáveis da vítima, configurações internas do app, FAQ e logoff).    | 01/05/2021              | 30/07/2022               |
  |               | Codificação WEB                | Site do projeto da API com: tela inicial, tela de produtos, tela de blog.                                              | 18/05/2021              | 30/07/2022               |
  |               | Testagem                       | Versão beta, com os bugs corrigidos                                                                                    | 20/06/2021              | 30/08/2022               |
  | 1.4           | Homologação                    | Checagem completa dos requisitos                                                                                       | 20/06/2021              | 30/08/2022               |
  | 1.3           | Divulgação e venda             | Campanha de Marketing, captação de usuários e clientes, parcerias de divulgação, venda.                                | 27/06/2021              | ...                      |
  | 1.4           | Lançamento do APP              | lançamento da versão 1.0 (final)                                                                                       | 30/09/2022              | 30/09/2022               |
  |               | Implantação                    | Instalação e treinamento dos compradores da API                                                                        | 25/10/2022              | ...                      |

## 5. DETALHAMENTO DA PERSISTÊNCIA DE DADOS

  **Esta seção apresenta os componentes responsáveis por armazenar informações relevantes do sistema de maneira persistente**, ou seja, de maneira que os dados não se percam ao final da execução do software, e possam ser resgatados quando necessário. Nesta etapa, são descritas quais informações devem ser armazenadas, a estrutura destas informações e a maneira de armazenamento.

### 5.1 PROJETO CONCEITUAL

![](https://github.com/LucasAguiarr/elas-expo/blob/main/src/assets/images/projeto_conceitual.png)

## 6. ESPECIFICAÇÃO DE REQUISITOS
  **Esta seção descreve, de forma organizada os itens que caracterizam a finalidade de uso do sistema como**, por exemplo, os atores, os requisitos funcionais (RFs), os requisitos não funcionais (RNFs), as regras de negócio (RNs), as mensagens do sistema (MSGs), os requisitos adiados e o diagrama de casos de uso. O objetivo do documento é fornecer aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação da aplicação.
  A prioridade de cada RF e RNF pode ser classificada como “essencial”, “importante” e “desejável”, de acordo com a descrição abaixo:
  Essencial: Um RF ou RNF essencial, se não for atendido, impede que a aplicação entre em funcionamento. RFs ou RNFs essenciais são imprescindíveis, isto é, têm de ser implementados impreterivelmente.
  Importante: Se um RF ou RNF importante não for atendido, a aplicação pode até entrar em funcionamento, mas de forma não satisfatória. RFs ou RNFs importantes deveriam ser implementados, mas, se não forem, não impedirão a implantação e utilização da aplicação.
  Desejável: Um RF ou RNF desejável, por fim, é aquele cuja ausência de implementação não compromete a operacionalização da aplicação, isto é, a aplicação pode funcionar de forma satisfatória mesmo sem sua implementação. Esses RFs ou RNFs podem ser deixados para versões posteriores da solução, caso não haja tempo hábil para implementá-los na versão que está sendo especificada.

### 6.1 ATORES

**Esta seção apresenta cada ator que desempenha um papel particular de usuário da aplicação.**

| Ator    | Descrição                                                                                                                                                                                                                                                            |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vítima  | Pessoas, em especial mulheres (cis e trans) e travestis, que sofrem, já sofreram ou tenham medo de sofrer abusos sexuais. Buscam, através do aplicativo forma de se sentir um pouco mais seguras, pois possuem um canal de comunicação fácil e rápido com a polícia. |
| Polícia | Entidade de segurança pública com acesso direto às chamas de solicitação de socorro, identificação das vítimas e sua localização para que seja possível prestar socorro mais rapidamente.                                                                            |

### 6.2 REQUISITOS FUNCIONAIS

**Esta seção apresenta as necessidades, características ou funcionalidades esperadas nos processos que são atendidos pelo software proposto.**

| [RF01] O sistema deve permitir o cadastro da vítima com os campos: nome, nome social, CPF, sexo, endereço, telefone, e-mail, confirmação de e-mail, senha e confirmação de senha; |        |           |     |            |     |           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                                                                                                                       |        | Essencial |     | Importante |     | Desejável |
| Ator(es):                                                                                                                                                                         | Vítima |           |     |            |     |           |

| [RF02] O sistema deve exibir os termos e condições de uso para aceite ou não da vítima; |        |           |     |            |     |           |
| --------------------------------------------------------------------------------------- | ------ | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                             |        | Essencial |     | Importante |     | Desejável |
| Ator(es):                                                                               | Vítima |           |     |            |     |           |

| [RF03] O sistema deve enviar uma mensagem de texto para confirmação de cadastro; |        |           |     |            |     |           |
| -------------------------------------------------------------------------------- | ------ | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                      |        | Essencial |     | Importante |     | Desejável |
| Ator(es):                                                                        | Vítima |           |     |            |     |           |

| [RF04] O sistema deve permitir o envio da notificação da vítima em perigo à polícia; |        |           |     |            |     |           |
| ------------------------------------------------------------------------------------ | ------ | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                          |        | Essencial |     | Importante |     | Desejável |
| Ator(es):                                                                            | Vítima |           |     |            |     |           |

| [RF05] O sistema deve permitir a notificação da vítima em perigo à polícia; |         |           |     |            |     |           |
| --------------------------------------------------------------------------- | ------- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                 |         | Essencial |     | Importante |     | Desejável |
| Ator(es):                                                                   | Polícia |           |     |            |     |           |

| [RF06] O sistema deve permitir a identificação da localização da vítima; |         |           |     |            |     |           |
| ------------------------------------------------------------------------ | ------- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                              |         | Essencial |     | Importante |     | Desejável |
| Ator(es):                                                                | Polícia |           |     |            |     |           |

| [RF07] O sistema deve permitir que a polícia acesso os dados de cadastro das vítimas; |         |           |     |            |     |           |
| ------------------------------------------------------------------------------------- | ------- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                           |         | Essencial |     | Importante |     | Desejável |
| Ator(es):                                                                             | Polícia |           |     |            |     |           |

### 6.3 REQUISITOS NÃO FUNCIONAIS

**Nesta seção, estão especificados os requisitos não funcionais ou atributos de qualidade que não estão diretamente relacionados à funcionalidade de um sistema.**

| [RNF01] O sistema só funciona com o uso de internet; |     |           |     |            |     |           |
| ---------------------------------------------------- | --- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                          |     | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                             |     |           |     |            |     |           |

| [RNF02] O sistema deve possuir um tutorial guiado para a vítima durante a inicialização do aplicativo; |     |           |     |            |     |           |
| ------------------------------------------------------------------------------------------------------ | --- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                                            |     | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                                                                               |     |           |     |            |     |           |

| [RNF03] O sistema deve enviar uma mensagem de texto para confirmação de cadastro; |                                                                                  |           |     |            |     |           |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                       |                                                                                  | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                                                          | RF04 - O sistema deve enviar uma mensagem de texto para confirmação de cadastro; |           |     |            |     |           |

| [RNF04] O sistema deve permitir o acesso da localização da vítima; |                                                                          |           |     |            |     |           |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------ | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                        |                                                                          | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                                           | RF07 - O sistema deve permitir a identificação da localização da vítima; |           |     |            |     |           |

| [RNF05] O sistema deve possuir uma API; |                                                                                       |           |     |            |     |           |
| --------------------------------------- | ------------------------------------------------------------------------------------- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                             |                                                                                       | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                | RF08 - O sistema deve permitir que a polícia acesso os dados de cadastro das vítimas; |           |     |            |     |           |

### 6.4 REGRAS DE NEGÓCIO

**Esta seção apresenta as regras de negócio, que são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional.**

| [RN01] A vítima deve se cadastrar previamente no APP; |     |           |     |            |     |           |
| ----------------------------------------------------- | --- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                           |     | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                              |     |           |     |            |     |           |

| [RN02] O sistema deve enviar um código de validação para a vítima através de mensagem de texto; |                                                                                                                                                                    |           |     |            |     |           |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                                     |                                                                                                                                                                    | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                                                                        | RF04 - O sistema deve enviar uma mensagem de texto para confirmação de cadastro; RNF03 - O sistema deve enviar uma mensagem de texto para confirmação de cadastro; |           |     |            |     |           |

| [RN03] sistema só completará o cadastro se o campo do código de validação for o mesmo código enviado à vítima através de mensagem de texto; |                                                                                                                                                                    |           |     |            |     |           |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                                                                                 |                                                                                                                                                                    | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                                                                                                                    | RF04 - O sistema deve enviar uma mensagem de texto para confirmação de cadastro; RNF03 - O sistema deve enviar uma mensagem de texto para confirmação de cadastro; |           |     |            |     |           |

| [RN04] O sistema só será liberado caso a vítima aceite os Termos e condições de uso; |                                                                                         |           |     |            |     |           |
| ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                          |                                                                                         | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                                                             | [RF03] O sistema deve exibir os termos e condições de uso para aceite ou não da vítima; |           |     |            |     |           |

| [RN05] O sistema deve permitir acesso dos dados da vítima através da API para a polícia; |                                                                                       |           |     |            |     |           |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | --------- | --- | ---------- | --- | --------- |
| Prioridade:                                                                              |                                                                                       | Essencial |     | Importante |     | Desejável |
| Casos de uso associados:                                                                 | [RF08] O sistema deve permitir que a polícia acesso os dados de cadastro das vítimas; |           |     |            |     |           |

### 6.5 MENSSAGEM DO SISTEMA

**Esta seção apresenta as mensagens do sistema que definem os diálogos utilizados na interface com o usuário e que podem estar associados a uma ou mais regras de negócio ou casos de uso.**

| Mensagem | Descrição                                                                       | Tipo        |
| -------- | ------------------------------------------------------------------------------- | ----------- |
| [MSG01]  | Seu cadastro foi concluído com sucesso!                                         | Confirmação |
| [MSG02]  | Senha invalida.                                                                 | Erro        |
| [MSG03]  | Senha deve possuir 8 dígitos.                                                   | Alerta      |
| [MSG04]  | Foi encaminhado o e-mail de confirmação para seu o endereço de e-mail informado | Informação  |

### 6.5 REQUISITOS ADIADOS

**Essa seção descreve as necessidades que, a princípio, seriam da competência da aplicação, mas que não serão implementadas, registrando-se o motivo pela qual elas não serão contempladas.**

A proposta do projeto é criar, além do aplicativo um site e um blog que busca, entre outras funcionalidades, orientar as pessoas sobre assédio sexual. O blog trará relatos de vítimas, matérias de psicólogos sobre o assunto e outras notícias com objetivo de informar e encorajar vítimas de violência sexual. Por se tratar de um projeto extenso, inicialmente será desenvolvido apenas o aplicativo já que é o foco principal do projeto, além do fato de que este poderá salvar vidas.
Outra funcionalidade que será postergada devido ao tempo e prioridade é o “Period (controle de ciclo menstrual)”. Essa função foi pensada com objetivo de mascarar a real função do aplicativo, pois muitas mulheres são vítimas dos próprios parceiros e não se sentem seguras em pedir ajuda. Dessa forma as mulheres podem ter um aplicativo e sentir-se protegida em tê-lo no celular.

## 7. DIAGRAMA DE CASO DE USO

**Essa seção apresenta todos os requisitos funcionais da aplicação, especificados como casos de uso.**

![](https://github.com/LucasAguiarr/elas-expo/blob/main/src/assets/images/diagrama_uso.png)

## 8. DIAGRAMA DE CLASSE

Essa seção apresenta o diagrama de classes relacionado ao cenário da aplicação, descrevendo a estrutura estática do sistema.

## REFERÊNCIAS

_Material de apoio das aulas_

[DevMidia](https://www.devmedia.com.br/atividades-basicas-ao-processo-de-desenvolvimento-de-software/5413)

[Crianca.mppr](http://crianca.mppr.mp.br/2020/03/233/ESTATISTICAS-Estupro-bate-recorde-e-maioria-das-vitimas-sao-meninas-de-ate-13-anos.html#:~:text=Foram%2066%20mil%20v%C3%ADtimas%20de,meninas%20de%20at%C3%A9%2013%20anos.)
