### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| **14/04/2018** | 0.1 | Elaboração do Documento | Carlos Aragon |
| **15/04/2018** | 0.2 | Contextualização das Questões | Carlos Aragon |
| **15/04/2018** | 0.3 | Contextualização das métricas | Gabriel Ziegler |
| **15/04/2018** | 0.4 | Métrica M.1.1.5 | Bruno Matias Casas |
| **22/04/2018** | 0.5 | Métricas M.1.4.1, M.1.5.1 | Gabriel Ziegler |
| **22/04/2018** | 0.6 | Métricas M.1.2.1, M.1.6.1 e Ajeitar objetivo 1 | Bruno Matias Casas |
| **22/04/2018** | 0.7 | Hipóteses e impactos de Baseline | Bruno Matias Casas |


# GQM (_Goal, Question, Metric_)

## OBJETIVOS ESTRATÉGICOS

1.0 - Melhorar Usabilidade

<p align="justify">Dado que o sistema proposto deverá alocar turmas para a universidade de brasília(UnB) e por esse fato tem-se uma certa criticidade, deve-se garantir a satisfação do cliente em relação a sua interface. O software será mantido pela equipe do CPD - Centro de Informática da UnB, e existe a necessidade de se assegurar questões a respeito da usabilidade, para que o cliente não tenha problemas com a sua utilização. Isto é, uma interface adequada ao contexto do sistema, possui rápida curva de aprendizagem, boa operabilidade, alto grau de proteção de erros, acessibilidade e uma interface agradável ao usuário. Os objetivos do GQM são:</p>

|**Analisar**|Interface do sistema SIGS|
|:---:|:---:|
|**Com o propósito de**|Melhorar|
|**Com respeito a**    |Usabilidade da interface|
|**Sobre o ponto de vista do**|Coordenador|
|**No contexto do**   |Projeto SIGS|

------------------------------------

## QUESTÕES
<p align="justify">A questão anuncia a necessidade de se obter informações em
uma linguagem natural, podendo-se formular uma ou mais questões para
cada categoria de questões; quanto à resposta, deve estar de acordo com
o objetivo.</p>

|**Foco na qualidade**|**Fatores de variação**|
|:---:|:---:|
|**Q.1.1 :** O usuário percebe que o sistema é adequado para suas necessidades? <br/>| - Os usuários não entenderem o motivo da implantação do sistema; <br/> - O sistema não realizar sua atividade principal de forma orgânica;|
|**Q.1.2 :** O quão fácil é para o usuário aprender a utilizar o sistema? <br/>| - O grau de familiaridade dos usuários com computadores; <br/> - O sistema não realizar sua atividade principal de forma orgânica;|
|**Q.1.3 :** O sistema é de fácil operação e controle? <br/>| - O sistema não realizar suas atividades de forma simples;|
|**Q.1.4 :** O sistema protege o usuário contra erros? <br/>| - O padrão de cores utilizados nos botões de confirmação;|
|**Q.1.5 :** O sistema possui acessibilidade para os diversos tipos de usuários do contexto? <br/>| - O tamanho da fonte utilizada nos textos; <br/> - Linguagem utilizada|
|**Q.1.6 :** A interface é agradável ao usuário? <br/>| - A fonte utilizada nos textos; <br/> - Padrão de cores utilizado no sistema|
|**Hipóteses de BASELINE**|**Impactos nas hipóteses de Baseline**|
| - Proporção de funções descritas de forma compreensível na documentação do produto próximo de 0.5<br>- Proporção de funções implementadas com capacidade de demonstração próximo de 0.7<br>- Proporção de funções que estão corretamente descritas na documentação do usuário e / ou na facilidade de ajuda próximo de 0.5<br>- Proporção de itens de entrada checados para a validação dos dados próximo de 0.6<br>- Proporção de funções acessíveis à pessoas com algum tipo de deficiência próximo de 0.1<br>- Proporção de elementos da interface do usuário que podem ser personalizados na aparência próximo de 0.7 | - Usabilidade Mediana |

***

## MÉTRICAS

<p align="justify">
Essa seção descreve as métricas que serão aplicadas ao projeto como padrão de qualidade.<br/>Para cada métrica será dada uma descrição do que é a métrica, seus respectivos indicadores interpretativos, os resultados esperados para o projeto e as melhorias propostas para reverter quadros desfavoráveis, isto é, possíveis medidas que a equipe deve tomar para obter índices positivos quando estes estiverem comprometidos.
</p>

***

|Métrica|M.1.1.1 - Integralidade da descrição|
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ seja adequado às necessidades dos usuários|
|**Descrição**|Grau com o qual as funções (ou tipos de função) são descritas de forma compreensível na documentação do produto|
|**Elementos de Medição**|A = Numero funções (ou tipos de função) descritas de forma compreensível <br> B = Número total de funções (ou tipos de função) <br> X = Resultado|
|**Fórmula**|X = A/B|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência <br> Periodicidade ou Evento: A cada iteração|
|**Procedimentos**|Avaliadores relatam o número de funções que são descritas de forma compreensível na documentação, assim os resultados serão analisados|
|**Análise**|Quanto mais próximo X está de 1.0, melhor o resultado.|
|**Providências**|Caso X seja um valor baixo(abaixo de 0.7), deve-se tomar providências para tornar-lo mais alto e depois executar a medição novamente.|

