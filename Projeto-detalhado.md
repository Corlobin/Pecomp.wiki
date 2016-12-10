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
8. [Configuração do Projeto](https://github.com/Corlobin/Pecomp/wiki/Projeto-detalhado#telas-do-sistema)
9. [SELENIUM - Testes](https://raw.githubusercontent.com/Corlobin/Pecomp/master/Imagens_wiki/SELENIUM.png)

### Introdução

Este documento tem como objetivo apresentar um _breview_ de como o projeto está estruturado, desde os diagramas desenvolvidos utilizando a linguagem UML até as descrições dos padrões escolhidos para o projeto.


### Diagrama para exemplificar a solução

Tipo do diagrama|Diagrama|Descrição
|---------------|--------|---------
Diagrama de casos de uso do sistema|![](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/CasoDeUso-c621a97.png?raw=true)|Neste diagrama podemos visualizar as funções de um usuário no sistema
Diagrama de banco de dados|![](https://raw.githubusercontent.com/Corlobin/Pecomp/master/Imagens_wiki/diagramaER.png)|Neste diagrama podemos visualizar o banco de dados 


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
Trello | Organizador de tarefas e eventos

### Telas do sistema

#### Página de login
Página de login onde os usuários inserem seus dados e acessam o sistema. Caso não tenha cadastro no sistema, o usuário pode selecionar a opção “Cadastrar” e ter acesso à página de cadastro.
  
<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/login.png" width="540">      
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/login.png?raw=true)


#### Página de cadastro
O usuário insere seus dados, caso os dados sejam válidos, é feito um cadastro no sistema e o usuário recebe uma mensagem de retorno informando se o cadastro foi realizado ou não.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/cadastro.png" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/cadastro.png?raw=true)

#### Página de notícias
Essa página possui notícias referentes à área de computação. Ela possui um ícone de calendário no canto inferior direito. Quando o mouse passa por cima do ícone, são apresentadas informações sobre datas importantes relacionadas ao Poscomp.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/noticias.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/noticias.png?raw=true)

#### Página de escolha de disciplina
Nesta página, o usuário deve escolher a disciplina desejada que formará as questões do simulado. 

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_adisciplina_ini.png?raw=true" width="540">   
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_adisciplina_ini.png?raw=true)


#### Página do simulado agrupado por disciplina
Nesta página, serão apresentadas questões aplicadas no POSCOMP relacionadas à disciplina escolhida pelo usuário.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_disc_fim.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_disc_fim.png?raw=true)

#### Página de escolha da prova por ano
Página de escolha de uma prova aplicada em um determinado ano. A partir da escolha do ano, o usuário será apresentado a questões que foram aplicadas na POSCOMP do ano escolhido.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_ano_ini.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_ano_ini.png?raw=true)

#### Página do simulado por ano
Página contendo as questões do ano escolhido pelo usuário.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_ano_fim.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_ano_fim.png?raw=true)

#### Página do simulado geral
Página contendo o simulado geral. O simulado geral será gerado a partir de questões aleatórias de todos os anos e de todas as disciplinas, não tendo uma sequência determinada. Por exemplo, pode vir sequencialmente três questões de cálculo e uma de fundamentos de computação. Desse modo, o usuário não fica focado em realizar várias questões de uma só disciplina, tendo uma aleatoriedade na realização da prova.
Da mesma forma, temos uma página inicial onde o usuário seleciona a quantidade de questões que deseja realizar.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_alea_ini.png?raw=true" width="540">   
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_alea_ini.png?raw=true)

Selecionada a quantidade de questões, é retornado um simulado com a quantidade de questões solicitada.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_alea_fim.png?raw=true" width="540">   
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/simu_alea_fim.png?raw=true)

#### Página de conteúdo: livros
Nessa página, o usuário tem acesso à diversos livros da área de computação. Podendo fazer download desses conteúdos.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/livros.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/livros.png?raw=true)

#### Página de conteúdo: apostilas
Nessa página, o usuário tem acesso à diversas apostilas da área de computação. Podendo fazer download desses conteúdos.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/apostilas.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/apostilas.png?raw=true)

#### Página de conteúdo: vídeos
Página contendo vídeos relacionados a diversas disciplinas. Estes vídeos podem ser assistidos em tela cheia e/ou pausados.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/videos.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/videos.png?raw=true)


#### Página do desempenho do usuário
Página contendo o desempenho individual do usuário e geral de todos os usuários do sistema. Nesta página, o usuário poderá visualizar o seu desempenho por matérias ( analisando a quantidade de erros e acertos que ele vem acumulando por matérias), assim como o desempenho geral dos usuários do sistema.


<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/grafico_estudante.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/grafico_estudante.png?raw=true)

#### Página de desempenho da Instituição
Nesta página, inicialmente, é possível visualizar um gráfico com o desempenho geral de todas as Instituições cadastradas no sistema (apresentando os erros e acertos gerais).

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/grafico_insti_geral.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/grafico_insti_geral.png?raw=true)

O usuário tem ainda a opção de selecionar uma Instituição para visualizar seu desempenho individual por matéria.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/grafico_inst_individual.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/grafico_inst_individual.png?raw=true)

