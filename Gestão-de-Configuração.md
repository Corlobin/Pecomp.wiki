**Projeto:** Pecomp  
**Responsáveis:** Antonio Ricardo Alexandre Brasil e Hanna Tatila de Sousa

## Sumário

<style>
    ol {
  list-style-type: none;
  counter-reset: item;
  margin: 0;
  padding: 0;
}

ol > li {
  display: table;
  counter-increment: item;
  margin-bottom: 0.6em;
}

ol > li:before {
  content: counters(item, ".") ". ";
  display: table-cell;
  padding-right: 0.6em;    
}

li ol > li {
  margin: 0;
}

li ol > li:before {
  content: counters(item, ".") " ";
}
</style>

<ol>
    <li> <a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#introdu%C3%A7%C3%A3o">Introdução</a>
        <ol>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#introdu%C3%A7%C3%A3o">Objetivos</a> </li>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#p%C3%BAblico-alvo">Público alvo</a> </li>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#escopo">Escopo</a> </li>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#defini%C3%A7%C3%B5es">Definições</a></li>
        </ol>
    </li>
    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#gerenciamento">Gerenciamento</a>
        <ol>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#organiza%C3%A7%C3%A3o-responsabilidades-e-intefaces">Organização, responsabilidades e intefaces</a></li>
        </ol>
    </li> 
    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#atividades-de-gco">Atividades de GCO</a>
        <ol>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#identifica%C3%A7%C3%A3o-de-configura%C3%A7%C3%A3o">Identificação de configuração</a></li>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#itens-de-configura%C3%A7%C3%A3o">Itens de configuração</a>
                <ol>
                    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#planejamento-e-elabora%C3%A7%C3%A3o">Planejamento e elaboração</a></li>
                    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#controle-e-acompanhamento">Controle e acompanhamento</a></li>
                    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#comunica%C3%A7%C3%B5es-e-reuni%C3%B5es">Comunicações e reuniões</a></li>
		    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#ambiente-de-desenvolvimento-e-produ%C3%A7%C3%A3o">Ambiente de Desenvolvimento e Produção</a></li>
                </ol>
            </li>
        </ol>
    </li> 
    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#nomenclatura-dos-itens-de-configura%C3%A7%C3%A3o">Nomenclatura dos itens de configuração</a> 
        <ol>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#local-de-armazenamento">Local de armazenamento</a></li>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#gera%C3%A7%C3%A3o-de-baseline">Geração de baseline</a></li>
        </ol>
    </li>
    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#controle-de-mudan%C3%A7as">Controle de Mudanças</a>
        <ol>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#requisitos-de-mudan%C3%A7as">Requisitos de mudanças</a></li>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#avalia%C3%A7%C3%A3o-de-mudan%C3%A7as">Avaliação de mudanças</a> </li>
	    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#aprova%C3%A7%C3%A3o-de-mudan%C3%A7as">Aprovação de mudanças</a> </li>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#implementa%C3%A7%C3%A3o-de-mudan%C3%A7as">Implementação de mudanças</a></li>
        </ol>
    </li>
    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#administra%C3%A7%C3%A3o-de-status-de-estado">Adminstração de status de estado</a> 
        <ol>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#manuten%C3%A7%C3%A3o-do-plano-de-gco">Administração de status de estado</a></li>
            <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#manuten%C3%A7%C3%A3o-do-plano-de-gco">Manutenção de plano de GCO</a> </li>
        </ol>
    </li>
    <li><a href="https://github.com/Corlobin/Pecomp/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#aprova%C3%A7%C3%A3o-formal">Aprovação formal</a> 
    </li>
</ol>


## Introdução

A gerência de configuração surgiu da necessidade de controlar as modificações realizadas nos softwares por meio de métodos e ferramentas, ela tem como objetivo aumentar a produtividade e diminuir os erros cometidos durante a evolução, bem como controlar e notificar as inúmeras correções, extensões e adaptações aplicadas durante todo ciclo de vida de um software, desde a sua fase inicial, onde todo o planejamento é realizado até a sua fase final.

### Objetivos

O propósito deste documento é definir e armazenar todas as atividades de forma a fazer com que haja um controle mais eficaz de todas as mudanças realizadas no decorrer do desenvolvimento do software.

### Público alvo

Este plano será seguido por todo o gerente de configuração, durante o ciclo de vida do software, ele abrangerá todos os dados definidos no projeto, incluindo produtos de trabalho e ferramentas utilizadas para o desenvolvimento.

### Escopo

