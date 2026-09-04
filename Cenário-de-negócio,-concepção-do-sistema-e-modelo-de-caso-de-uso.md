### Cenário de negócio / Concepção:

**O problema ou oportunidade percebida:** No Brasil, milhares de pessoas passam por dificuldades financeiras que causam uma insegurança enorme no dia a dia, pois não sabem se vão conseguir fazer a compra do mês no mercado, se vão conseguir pagar o aluguel, a água ou a luz. Isso pode acontecer por alguns motivos, desde não ter emprego, ou a ter um emprego, porém não ganhar o suficiente, ou até mesmo por não ser um emprego registrado, e ganhar abaixo do que deveria e sem benefícios. Isso é resultado de diversos fatores, seja o site de vagas que precisa pagar para ter prioridade de acesso, a falta de salários que consigam bancar uma vida atualmente. 

**A razão ou justificativa para esta demanda:** Devido a falta de um lugar especializado para divulgar vagas para pessoas em vulnerabilidade financeira, 
A descrição sucinta do produto de software que será produzido: O software será um app, na parte de visitantes será possível simular o dia a dia da vida de trabalhadores brasileiros, onde é possível alterar valores do salario. Já na parte dos contratantes será onde poderá adicionar e gerenciar vagas, por fim na parte dos trabalhadores será por onde terá acesso ao banco de dados.

**Identifique os clientes, usuários e demais envolvidos/impactados com o produto:**

**Visitantes** pessoas que buscam se informar sobre o assunto, com dados retirados de fontes confiáveis e unificados de maneira facilitada. 

**Trabalhadores** são diretamente impactados por não ter um local focado para a distribuição de vagas para pessoas necessitadas. 

**Contratantes** por vezes não sabem o real impacto do salário ofertado por sua empresa, e mesmo que saiba não tem um local para ajudar pessoas que procuram um salário digno. 

Identifique os principais critérios de qualidade para o produto:

### Modelo de caso de uso:

**Identificar casos de uso de negócio por ator (cumprir metas do usuário):**

**Visitante:** Acessar texto de apresentação/ Acessar simulador/ Alterar o salário

**Empregador:** Fazer Login/ Adicionar Vaga/ Gerenciar vaga

**Trabalhador:** Acessar Banco de Vagas/ Acessar área de ajuda/ Acessar processos seletivos

**Administrador do Sistema:** Gerenciar usuários/ Gerenciar Segurança

**Descrever os casos de uso de forma resumida:**

UC01:  o administrador tem que gerenciar questões de segurança referentes aos dados dos usuários. 

UC02: o administrador tem que gerenciar os usuários cadastrados no sistema 

UC03: o visitante terá acesso as informações iniciais do sistema (parte que explica o objetivo do sistema e informa o usuário sobre os dados oficiais sobre o assunto no Brasil) 

UC04: o visitante pode acessar e usar o simulador para entender o dia a dia de uma pessoa que ganha determinado salário. Tendo a opção de mudar o salário base que o simulador utiliza. 

UC05: caso o visitante queira se cadastrar, ele pode optar por se tornar um “trabalhador” ou “empregador” 

UC06: o empregador pode ofertar uma nova vaga no banco de vagas, definindo o salário, benefícios, o tempo de inscrição e as etapas do processo seletivo. 

UC07: o empregador pode gerenciar vagas já cadastradas, seja mudando o valor do salário, aumentando o tempo de inscrição ou simplesmente apagar a vaga. 

UC08:  o empregador pode fazer o login para ter acesso a funções e áreas que somente um empregador pode executar/acessar. 

UC09:  o trabalhador pode fazer o login para ter acesso a funções e áreas que somente um empregador pode executar/acessar. 

UC10: o trabalhador pode acessar o banco de vagas e visualizar as vagas ofertadas para o perfil dele. 

UC11: o trabalhador pode acessar a área de ajuda, onde terá acesso a benefícios compatíveis com seu perfil e ongs que podem ajudá-los. 

UC12: o trabalho pode gerenciar seus processos seletivos, onde pode desistir ou acompanhar suas candidaturas. 

**Descrever 1 caso de uso crítico/mais importante do sistema de forma completa:**

UC10:

**Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados:**

![Diagrama de casos de uso](https://i.postimg.cc/nhHn0pzk/Captura-de-tela-2026-09-03-210343.png)

**Protótipo de baixa fidelidade (Wireframe)**