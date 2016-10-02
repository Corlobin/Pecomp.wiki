**Projeto:** Pecomp  
**Responsáveis:** Antonio Ricardo Alexandre Brasil e Hanna Tátila de Sousa

### Sumário

1. [Introdução](https://github.com/Corlobin/Pecomp/wiki/Projeto-detalhado#introdu%C3%A7%C3%A3o)
2. [Diagramas para exemplificar a solução](https://github.com/Corlobin/Pecomp/wiki/Projeto-detalhado#diagramas-para-exemplificar-a-solu%C3%A7%C3%A3o)
3. [Personas](https://github.com/Corlobin/Pecomp/wiki/Projeto-detalhado#personas)
4. [Definição da arquitetura de software](https://github.com/Corlobin/Pecomp/wiki/Projeto-detalhado#defini%C3%A7%C3%A3o-da-arquitetura-de-software)
5. [Descrição da tecnologia utilizada](https://github.com/Corlobin/Pecomp/wiki/Projeto-detalhado#descri%C3%A7%C3%A3o-da-tecnologia-utilizada)
6. [Telas do sistema](https://github.com/Corlobin/Pecomp/wiki/Projeto-detalhado#telas-do-sistema)
7. [Descrição dos padrões utilizados](https://github.com/Corlobin/Pecomp/wiki/Projeto-detalhado#descri%C3%A7%C3%A3o-dos-padr%C3%B5es-de-projeto-utilizados)

### Introdução

Este documento tem como objetivo apresentar um _breview_ de como o projeto está estruturado, desde os diagramas desenvolvidos utilizando a linguagem UML até as descrições dos padrões escolhidos para o projeto.


### Diagramas para exemplificar a solução

Tipo do diagrama|Diagrama|Descrição
|---------------|--------|---------
Diagrama de casos de uso do sistema|![](https://github.com/Corlobin/Pecomp/blob/master/Website/Imagens/CasoDeUso.png)|Neste diagrama podemos visualizar as funções de um usuário no sistema



### Personas

As personas do projeto são basicamente aquelas pessoas que possuem mais interesse em realizar um estudo para tentar o Exame Nacional para Ingresso na Pós-Graduação em Computação (Poscomp). A plataforma também poderá ser usada por pessoas que tem o interesse em estudar para concursos na área da computação, uma vez que, todas as questões compostas são por áreas que normalmente os concursos pedem.

    | Descrição | Objetivo
:---------------:|:---------:|:----------:
<img src="https://github.com/Corlobin/Pecomp/blob/master/Website/Imagens/Students-512.png" width="240">| Hanna Tátila e Ricardo Brasil são estudantes do curso de Sistemas de Informação e estão na fase final da graduação. Eles demonstram interesse pela área de pesquisa e desejam ingressar em um programa de mestrado para continuar sua vida acadêmica. | Passar em um programa de mestrado acadêmico ou profissional.
<img src="https://github.com/Corlobin/Pecomp/blob/master/Website/Imagens/download%201.png" width="240">| Rafael já é mestre e deseja ampliar sua formação acadêmica com um título de doutorado. Como o Poscomp é necessário para realizar o doutorado, Rafael pode utilizar a ferramenta para testar seus conhecimentos e assim, entrar em um programa de doutorado. | Avaliar o seu conhecimento para ingresso em um programa de doutorado.
<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/master/Website/Imagens/Icons8-Windows-8-Science-University.ico" width="240">|  O Instituto Federal do Espírito Santo - Campus Serra é uma faculdade bem conceituada que está sempre em busca de aprimorar seus métodos acadêmicos. Pensando nisso, ela gostaria de ter métodos de avaliar o desempenho de seus alunos e identificar em quais matérias eles estão indo mal ou bem e realizar ações de mitigação para melhorar o ensino. | Analisar o desempenho de alunos das universidades.

### Definição da arquitetura de software
A escolha da arquitetura de software utilizando métodos ágeis é bem difícil, uma vez que todos as pessoas técnicas foram ensinadas a pensar na arquitetura de um software antes do início do projeto, a metodologia ágil exige que toda a equipe técnica refine a arquitetura a cada iteração. Em sua maioria, as metodologias ágeis abraçam o escopo flexível, que por consequência trazem requisitos não funcionais e atributos de qualidade flexíveis no mesmo grau. 
Outro ponto a ser pensado é que, a metodologia ágil exige que seja feita entregas parciais do software. Nem sempre se tem o tempo necessário para implementar toda a arquitetura necessária para todo o projeto logo na primeira interação. 

Em contra partida, a arquitetura de software em um projeto ágil exige que sua arquitetura seja incrementada durante as interações do seu projeto, uma vez que o detalhamento dos requisitos não funcionais do projeto ocorre o tempo todo. 

Desse modo, a arquitetura escolhida para o desenvolvimento do sistema Pecomp foi a [arquitetura evolucionaria](http://imasters.com.br/artigo/18469/arquitetura-da-informacao/arquitetura-evolucionaria-e-design-emergente-consideracoes-e-tecnicas-para-arquitetura-agil?trace=1519021197&source=single). 
  

### Descrição da tecnologia utilizada

    | Descrição
--------|----------
Java | Linguagem de programação do sistema
GitHub| Versionador e controlador de mudanças de código
Travis| Validador de código	
Cucumber| Framework de teste para testes de software 	
Postgre SQL| Banco de Dados, versão 8.4	
NetBeansIDE | IDE de desenvolvimento	
Facelets  | Gerenciador de templates open source
Primefaces  | UI Framework para Java EE

### Telas do sistema

#### Página de login
Página de login onde os usuários inserem seus dados e acessam o sistema. Caso não tenha cadastro no sistema, o usuário pode selecionar a opção “Registrar” e ter acesso à página de cadastro.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/login.png" width="540"  >     
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/login.png)


#### Página de cadastro
O usuário insere seus dados, caso os dados sejam válidos, é feito um cadastro no sistema e o usuário é redirecionado 
para a página de login para acessar o sistema com seu novo cadastro.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/cadastro.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/cadastro.png)

#### Página inicial
Essa página possui notícias referentes à área de computação. É possível filtrar o conteúdo utilizando o campo “Pesquisar”. Além disso, todas as páginas possuem um ícone de calendário no canto inferior direito. Quando o mouse passa por cima do ícone, são apresentadas informações sobre datas importantes relacionadas ao Poscomp.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/inicio.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/inicio.png)

#### Página de escolha de disciplina
Nessa página, o usuário deve escolher a disciplina desejada que formará as questões do simulado. 

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/escolha_disciplina.png" width="540">   
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/escolha_disciplina.png)


#### Página do simulado agrupado por disciplina
Nessa página, serão apresentadas questões aplicadas no POSCOMP relacionadas à disciplina escolhida pelo usuário. O usuário tem ainda a opção de comentar as questões, assim como visualizar comentários feitos por outros usuários, além de avaliar esses comentários.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/disciplina.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/disciplina.png)

#### Página de escolha da prova por ano
Página de escolha de uma prova aplicada em um determinado ano. A partir da escolha do ano, o usuário será apresentado a questões que foram aplicadas na POSCOMP do ano escolhido. 

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/escolha_ano.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/escolha_ano.png)

#### Página do simulado por ano
Página contendo as questões do ano escolhido pelo usuário. O usuário poderá mostrar os comentários acerca de determinada questão e comentar sobre as questões, além de ter a possibilidade de avaliar os comentários dos usuários.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/ano.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/ano.png)

#### Página do simulado geral
Página contendo o simulado geral. O simulado geral será gerado a partir de questões aleatórias de todos os anos e de todas as disciplinas, não tendo uma sequência determinada. Por exemplo, pode vir sequencialmente três questões de cálculo e uma de fundamentos de computação. Desse modo, o usuário não fica focado em realizar várias questões de uma só disciplina, tendo uma aleatoriedade na realização da prova.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/geral.png" width="540">   
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/geral.png)

#### Página de conteúdo: livros
Nessa página, o usuário tem acesso à diversos livros da área de computação. Podendo fazer download desses conteúdos.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/livros.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/livros.png)