Este plano deve ser seguido pelo gerente de configuração durante todo o ciclo do processo de desenvolvimento do software e abrangerá todos os dados mais relevantes definidos nos projeto relacionado ao sistema, incluindo todos os produtos de trabalhos definidos conforme os processos de softwares utilizados, as ferramentas que foram utilizadas para o desenvolvimento deste software e os produtos que serão liberados para os clientes.

### Definições

Revisão(subversion): processo pelo qual é definido uma configuração na subversion (ferramenta de controle de versão). Estas revisões devem ser realizadas de acordo com o que foi estabelecido neste plano de gerência de configuração. Sendo esta, uma fase realizada em cada final de um ciclo do processo.

## Gerenciamento

### Organização, responsabilidades e intefaces

Para as atividades de gerência, deverão estar disponíveis:
1. Gerente de Configuração: responsável pela configuração, principal responsável pelas tarefas da gerência de configuração do software;
2. Gerente de Requisitos: atua junto com o gerente de configuração quando as atividades envolverem requisitos definidos para o projeto
3. Gerente de Qualidade: atuará juntamente com o responsável da configuração para acompanhar a análise das requisições de alterações
4. Gerente de Projeto: atuará no sentido de apoiar e acompanhar as atividades de gerência da configuração, bem como verificar e aprovar os artefatos controlados pelo GCO
Demais atuaram como revisores, sendo estes controlados pela gerência de configuração, deste modo, ao encontrar irregularidades ou discordâncias deverão comunicar aos gerentes de projeto e configuração;

## Atividades de GCO

As atividades de controle de configuração compreendem a requisição, avaliação, aprovação e implementação em itens de configuração. Estas atividades vão muito além da implementação de uma configuração de um projeto, ou do controle de versionamento, suas atividades incluem a identificação e estabelecimento de linhas-base (baselines), revisões, aprovações e controle de mudanças; rastreabilidade e divulgação de mudanças; auditorias e revisões do produto de software; gerenciamento de versões (releases) (IEEE, 2005, p.5).   
	Portanto as atividades de um gerente de configuração constituem na ferramenta fundamental do desenvolvimento de software com qualidade. 

### Identificação de configuração

A seguir serão estabelecidas configurações-base para o controle dos artefatos e de suas modificações. Tais configurações estarão em sincronia com os marcos de avaliação do projeto, que são definidas no cronograma do plano de gerência de projeto.

### Itens de configuração

#### Planejamento e elaboração

Item  | Definição | Permissões de acesso
------|-----------|---------------------
PPJ   | Plano de projeto | Todos os envolvidos
PGCO  | Plano de Gerência de Configuração | Todos os envolvidos
PGQA  | Plano de Gerência de Qualidade    | Todos os envolvidos
PGRI  | Plano de Gerência de Riscos       | Todos os envolvidos
PCOM  | Plano de Gerência de Comunicação  | Todos os envolvidos

#### Controle e acompanhamento

Item | Definição | Permissões de acesso
-----|-----------|---------------------
CDP  | Cronograma do Projeto | Todos os envolvidos
RAR  | Relatório de Análise de Riscos | Todos os envolvidos
RAV  | Relatório de avaliação da qualidade  | Todos os envolvidos
ARS  | Análise dos Requisitos do Software  | Analistas
GLO  | Glossário do Projeto | Equipe técnica
SRC  | Arqiuvo do projeto | Analistas e desenvolvedores

#### Comunicações e reuniões

Item | Definição | Permissões de acesso
-----|-----------|---------------------
TGA | Taiga | Todos os envolvidos
SLK | Slack | Todos os envolvidos

#### Ambiente de Desenvolvimento e Produção

    | Descrição
--------|----------
Java | Línguagem de programação do sistema
GitHub| Versionador e controlador de mudanças de código
Travis| Validador de código	
Cucumber| Framework de teste para testes de software 	
Postgre SQL| Banco de Dados, versão 8.4	
NetBeansIDE | IDE de desenvolvimento	
Facelets  | Gerênciador de templates open source
Primefaces  | UI Framework para Java EE


### Nomenclatura dos itens de configuração

Os itens de configuração, com exceção aos itens referentes ao ambiente de desenvolvimento e produção são identificados por rótulos únicos de identificação, conforme a nomenclatura definida a seguir:
1. Documentos: ID - NomeItem
2. Relatórios de avaliação: ID - DataAvaliação-Sequencial
3. Ata de reunião respeita os doc. de avaliação
4. Gravação de Reunião: respeita os formatos de avaliação com palavras chaves que identificam o assunto da reunião;


### Local de armazenamento 

