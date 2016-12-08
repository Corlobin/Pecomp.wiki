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


### Diagrama para exemplificar a solução

Tipo do diagrama|Diagrama|Descrição
|---------------|--------|---------
Diagrama de casos de uso do sistema|![](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/CasoDeUso-c621a97.png?raw=true)|Neste diagrama podemos visualizar as funções de um usuário no sistema



### Personas

As personas do projeto são basicamente aquelas pessoas que possuem mais interesse em realizar um estudo para tentar o Exame Nacional para Ingresso na Pós-Graduação em Computação (Poscomp). A plataforma também poderá ser usada por pessoas que tem o interesse em estudar para concursos na área da computação, uma vez que, todas as questões compostas são por áreas que normalmente os concursos pedem.

    | Descrição | Objetivo
:---------------:|:---------:|:----------:
<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/graduandos.png" width="240">| Hanna Tátila e Ricardo Brasil são estudantes do curso de Sistemas de Informação e estão na fase final da graduação. Eles demonstram interesse pela área de pesquisa e desejam ingressar em um programa de mestrado para continuar sua vida acadêmica. | Passar em um programa de mestrado acadêmico ou profissional.
<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/mestrando.png" width="240">| Rafael já é mestre e deseja ampliar sua formação acadêmica com um título de doutorado. Como o Poscomp é necessário para realizar o doutorado, Rafael pode utilizar a ferramenta para testar seus conhecimentos e assim, entrar em um programa de doutorado. | Avaliar o seu conhecimento para ingresso em um programa de doutorado.
<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/instituicao.png" width="240">|  O Instituto Federal do Espírito Santo - Campus Serra é uma faculdade bem conceituada que está sempre em busca de aprimorar seus métodos acadêmicos. Pensando nisso, ela gostaria de ter métodos de avaliar o desempenho de seus alunos e identificar em quais matérias eles estão indo mal ou bem e realizar ações de mitigação para melhorar o ensino. | Analisar o desempenho de alunos das universidades.

### Definição da arquitetura de software
A arquitetura escolhida foi a MVC. 

![](http://www.edsongoncalves.com.br/wp-content/uploads/2010/02/Figura-51.jpg)



### Descrição da tecnologia utilizada

    | Descrição
--------|----------
Java | Linguagem de programação do sistema
GitHub| Versionador e controlador de mudanças de código
Travis| Validador de código	
Cucumber| Framework de teste para testes de software 	
Postgre SQL| Banco de Dados, versão 8.4	
Eclipse Neon | IDE de desenvolvimento	
Facelets  | Gerenciador de templates open source
Primefaces  | UI Framework para Java EE

### Telas do sistema

#### Página de login
Página de login onde os usuários inserem seus dados e acessam o sistema. Caso não tenha cadastro no sistema, o usuário pode selecionar a opção “Cadastrar” e ter acesso à página de cadastro.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/login.png" width="540"  >     
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/login.png)


#### Página de cadastro
O usuário insere seus dados, caso os dados sejam válidos, é feito um cadastro no sistema e o usuário recebe uma mensagem de retorno informando se o cadastro foi realizado ou não.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/cadastro.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/cadastro.png)

#### Página de notícias
Essa página possui notícias referentes à área de computação. Ela possui um ícone de calendário no canto inferior direito. Quando o mouse passa por cima do ícone, são apresentadas informações sobre datas importantes relacionadas ao Poscomp.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/inicio.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/inicio.png)

#### Página de escolha de disciplina
Nesta página, o usuário deve escolher a disciplina desejada que formará as questões do simulado. 

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/escolha_disciplina.png" width="540">   
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/escolha_disciplina.png)


#### Página do simulado agrupado por disciplina
Nesta página, serão apresentadas questões aplicadas no POSCOMP relacionadas à disciplina escolhida pelo usuário.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/disciplina.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/disciplina.png)

#### Página de escolha da prova por ano
Página de escolha de uma prova aplicada em um determinado ano. A partir da escolha do ano, o usuário será apresentado a questões que foram aplicadas na POSCOMP do ano escolhido.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/escolha_ano.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/escolha_ano.png)

#### Página do simulado por ano
Página contendo as questões do ano escolhido pelo usuário.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/ano.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/ano.png)

#### Página do simulado geral
Página contendo o simulado geral. O simulado geral será gerado a partir de questões aleatórias de todos os anos e de todas as disciplinas, não tendo uma sequência determinada. Por exemplo, pode vir sequencialmente três questões de cálculo e uma de fundamentos de computação. Desse modo, o usuário não fica focado em realizar várias questões de uma só disciplina, tendo uma aleatoriedade na realização da prova.
Da mesma forma, temos uma página inicial onde o usuário seleciona a quantidade de questões que deseja realizar.


<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/geral.png" width="540">   
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/geral.png)

Selecionada a quantidade de questões, é retornado um simulado com a quantidade de questões solicitada.

Colocar imagem aqui******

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
Página contendo vídeos relacionados a determinada disciplina. Estes vídeos podem ser assistidos em tela cheia e/ou pausados.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/videos-calculo.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/videos-calculo.png)

#### Página do desempenho do usuário
Página contendo o desempenho individual do usuário e geral de todos os usuários do sistema. Nesta página, o usuário poderá visualizar o seu desempenho por matérias ( analisando a quantidade de erros e acertos que ele vem acumulando por matérias), assim como o desempenho geral dos usuários do sistema.


<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/desempenho.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/desempenho.png)

#### Página de desempenho da Instituição
Nesta página, inicialmente, é possível visualizar um gráfico com o desempenho geral de todas as Instituições cadastradas no sistema (apresentando os erros e acertos gerais). O usuário tem ainda a opção de selecionar uma Instituição para visualizar seu desempenho individual por matéria.

Imagem******


#### Página do perfil do usuário
Página contendo o perfil do usuário. Nesta página, o usuário poderá realizar a modificação do seu perfil (alterando o nome, por exemplo). 

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/meu_perfil.png" width="540">   
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/meu_perfil.png)

E para atualizar a foto do perfil, o usuário pode tirar uma foto instantânea pela webcam e atualizar sua imagem.

Imagem ***

#### Adicionar Questões
A partir daqui temos as telas relacionadas ao administrador do sistema, que poderá cadastrar informações relevantes. 
Nesta página, o administrador pode inserir questões para os simulados. Tendo que preencher todos os dados referentes ao enunciado da questão.

Imagem *

E depois os dados relacionados às alternativas das questões.

Imagem *

#### Adicionar Conteúdos
Essa é uma tela de redirecionamento para os cadastros de Livros, Apostilas e Vídeos.

#### Adicionar livros
Nesta página o administrador pode cadastrar os livros com suas respectivas informações que serão listados para os usuários na página de livros.

#### Adicionar apostilas
Nesta página o administrador pode cadastrar as apostilas com suas respectivas informações que serão listadas para os usuários na página de apostilas.

#### Adicionar datas
Nesta página o administrador pode cadastrar a data de inscrição do Poscomp e a data de aplicação da prova. Ao cadastrar, o calendário de aviso de datas da página de notícias é atualizado.





### Descrição dos padrões de projeto utilizados

Os padrões de projetos a serem utilizados no sistema estão descritos no [Enterprise Application Architecture](http://martinfowler.com/eaaCatalog/).  São eles:

1. [Lazy load](http://martinfowler.com/eaaCatalog/lazyLoad.html)
2. [Facade](http://martinfowler.com/eaaCatalog/remoteFacade.html)
3. [Session state](http://martinfowler.com/eaaCatalog/clientSessionState.html)
4. [Singleton]()


