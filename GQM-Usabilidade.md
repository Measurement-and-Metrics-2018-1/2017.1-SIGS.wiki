### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| **14/04/2018** | 0.1 | Elaboração do Documento | Carlos Aragon |
| **15/04/2018** | 0.2 | Contextualização das Questões | Carlos Aragon |
| **15/04/2018** | 0.3 | Contextualização das métricas | Gabriel Ziegler |
| **15/04/2018** | 0.4 | Métrica M.1.1.5 | Bruno Matias Casas |
| **22/04/2018** | 0.5 | Métricas M.1.4.1, M.1.5.1 | Gabriel Ziegler |

# GQM (_Goal, Question, Metric_)

## OBJETIVOS ESTRATÉGICOS

1.0 - Usabilidade

<p align="justify">Dado que o sistema proposto deverá abranger as localidades da Universidade de Brasília e seus funcionários deverão utilizar posteriormente. O _software_ em produção será mantido pela equipe do CPD - Centro de Informática da UnB, e existe a necessidade de se assegurar questões a respeito da usabilidade, para que o cliente não tenha problemas com a sua implantação e utilização. Isto é, um produto de software adequado ao contexto do sistema, possui rápida curva de aprendizagem, boa operabilidade, alto grau de proteção de erros, acessibilidade e uma interface agradável ao usuário. Maior foco será na parte de usabilidade. Desta forma, os objetivos do GQM são:</p>

|**Analisar**|Sistema|
|:---:|:---:|
|**Com o propósito de**|Garantir|
|**Com respeito a**    |Usabilidade do _software_|
|**Sobre o ponto de vista do**|desenvolvedor|
|**No contexto do**   |projeto SIGS|

2.0 - Eficiência de desempenho

<p align="justify"></p>

|**Analisar**|Sistema|
|:---:|:---:|
|**Com o propósito de**|Garantir|
|**Com respeito a**    |Eficiêcia de desempenho do _software_|
|**Sobre o ponto de vista do**|desenvolvedor|
|**No contexto do**   |projeto SIGS|
------------------------------------

## QUESTÕES
<p align="justify">A questão anuncia a necessidade de se obter informações em
uma linguagem natural, podendo-se formular uma ou mais questões para
cada categoria de questões; quanto à resposta, deve estar de acordo com
o objetivo.</p>

|**Foco na usabilidade**|**Fatores de variação**|
|:---:|:---:|
|**Q.1.1 :** O usuário percebe que o sistema é adequado para suas necessidades? <br/>| - Os usuários não entenderem o motivo da implantação do sistema; <br/> - O sistema não realizar sua atividade principal de forma orgânica;|
|**Q.1.2 :** O quão fácil é para o usuário aprender a utilizar o sistema? <br/>| - O grau de familiaridade dos usuários com computadores; <br/> - O sistema não realizar sua atividade principal de forma orgânica;|
|**Q.1.3 :** O sistema é de fácil operação e controle? <br/>| - O sistema não realizar suas atividades de forma simples;|
|**Q.1.4 :** O sistema protege o usuário contra erros? <br/>| - O padrão de cores utilizados nos botões de confirmação;|
|**Q.1.5 :** O sistema possui acessibilidade para os diversos tipos de usuários do contexto? <br/>| - O tamanho da fonte utilizada nos textos; <br/> - Linguagem utilizada|
|**Q.1.6 :** A interface é agradável ao usuário? <br/>| - A fonte utilizada nos textos; <br/> - Padrão de cores utilizado no sistema|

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
|**Fórmula**|A= Números de funções descritas corretamente<br>B= Total de função implementadas<br>X=  Proporção de funções está corretamente descrita<br><br>X =  A/B|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência. Periodicidade ou Evento: A cada iteração.|
|**Procedimentos**|Avaliadores selecionados descrevem as funções para a equipe de gerência, assim as descrições são analisadas.|
|**Análise**|Quão mais próximo X estiver de 1 melhor.|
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

|Métrica|M.1.5.1 - Facilidade de Entendimento das atividades do processo |
|---|---|
|**Objetivo da Medição**| Verificar se as descrições das atividades do processo estão compreensíveis aos usuários |
|**Descrição**| Indica se a descrição das atividades permite que o usuário entenda qual a finalidade e/ou a importância da atividade do processo e como executá-la . |
|**Fórmula**| X = EA/n <br> Onde X é a facilidade de entendimento <br> n = número de avaliadores <br> EA = Somatório de A(médias de entendimento de cada avaliador), Onde A = EAtv/m <br> m = número de atividades do processo <br> EAtv = somatório da nota atribuída pelo coordenador para a definição dada pelo avaliador para a i -ésima atividade  |
|**Escala da Medição**| Racional |
|**Coleta**|Responsável: Equipe de gerência(devem ser capaz de identificar todas as atividades do processo que será avaliado ) <br> Avaliador: deve ser capaz de identificar as atividades do processo e registrar ou expressar o que entendeu sobre cada atividade . Periodicidade ou Evento: |
|**Procedimentos**| <br>PASSO 1:<br> peça ao avaliador do processo que descreva, verbalmente ou por escrito, a finalidade e o resultado de cada atividade por ele identificada <br>PASSO 2:<br> atribua uma nota de 0 a 100 para a descrição feita para cada atividade, indicando quão correta está a definição dada pelo avaliador <br>PASSO 3:<br> calcule a média aritmética de cada avaliador utilizando as notas atribuídas no passo 2 <br>PASSO 4:<br> estime a facilidade de entendimento por meio da média das notas atribuídas ao entendimento dos avaliadores, calculada no passo 3 |
|**Análise**| Quão mais próximo X estiver de 100 melhor |
|**Providências**| Caso X seja um valor baixo identifique as atividades que foram menos compreendidas pelos avaliadores analisando as menores notas atribuídas a cada avaliador pela definição dada para as atividades, melhore a descrição destas atividades e aplique a métrica novamente  |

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