A geração dos códigos dos projetos serão mantidos em uma biblioteca controlada pela gerência de configuração de software, com o auxilio do versionador de código Git e repositório GitHub.com onde todos os códigos e documentos estarão disponíveis de forma online.    
	O caminho definido para o armazenamento dos códigos a serem controlados estarão no computador pessoal de cada usuário, e estes, terão acesso a um repositório no github onde toda modificação a ser realizada poderá ser baixada. Toda modificação realizada no codigo será validada pelo “Travis”. Travis é um framework para validação de código da qual ele compila e verifica se há falhas no código. O repositório esta dividido em dois branches o master e o wiki.   

1. **Master**: source com o código fonte do software;
2. **Wiki**: responsável por armazenar todo o conteúdo explicando o projeto

### Geração de baseline

A baseline deve ser gerada a conclusão de cada ciclo do projeto, ou em marcos pré-estabelecidos no plano de projeto. Caso algum item seja armazenada em algum baseline, deverá ser submetido ao controle de mudanças.

## Controle de Mudanças

A partir da fase de estabelecer uma configuração base, todos os documentos ou códigos que necessitem haver uma mudança deverão ser formalizados a partir de uma descrição definida a seguir.

### Requisitos de mudanças

1. A necessidade de uma correção é detectada;
2. Um pedido de correção é encaminhado ao gerente de projeto via um **pull request**;
3. O gerente de projeto avalia o impacto da alteração através de conhecimento e experiência pessoal e identificando que se trata de uma alteração de até 4 (quatro) pontos, o gerente aceita o pull request para correção sem comunicar o CCC, caso contrário comunica o CCC (Comitê de Controle de Configuração) fazer a análise do impacto da mudança no projeto;
4. Os impactos previstos para a mudança deverão ser documentados utilizando  a rastreabilidade definida, incluindo impactos em outros requisitos, nos produtos e nos planos já confeccionados;
5. O gerente de projeto deverá encaminhar as atividades de correção referentes a requisição a um integrante da equipe de desenvolvimento por meio do Slack;
6. O gerente de projeto aciona o GQA que revise os artefatos alterados;
7. O GQA gerar o Relatório de Avaliação com as não – conformidades encontradas;
8. O gerente de projeto providência a correção das não – conformidades.
9. O gerente de projeto deverá acionar o CCC, que deverá verificar se as correções foram efetivadas adequadamente, conforme as requisições de mudanças indicadas e analisadas;
10. Em caso de aprovação os artefatos corrigidos deverão ser encaminhados ao GCO para que procedam as devidas atividades de controle de configuração;
11. Após uma solicitação do GPR, normalmente ao final dos marcos do projeto, o GCO deverá gerar uma nova versão do artefato utilizando a ferramenta de Controle de Configuração; 
12. Depois da geração de uma versão, o GCO deverá comunicar a todos os integrantes da equipe que a nova versão já foi aprovada e está disponível para leitura por meio do Slack.    

![Exemplo Slack](https://raw.githubusercontent.com/Corlobin/Pecomp/gh-pages/Imagens_Wiki/Exemplo.png)

Caso a mudança seja rejeitada deverá ser retornada ao aplicante informando o motivo de sua rejeição.
Em caso de necessidade de mudança verificada em uma reunião, esta deve ser registrada no registro da reunião.

### Avaliação de mudanças

O controle de mudanças, relacionadas ao controle de versões, estabelece critérios e mecanismos para promoção ou revogação de uma dada versão do software, controle de acesso e controle de sincronização dos itens de configuração (PRESMAN, 2011). A partir disto, as mudanças devem ser avaliadas quanto ao grau de impacto nos produtos entregáveis ao cliente e nos recursos do projeto, tais estes que podem ser recursos financeiros, humanos e ou prazos estabelecidos;
As mudanças não podem impactar negativamente no plano do projeto, de modo a fazer com que o prazo estabelecido seja extrapolado, caso haja, deve haver um consentimento de toda a equipe.

### Aprovação de mudanças

As mudanças deverão ser aprovadas pelo gerente de configuração, cada mudança tem seu apoio especial, tal que:

Tipo | Apoio
-----|-------
Requisitos | apoio da equipe de análise/desenvolvimento
Produto | apoio da equipe técnica
Documentos | apoio da equipe técnica

### Implementação de mudanças

Devem ser respeitadas o fluxo definido na 3.2.1;

## Administração de status de estado

Quando o gerente de configuração for solicitado para realizar alguma revisão e no final desta, deve ser fornecido informações para acompanhamento de uma auditoria pelo dono do projeto ou auditor externo;

## Manutenção do plano de GCO

Este documento deve ser controlado pelo gerente de configuração, de modo que deve ser respeitado os procedimentos aqui descritos;

# Aprovação formal

A aprovação deste documento é realizada juntamente com o plano do projeto vigente.


