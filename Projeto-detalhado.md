### Introdução

Este documento apresenta tem como objetivo apresentar um _breview_ de como o projeto está estruturado, desde os diagramas desenvolvidos utilizando a línguagem UML até as descrições dos padrões escolhidos para o projeto.


### Diagramas para exemplificar a solução

Tipo do diagrama|Diagrama|Descrição
|---------------|--------|---------
Diagrama de casos de uso do sistema|imagem|Neste....


### Personas

As personas do projeto são basicamente aquelas pessoas que possuem mais interesse em realizar um estudo para tentar o Exame Nacional para Ingresso na Pós-Graduação em Computação (Poscomp). A plataforma também poderá ser usada por pessoas que tem o interesse em estudar para concursos na área da computação, uma vez que, todas as questões compostas são por áreas que normalmente os concursos pedem.

    | Persona | Descrição
:---------------:|:---------:|:----------:
<img src="https://github.com/Corlobin/Pecomp/blob/master/Website/Imagens/Students-512.png" width="240">| Estudantes de graduação | São estudantes de curso de computação (Sistemas de Informação, Ciência da Computação, Engenharia da Computação, outros) que, ja na graduação, demonstram interesse pela área de pesquisa e desejam ingressar em um programa de mestrado para continuar sua vida acadêmica.
<img src="https://github.com/Corlobin/Pecomp/blob/master/Website/Imagens/download%201.png" width="240">| Mestrandos e mestres | Como a prova é necessaria para realizar o doutorado, esses estudantes podem utilizar a ferramenta para testar seus conhecimentos e assim, entrar em um programa de doutorado.     
<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/master/Website/Imagens/Icons8-Windows-8-Science-University.ico" width="240">| Universidades  | Universidades podem analisar o desempenho dos seus estudantes, descobrindo em quais materias eles estão indo mal ou bem e realizar ações de mitigação para melhorar o ensino.     

### Definição da arquitetura de software

### Descrição da tecnologia utiliza

### Telas do sistema

#### Página de login
Página de login onde os usuários inserem seus dados e acessam o sistema. Caso não tenha cadastro no sistema, o usuário pode selecionar a opção “Registrar” e ter acesso à página de cadastro.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/login.png" >
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/login.png)


#### Página de cadastro
O usuário insere seus dados, caso os dados sejam válidos, é feito um cadastro no sistema e o usuário é redirecionado 
para a página de login para acessar o sistema com seu novo cadastro.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/cadastro.png" >
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/cadastro.png)

#### Página inicial
Essa página possui notícias referentes à área de computação. É possível filtrar o conteúdo utilizando o campo “Pesquisar”. Além disso, todas as páginas possuem um ícone de calendário no canto inferior direito. Quando o mouse passa por cima do ícone, são apresentadas informações sobre datas importantes relacionadas ao Poscomp.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/inicio.png" >
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/inicio.png)

#### Página de escolha de disciplina
Nessa página, o usuário deve escolher a disciplina desejada que formará as questões do simulado. 

#### Página do simulado agrupado por disciplina
Nessa página, serão apresentadas questões aplicadas no POSCOMP relacionadas à disciplina escolhida pelo usuário. O usuário tem ainda a opção de comentar as questões, assim como visualizar comentários feitos por outros usuários, além de avaliar esses comentários.

#### Página de escolha da prova por ano
Página de escolha de uma prova aplicada em um determinado ano. A partir da escolha do ano, o usuário será apresentado a questões que foram aplicadas na POSCOMP do ano escolhido. 

#### Página do simulado por ano
Página contendo as questões do ano escolhido pelo usuário. O usuário poderá mostrar os comentários acerca de determinada questão e comentar sobre as questões, além de ter a possibilidade de avaliar os comentários dos usuários.

#### Página do simulado geral
Página contendo o simulado geral. O simulado geral será gerado a partir de questões aleatórias de todos os anos e de todas as disciplinas, não tendo uma sequência determinada. Por exemplo, pode vir sequencialmente três questões de cálculo e uma de fundamentos de computação. Desse modo, o usuário não fica focado em realizar várias questões de uma só disciplina, tendo uma aleatoriedade na realização da prova.


#### Página de conteúdo: livros
Nessa página, o usuário tem acesso à diversos livros da área de computação. Podendo fazer download desses conteúdos.

#### Página de conteúdo: apostilas
Nessa página, o usuário tem acesso à diversas apostilas da área de computação. Podendo fazer download desses conteúdos.

#### Página de conteúdo: vídeos
O usuário tem acesso a repositórios de vídeos agrupados por disciplina, podendo filtrá-los por disciplina.


#### Página de visualização dos vídeos
Página contendo vídeos relacionados a determinada disciplina escolhida pelo usuário. Estes vídeos podem ser assistidos em tela cheia e/ou pausados.


#### Página do desempenho do usuário
Página contendo o desempenho do usuário. Nessa página, o usuário poderá visualizar o seu desempenho por matérias ( analisando a quantidade de erros que ele vem cometendo nos últimos dias ) o número de inscritos por instituição ( quantidade de alunos de determinada instituição que realizam simulados na plataforma ) e a tabela de acertos por disciplina, mostrando a curva de aprendizado. Uma funcionalidade é a visualização do perfil que está sendo apresentada nessa imagem. Em todas as páginas o usuário ao clicar na foto poderá selecionar para visualizar o perfil ou sair do sistema.

#### Página do perfil do usuário
Página contendo o perfil do usuário. Nessa página, o usuário poderá realizar a modificação do seu perfil (alterando o nome por exemplo), mudança do email, troca de instituição e atualização da descrição do seu perfil. (Ex.: áreas de interesse no programa de mestrado/doutorado).

### Descrição dos padrões de projeto utilizados