***

|Métrica|M.1.1.2 - Capacidade de demonstração|
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ seja adequado às necessidades dos usuários|
|**Descrição**|Grau de funções que precisam de demonstração possuem tal capacidade|
|**Elementos de Medição**|A = Número de funções implementadas com capacidade de demosntração <br> B = Número total de funções que necessitam de capacidade de demonstração <br> X = Resultado|
|**Fórmula**|X = A/B|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência <br> Periodicidade ou Evento: A cada iteração|
|**Procedimentos**|Avaliadores relatam o número de funções que possem demonstração, assim os resultados serão analisados|
|**Análise**|Quanto mais próximo X está de 1.0, melhor o resultado.|
|**Providências**|Caso X seja um valor baixo(abaixo de 0.7), deve-se tomar providências para tornar-lo mais alto e depois executar a medição novamente.|


***

|Métrica|M.1.2.1 - Completude da documentação do usuário e / ou facilitação de ajuda |
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ tenha uma curva baixa de aprendizagem para seu uso|
|**Descrição**|Qual a proporção de funções que estão corretamente descritas na documentação do usuário e / ou na facilidade de ajuda?|
|**Elementos de Medição**|A= Números de funções descritas corretamente<br>B= Total de função implementadas<br>X=  Proporção de funções está corretamente descrita|
|**Fórmula**|X = A/B|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência. Periodicidade ou Evento: A cada iteração.|
|**Procedimentos**|Avaliadores selecionados descrevem as funções para a equipe de gerência, assim as descrições são analisadas.|
|**Análise**|Quanto mais próximo X estiver de 1.0 melhor.|
|**Providências**|Caso X seja um valor baixo, identifique as funções que foram menos compreendidas pelos avaliadores analisando suas descrições, melhore a descrição destas funções e aplique a métrica novamente.|

***

|Métrica|M.1.3.1 - Operabilidade do sistema|
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ tenha boa operabilidade|
|**Descrição**|Grau com o qual o sistema possui atributos que o fazem mais fácil de operar e controlar|
|**Fórmula**||
|**Escala da Medição**||
|**Coleta**||
|**Procedimentos**||
|**Análise**||
|**Providências**||

***

|Métrica|M.1.4.1 - Proteção contra erros|
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ tenha boa proteção contra possíveis erros gerados pelo usuário|
|**Descrição**|Grau com o qual o sistema protege o usuário de produzir erros|
|**Elementos de Medição**|A = Número de itens de entrada checados para a validação dos dados <br> B = Número de itens de entrada que necessitam de checagem para a validação de dados <br> X = Resultado|
|**Fórmula**|X = A/B|
|**Escala da Medição**|Racional|
|**Procedimentos**| Checar quantos campos precisam de validação em formulários (seja por regra de negócio ou por questões de implementação) e checar quantos estão sendo validados|
|**Análise**|Quanto mais próximo X está de 1.0, melhor o resultado.|
|**Providências**|Caso X seja um valor baixo(abaixo de 0.7), deve-se tomar providências para tornar-lo mais alto e depois executar a medição novamente.|

***

|Métrica|M.1.5.1 - Medição de acessibilidade|
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ possa ser utilizado pelo maior número de pessoas com características  e capacidades diferentes para atingir um objetivo em um contexto de uso específico|
|**Descrição**|Grau com o qual o sistema é acessível a diferentes usuários com diferentes características e capacidades.|
|**Elementos de Medição**|A = Número de funções acessíveis à pessoas com algum tipo de deficiência <br> B = Número total de funções implementadas <br> X = Resultado|
|**Fórmula**|X = A/B|
|**Escala da Medição**|Racional|
|**Procedimentos**|Checar proporção de funções que são acessíveis às pessoas com algum nível de deficiência|
|**Análise**|Quanto mais próximo X está de 1.0, melhor o resultado.|
|**Providências**|Caso X seja um valor baixo(abaixo de 0.7), deve-se tomar providências para tornar o sistema mais acessível e depois executar a medição novamente.|

***

|Métrica|M.1.6.1 - Personalização da aparência da interface do usuário|
|---|---|
|**Objetivo da Medição**|Garantir um grau em que a interface do usuário permite interação agradável e satisfatória para o usuário.|
|**Descrição**|Qual a proporção de elementos da interface do usuário que podem ser personalizados na aparência.|
|**Elementos de Medição**|A = Número de tipos de elementos de interface que podem ser personalizados.<br>B = Número total de tipos de elementos de interface<br>X=  Proporção de elementos da interface do usuário que podem ser personalizados|
|**Fórmula**|X = A/B|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência. Periodicidade ou Evento: A cada iteração.|
|**Procedimentos**|Avaliadores selecionados citam elementos da interface do usuário que podem ser personalizados na aparência para a equipe de gerência, assim os elementos são analisados.|
|**Análise**|Quanto mais próximo X estiver de 1.0 pior.|
|**Providências**|Caso X seja um valor alto há a necessidade de personalização da aparência da interface do usuário. Identifique os elementos escolhidos pelos avaliadores analisando-os, melhore-os e aplique a métrica novamente.|