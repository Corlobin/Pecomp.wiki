A Gestão da Qualidade de um software visa garantir a qualidade do software através da definição e normatização de processos de desenvolvimento. O principal objetivo é garantir um produto final que satisfaça as expectativas do cliente, dentro daquilo que foi acordado normalmente. Uma outra definição para a Garantia de Qualidade, é "assegurar que os produtos de trabalho e a execução dos processos estejam em conformidade com os planos, procedimentos e padrões estabelecidos". [MPS.BR, Guia Geral]. Desse modo, estamos usando a MPS.br para garantir a qualidade do projeto.

Os resultados da Gestão da Qualidade, segundo a norma **MPS.br** são:

1. "GQA 1.  A aderência dos produtos de trabalho aos padrões, procedimentos e requisitos aplicáveis é avaliada objetivamente, antes dos produtos serem entregues e em marcos predefinidos ao longo do ciclo de vida do projeto”
2. "GQA 2.  A aderência dos processos executados às descrições de processo, padrões e procedimentos é avaliada objetivamente"
3. "GQA 3.  Os problemas e as não-conformidades são identificados, registrados e comunicados"
4. "GQA 4. Ações corretivas para as não-conformidades são estabelecidas e acompanhadas até as suas efetivas conclusões. Quando necessário, o escalamento das ações corretivas para níveis superiores é realizado, de forma a garantir sua solução"

# Ferramentas de Qualidade & Versionamento

Uma das ferramentas utilizadas para garantir a qualidade do software foi o uso do [Travis](travis-ci.org/Corlobin/Pecomp). O Travis é um validador de código que, a cada mudança feita e enviada para o branch master, ele é automaticamente chamado. A partir daí, o Travis roda todos os casos de testes feito em **BDD** e realiza a validação das mudanças.

Outra ferramenta para a gerência de qualidade do software é o **SONAR**. O Sonar é responsável por garantir que o código não terá vulnerabilidades e que, toda a alteração feita, irá impactar positivamente no cliente. Um exemplo disso é a UX. 

A avaliação do Sonar do projeto Pecomp pode ser visto aqui:
https://sonarqube.com/component_issues?id=br.ifes.pecomp%3APecomp#resolved=false|types=CODE_SMELL

O Github é usado para o controle de versionamento do projeto, controlando todas as mudanças envolvidas.

# Desenvolvimento com BDD e Cucumber


O BDD, Desenvolvimento Guiado por Comportamento, é uma técnica de desenvolvimento Ágil que faz com que os desenvolvedores colaborem com os stackholders do projeto. Ele é uma forma de representação dos testes do sistema de alto nível, que, qualquer pessoa, ao ver um teste desenvolvido em BDD, consiga identificar o que o teste faz e quais os resultados esperados.

Todo código BDD pode ser visualizado [aqui](https://github.com/Corlobin/Pecomp/tree/master/Pecomp/src/test/resources)

# Documentos de Qualidade

Para garantir uma qualidade melhor na documentação do projeto foram criados os documentos Projeto Detalhado, Gerência de Configuração e Gestão de Projetos. Estes são responsáveis por realizar o controle de mudanças, listar o objetivo do projeto e o seu detalhamento.

## 


## Checklist da qualidade


Item|Sim|Não|N/A|Data|Comentários
|---------------|--------|---------|--------|--------|--------|
O projeto tem um documento de qualidade?|X||||
O plano de qualidade foi revisto?|X||||
Todos os stakeholders tem acesso ao plano de qualidade?|X||||
O plano de qualidade está consistente com o restante dos documentos do projeto?|X||||
Todas as métricas estão aceitáveis pelo cliente?|X||||
Todas as métricas estão claras?|X||||
O gerente do projeto estabeleceu um repositório para todos os documentos?|X||||