#### Página de conteúdo: apostilas
Nessa página, o usuário tem acesso à diversas apostilas da área de computação. Podendo fazer download desses conteúdos.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/apostilas.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/apostilas.png)

#### Página de conteúdo: vídeos
O usuário tem acesso a repositórios de vídeos agrupados por disciplina, podendo filtrá-los por disciplina.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/videos.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/videos.png)


#### Página de visualização dos vídeos
Página contendo vídeos relacionados a determinada disciplina escolhida pelo usuário. Estes vídeos podem ser assistidos em tela cheia e/ou pausados.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/videos-calculo.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/videos-calculo.png)

#### Página do desempenho do usuário
Página contendo o desempenho do usuário. Nessa página, o usuário poderá visualizar o seu desempenho por matérias ( analisando a quantidade de erros que ele vem cometendo nos últimos dias ) o número de inscritos por instituição ( quantidade de alunos de determinada instituição que realizam simulados na plataforma ) e a tabela de acertos por disciplina, mostrando a curva de aprendizado. Uma funcionalidade é a visualização do perfil que está sendo apresentada nessa imagem. Em todas as páginas o usuário ao clicar na foto poderá selecionar para visualizar o perfil ou sair do sistema.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/desempenho.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/desempenho.png)

#### Página do perfil do usuário
Página contendo o perfil do usuário. Nessa página, o usuário poderá realizar a modificação do seu perfil (alterando o nome por exemplo), mudança do email, troca de instituição e atualização da descrição do seu perfil. (Ex.: áreas de interesse no programa de mestrado/doutorado).

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/meu_perfil.png" width="540">   
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/meu_perfil.png)


### Descrição dos padrões de projeto utilizados

Os padrões de projetos a serem utilizados no sistema estão descritos no [Enterprise Application Architecture](http://martinfowler.com/eaaCatalog/).  São eles:

1. [Lazy load](http://martinfowler.com/eaaCatalog/lazyLoad.html)
2. [Facade](http://martinfowler.com/eaaCatalog/remoteFacade.html)
3. [Session state](http://martinfowler.com/eaaCatalog/clientSessionState.html)
4. [Singleton]()


