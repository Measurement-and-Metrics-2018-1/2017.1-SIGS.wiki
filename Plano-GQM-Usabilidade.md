### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| **14/04/2018** | 1.0 | Elaboração do Documento | Carlos Aragon |
| **14/04/2018** | 1.1 | Justificativa de Métricas |  |
| **15/04/2018** | 1.2 | Contextualização das Questões |  |
| **15/04/2018** | 1.3 | Revisão | |
| **16/04/2018** | 1.4 | Alteração da rastreabilidade GQM |  |

# GQM (_Goal, Question, Metric_)

## OBJETIVOS ESTRATÉGICOS

O.1 - Boa Usabilidade

<p align="justify">Dado que o sistema proposto deverá abranger as localidades da Universidade de Brasília e seus funcionários deverão utilizar posteriormente. O _software_ em produção será mantido pela equipe do CPD - Centro de Informática da UnB, e existe a necessidade de se assegurar questões a respeito da usabilidade, para que o cliente não tenha problemas com a sua implantação e utilização. Isto é, um produto de software adequado ao contexto do sistema, possui rápida curva de aprendizagem, boa operabilidade, alto grau de proteção de erros, acessibilidade e uma interface agradável ao usuário. Maior foco será na parte de usabilidade. Desta forma, os objetivos do GQM são:</p>

|**Analisar**|Sistema|
|:---:|:---:|
|**Com o propósito de**|Garantir|
|**Com respeito a**    |Usabilidade do _software_|
|**Sobre o ponto de vista do**|desenvolvedor|
|**No contexto do**   |projeto SIGS|
------------------------------------

## QUESTÕES
<p align="justify">A questão anuncia a necessidade de se obter informações em
uma linguagem natural, podendo-se formular uma ou mais questões para
cada categoria de questões; quanto à resposta, deve estar de acordo com
o objetivo.</p>
<p align="justify">
O abstraction sheet facilita a comunicação entre a equipe de GQM e a equipe de projeto
durante o processo e a revisão do plano GQM representando uma visão simplificada do plano.</p>

|:---:|:---:|
|**Foco na usabilidade** <br/> **- Q.1.1** O usuário percebe que o sistema é adequado para suas necessidades? <br/>|**Fatores de variação** <br/> - Os usuários não entenderem o motivo da implantação do sistema; <br/> - O sistema não realizar sua atividade principal de forma organica;|

|:---:|:---:|
|**Foco na usabilidade** <br/> **- Q.1.2** O quão fácil é para o usuário aprender a utilizar o sistema? <br/>|**Fatores de variação** <br/> - O grau de familiaridade dos usuários com computadores; <br/> - O sistema não realizar sua atividade principal de forma organica;|

|:---:|:---:|
|**Foco na usabilidade** <br/> **- Q.1.3** O sistema é de fácil operação e controle? <br/>|**Fatores de variação** <br/> - O grau de familiaridade dos usuários com computadores; <br/> - O sistema não realizar suas atividades de forma simples;|

## MÉTRICAS

<p align="justify">Essa seção descreve as métricas que serão aplicadas ao projeto como padrão de qualidade.<br/>Para cada métrica será dada uma descrição do que é a métrica, seus respectivos indicadores interpretativos, os resultados esperados para o projeto e as melhorias propostas para reverter quadros desfavoráveis, isto é, possíveis medidas que a equipe deve tomar para obter índices positivos quando estes estiverem comprometidos.
</p>

![Rastreabilidade GQM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/Grupo---7-GPP-MDS/images/rastreabilidadeGQM2.png)

|Métrica|M.1.1.1 - Cobertura de teste|
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ não contenha erros de lógica ou digitação, assim tendo uma garantia de qualidade.|
|**Descrição**|A cobertura de teste é dada pela proporção entre linhas testadas e a quantidade total de linhas de código. A cobertura de código é importante para acompanhar o andamento dos desenvolvimento dos testes. Testes estes que garantem a qualidade e quantidades mínimas de erros de desenvolvimento.|
|**Fórmula**|Cobertura = Linhas testadas / Linhas totais|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência.<br/> Periodicidade ou Evento: A cada iteração.<br/>Ferramenta: _**SimpleCov**_|
|**Procedimentos**| Será feito o uso da ferramenta no último _commit_ para obter os dados. Será mantido junto com as outras métricas em uma tabela para acompanhar o software.|
|**Análise**| Primeira _release_:<br/> “Dentro do esperado” dado por CoberturaTeste > 30%<br/>“Fora do planejado” dado por CoberturaTeste < 30% <br/> Segunda _release_: <br/> “Dentro do esperado” dado por CoberturaTeste > 90%<br/>“Fora do planejado” dado por CoberturaTeste < 90%|
|**Providências**| Caso a métrica esteja abaixo do esperado na primeira _release_, em qualquer uma das iterações que envolvam desenvolvimento, a equipe de gerência deve ser alertada e a coach (Monitora) deve ser procurada em caso de dificuldades.<br/> Caso a métrica esteja abaixo do esperado na segunda _release_, na primeira semana a equipe de desenvolvimento deve ser alertada apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência deve interferir, participando do desenvolvimento de testes.|


## INDICADORES
---------------------------------
|Indicador|I.1 - Turbulência |
|---|---|
|**Objetivo**| Verificar partes de código que necessitam de refatoração.|
|**Descrição**| A relação de _Churn_ e Complexidade nos apresenta os arquivos que estão gerando mais dificuldades para o projeto e para os desenvolvedores.|
|**Fórmula**|_Churn_ x Complexidade|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência.<br/> Periodicidade ou Evento: A cada iteração. <br/>Ferramenta: _**Rubycritic*_|
|**Procedimentos**| Será feito o uso da ferramenta no último _commit_ para obter os dados. Será apresentado um relatório de todos os problemas de segurança encontrados pela ferramenta.|
|**Análise e indicadores**| A ferramenta oferece um gráfico, e a partir da análise dessa figura, utiliza-se as seguintes diretrizes:<br/><br/>**Superior direito** - Classes com alta complexidade e alto _churn_. Essas são boas prioridades para a refatoração pois seus problemas de manutenção estão afetando os desenvolvedores em uma base regular.<br/>**Superior esquerdo** - Classes com alta complexidade e baixo _churn_. Possui menor prioridade de refatoração, porém possui código com necessidade de depuração.<br/>**Inferior esquerdo** - Classes com baixo _churn_ e baixa complexidade. O melhor tipo de resultado a ter. A maior parte do código deve estar neste quadrante.<br/>**Inferior direito** - Classes com baixa complexidade e alto _churn_. Pode ser justificada por refatorações constantes, não há muito o que refatorar neste caso. |
|**Providências**| Refatoração do código.|
