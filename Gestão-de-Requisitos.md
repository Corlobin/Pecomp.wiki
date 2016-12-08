**Projeto:** Pecomp  
**Responsáveis:** Antonio Ricardo Alexandre Brasil e Hanna Tátila de Sousa

### Sumário

1. [Introdução](https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Requisitos#introdu%C3%A7%C3%A3o)
2. [Apresentação](https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Requisitos#apresenta%C3%A7%C3%A3o)
3. [Requisitos de usuário](https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Requisitos#requisitos-de-usu%C3%A1rio)
4. [Requisitos não funcionais](https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Requisitos#requisitos-n%C3%A3o-funcionais)
5. [Regras de negócio](https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Requisitos#regras-de-neg%C3%B3cio)
6. [Diagrama para exemplificar o domínio](https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Requisitos#diagrama-para-exemplificar-o-dom%C3%ADnio)
7. [Matriz de rastreabilidade de requisitos](https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Requisitos#matriz-de-rastreabilidade)


### Introdução

Este documento apresenta os requisitos de usuário do sistema Pecomp e está organizado da seguinte forma: a Seção 2 contém uma apresentação do sistema descrevendo os motivos, necessidades e benefícios do projeto. A Seção 3 apresenta a lista de requisitos de usuário. A seção 4 apresenta a lista de requisitos não funcionais do sistema. Na Seção 5, são apresentadas as regras de negócio identificadas. A Seção 6 traz um diagrama para representar o domínio. A Seção 4 aponta a matriz de rastreabilidade utilizada para rastrear as mudanças nos requisitos.

### Apresentação

O Exame Nacional para Ingresso na Pós-Graduação em Computação (POSCOMP) é um exame aplicado em todas as regiões do Brasil. Em parceria com a Sociedade Peruana de Computação, desde 2006 o Exame passou a ser realizado no Peru. O POSCOMP testa conhecimentos na área de Computação e tem como objetivo específico avaliar os conhecimentos de candidatos a Programas de Pós-Graduação em Computação oferecidos no Brasil. A grande maioria dos Programas de Pós-Graduação no País utiliza, de alguma forma, o resultado do POSCOMP em seu processo seletivo.   

O POSCOMP foi concebido para permitir que os candidatos a cursar Programas de Pós-Graduação em Computação possam participar dos processos seletivos em vários Programas no País, sem a necessidade de deslocamento para a sede de cada um dos Programas postulados pelo candidato, cumprindo assim um forte papel de inclusão social.   

Em 2015 foram mais de 3500 inscritos e em 2016 3600. Isso mostra que a cada ano o numero de pessoas interessadas em uma pós graduação cresce cada vez mais. E não são apenas estudantes Brasileiros que realizam a prova, estudantes de toda a américa latina e até estudantes de doutorado devem ter a nota da poscomp para realização da inscrição em algum programa de mestrado. Na Universidade Federal do Espírito Santo (Ufes) por exemplo, uma das notas de corte é a nota da Poscomp. Se o estudante não obtiver a nota igual a média da nota nacional, ele está automaticamente eliminado do processo seletivo de mestrado. Por um lado isso é bom, uma vez que estudantes que não possuem nenhum conhecimento na área são eliminados por outro lado é ruim, estudantes que estão a muito tempo parados acabam tendo muita matéria acumulada para estudar, tornando mais demorado o processo de ingresso para um programa de mestrado.

O estudo para a Poscomp normalmente é uma tarefa desgastante, são conteúdos extensos que exigem muita dedicação. A Sociedade Brasileira de Computação (SBC) não fornece referências bibliograficas e os estudantes muitas vezes se veem perdidos: quais referências buscar para estudar para a prova? quais materias focar, quais os pontos que eu devo melhorar? Tendo em vista essa demanda, foi realizado uma busca para encontrar plataformas que oferecessem ao estudante meios de estudo para o exame nacional de ciência da computação. Por meio dessa pesquisa foi notado que existe um aplicativo que fornece simulados para a Poscomp, mas, o seu limitador é o número de questões e o fato do aplicativo não apresentar um meio de acompanhamento do desempenho do candidato. Então, a proposta do Pecomp é criar uma plataforma de ensino para estudo do conteúdo da prova Poscomp, que engaje o aluno a estudar por meio de simulados elaborados com questões de provas passadas (que permitem a colaboração de comentários pelos usuários), disponibilização de materiais de estudo,  informações sobre datas e notícias importantes relacionadas ao tema e feedback de desempenho nas matérias.   

### Requisitos de Usuário

Tomando por base o contexto do sistema, foi feito a fase de coleta de estórias dos usuários. A partir dessa coleta, foram encontrados requisitos gerais, baseados nas estórias dos usuários.


Identificador | Descrição | Prioridade | Depende
--------------|-----------|------------|---------
RF01|O sistema deve cadastrar login e senha dos usuário. |Alta|-	
RF02|O sistema deve permitir o login de usuários.|Alta|RF01
RF03|O sistema deve permitir que o usuário atualize seus dados.|Média|RF02
RF04|O sistema deve oferecer acesso a leitura de livros on-line.|Alta|RF02
RF05|O sistema deve oferecer acesso a leitura de apostilas on-line.|Média|RF02
RF06|O sistema deve oferecer acesso a visualização de vídeos on-line.|Alta|RF02
RF07|O sistema deve informar datas importantes relacionadas ao Poscomp.|Alta|RF02
RF08|O sistema deve disponibilizar simulados categorizados por disciplina.|Alta|RF02
RF09|O sistema deve disponibilizar simulados categorizados por ano.|Média|RF02
RF10|O sistema deve permitir a inserção de comentários relacionados às questões dos simulados.|Média|RF02, RF08, RF09
RF11|O sistema deve permitir a avaliação dos comentários das questões|Média|RF02, RF10
RF12|O sistema deve permitir o filtro dos comentários com melhor avaliação.|Média|RF02, RF11
RF13|O sistema deve avaliar o desempenho do usuário nos simulados.|Alta|RF02, RF08, RF09
RF14|O sistema deve gerar um ranking com o desempenho de todos os  usuários do sistema.|Alta|RF02, RF13
RF15|O sistema deve gerar um ranking com o desempenho dos usuários agrupados por Instituição.|Média|RF02, RF13
RF16|O sistema deve permitir que os usuários visualizem  o perfil de outros usuários.|Baixa|RF02, RF01
RF17|O sistema deve permitir que o administrador do sistema poste notícias no website.|Alta|RF02
RF18|O sistema deve permitir que o administrador insira novos conteúdos no website.|Alta|RF02
RF19|O sistema deve permitir que o administrador cadastre novas questões no website.|Alta|RF02
   


## Requisitos não funcionais

Identificador | Descrição | Prioridade | Depende
--------------|-----------|------------|---------
RNF01|O sistema deve ser desenvolvido para web.|Alta|-
RNF02|A persistência das informações deve ser implementada, em um primeiro momento, em um Sistema Gerenciador de Bancos de Dados Relacionais (SGBDR) livre (Postgres ou MySQL).|Alta|-
RNF03|O sistema deve ser desenvolvido em Java. |Alta|-
RNF04|O software deve ter controle de versão no github|Alta|-
RNF05|Todos os dados de entrada devem ser validados pelo sistema|Alta|-
RNF06|O sistema deve ser de fácil manutenção|Alta|-
RNF07|O sistema poderá sofrer mudanças de banco de dados|Média|-

## Regras de negócio

Uma empresa pode funcionar sem software, mas, nenhuma empresa sobrevive sem suas regras de negócio. As regras de negócio são as regras que redigem a empresa. Na Pecomp não é diferente.


Identificador | Descrição  
--------------|-----------
RN01|O número máximo de questões do simulado geral deve ser exatamente igual ao número de questões da Poscomp.
RN02|Um aluno só pode se cadastrar uma única vez utilizando o seu e-mail, sem repetições.
RN03|Todas os livros e apostilas contidas na plataforma devem ser de livre acesso e open source.


## Diagrama para exemplificar o domínio

O diagrama escolhido para exemplificar o domínio foi o Diagrama de Casos de Uso do sistema. 

![Caso de Uso - Pecomp](https://github.com/Corlobin/Pecomp/blob/master/Website/Imagens/CasoDeUso.png)  

## Matriz de rastreabilidade de requisitos

Para exibir os relacionamentos entre os requisitos levantados, armazenamos os elos de rastreabilidade em uma matriz, criando uma matriz de dependência entre os requisitos. Essa matriz representa o mapeamento entre alvo e fonte, onde os requisitos alocados nas linhas da matriz representam os alvos e os requisitos das colunas representam as fontes. Assim, quando um elemento alvo depende de um elemento fonte, a célula da matriz que mapeia os dois é preenchida com um 'x'. Como exemplo, temos na nossa matriz que RF02 depende de RF01.

![](https://github.com/Corlobin/Pecomp/blob/master/Imagens_wiki/MatrizRatreabilidade.png?raw=true)