#### Página do perfil do usuário
Página contendo o perfil do usuário. Nesta página, o usuário poderá realizar a modificação do seu perfil (alterando o nome, por exemplo). 

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/perfil2.png?raw=true" width="540">   
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/perfil2.png?raw=true)

E para atualizar a foto do perfil, o usuário pode tirar uma foto instantânea pela webcam e atualizar sua imagem.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/perfil-foto.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/perfil-foto.png?raw=true)

#### Adicionar Questões
A partir daqui temos as telas relacionadas ao administrador do sistema, que poderá cadastrar informações relevantes. 
Nesta página, o administrador pode inserir questões para os simulados. Tendo que preencher todos os dados referentes ao enunciado da questão.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_questao1.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_questao1.png?raw=true)

E depois os dados relacionados às alternativas das questões.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_questao2.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_questao2.png?raw=true)

#### Adicionar Conteúdos
Essa é uma tela de redirecionamento para os cadastros de Livros, Apostilas e Vídeos.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_conteudo.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_conteudo.png?raw=true)

#### Adicionar livros
Nesta página o administrador pode cadastrar os livros com suas respectivas informações que serão listados para os usuários na página de livros.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_livro.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_livro.png?raw=true)

#### Adicionar apostilas
Nesta página o administrador pode cadastrar as apostilas com suas respectivas informações que serão listadas para os usuários na página de apostilas.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_apostila.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_apostila.png?raw=true)

#### Adicionar vídeos
Nesta página o administrador pode cadastrar os vídeos com suas respectivas informações que serão listadas para os usuários na página de vídeos.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_videos.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_videos.png?raw=true)

#### Adicionar datas
Nesta página o administrador pode cadastrar a data de inscrição do Poscomp e a data de aplicação da prova. Ao cadastrar, o calendário de aviso de datas da página de notícias é atualizado.

<img src="https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_data.png?raw=true" width="540">    
[Visualizar em tela cheia](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/add_data.png?raw=true)





### Descrição dos padrões de projeto utilizados

Para implementar a funcionalidade de login do usuário utilizamos o padrão de projetos **Singleton**. Utilizamos também em outras páginas, para que estas sejam instanciadas apenas uma unica vez no projeto. 

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/a897bba2dcbdf608dd621c9d2fd986e1c30c8d8b/Imagens_wiki/PadraoSingleton.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/a897bba2dcbdf608dd621c9d2fd986e1c30c8d8b/Imagens_wiki/PadraoSingleton.png)

Como podemos ver, utilizamos o @SessionScoped para definir que essa página irá ser criada uma unica vez por sessão do usuário. Utilizamos também a propriedade @ManagedProperty, para garantir que, quando um usuário entrar no sistema, ele não precisará carregar todos os dados toda hora.

Utilizamos o padrão de projetos Decorator para definir uma padronização nas páginas. Dessa forma, utilizamos ele para que não seja criada a mesma página com o mesmo código, e sim, reutilizar um código existente. Essa funcionalidade foi implementada no JSF utilizando templates.


<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/master/Imagens_wiki/padraoDecorator.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/master/Imagens_wiki/padraoDecorator.png)


Um outro padrão que utilizamos foi o **MVC**. Esse padrão foi explicado anteriormente com algumas modificações.

<img src="https://raw.githubusercontent.com/Corlobin/Pecomp/master/Imagens_wiki/MVC.png" width="540">    
[Visualizar em tela cheia](https://raw.githubusercontent.com/Corlobin/Pecomp/master/Imagens_wiki/MVC.png)



### Configuração do Projeto

Para que o sistema funcione perfeitamente no computador, é necessário:

1. Utilizar o Java 8
2. Utilizar o Dynamic Web Module 3.1 
3. Utilizar o tomcat 9 + e a última versão do Postgre
	
Todos as depêndencias a serem utilizados no projeto estão localizados dentro do arquivo pom.xml.

É necessário também atualizar o Hibernate e rodar os primeiros scripts de inserção no banco (arquivo importa.sql localizado no src/main/resources), ele irá fazer a criação do banco. Para que isso funcione bem, troque dentro do persistence.xml a seguinte linha:

`<property name="hibernate.hbm2ddl.auto" value="create-drop" />`


Após iniciar o servidor pela primeira vez com a configuração acima, troque o create-drop para update. Não esquecendo também de atualizar o usuário e senha do banco para o do postgre utilizado.
	
_Observações: Para que a funcionalidade de upload de imagem no perfil do usuário funcione, é necessário realizar algumas configurações no TOMCAT. Uma vez que se o sistema estivesse em produção real seria utilizado um servidor para armazenar os arquivos de upload (livros, apostilas, imagens de perfil), no nosso caso, não tínhamos um servidor FTP disponível, então colocamos o servidor de arquivos no próprio servidor web em algum local do disco. (C:\\RESOURCES\\PASTAS)._
_Acrescentar antes do final do server.xml a tag:_

`<Context docBase="C:/resources/fotos/" path="/Pecomp/images" />`

### Selenium

É com imenso prazer que afirmamos que usamos o SELENIUM para realizar a automação dos testes do nosso sistema.

![ORGULHO](https://raw.githubusercontent.com/Corlobin/Pecomp/master/Imagens_wiki/SELENIUM.png)

FICOU MARAVILHOSO. Baixem, executem o LoginBDD e assistam o resultado. Lindo demais. 👍 