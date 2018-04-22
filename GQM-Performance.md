### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| **22/04/2018** | 0.1 | Elaboração inicial do documento | Gabriel Ziegler |
| **22/04/2018** | 0.2 | Retocando alguns pontos | Bruno Matias Casas |
| **22/04/2018** | 0.3 | Métrica M.1.1.1 | Gabriel Ziegler |

# GQM (_Goal, Question, Metric_)

## OBJETIVOS ESTRATÉGICOS

1.0 - Melhorar performance do sistema

<p align="justify">
Dado que o sistema proposto deverá alocar turmas para a universidade de brasília(UnB) e por esse fato tem-se uma certa criticidade, deve-se garantir a satisfação do cliente em relação a sua performance. Os objetivos do GQM de performance são:
</p>

|**Analisar**|Performance do sistema SIGS|
|:---:|:---:|
|**Com o propósito de**|Melhorar|
|**Com respeito a**    |Perfomance do sistema|
|**Sobre o ponto de vista do**|Desenvolvedor|
|**No contexto do**   |Projeto SIGS|

------------------------------------

## QUESTÕES
<p align="justify">A questão anuncia a necessidade de se obter informações em uma linguagem natural, podendo-se formular uma ou mais questões para cada categoria de questões; quanto à resposta, deve estar de acordo com o objetivo.
</p>

|**Foco na qualidade**|**Fatores de variação**|
|:---:|:---:|
|**Q.1.1 :** Os tempos de resposta e processamento e as taxas de rendimento atendem aos requisitos? <br/>| - ; <br/> - |
|**Q.1.2 :** As quantidades e tipos de recursos utilizados atendem aos requisitos? <br/>| - ; <br/> - |
|**Q.1.3 :** Os limites máximos do sistema atendem aos requisitos? <br/>| - ; <br/> - |
|**Hipóteses de BASELINE**|**Impactos nas hipóteses de Baseline**|
| | |

***

## MÉTRICAS

<p align="justify">
Essa seção descreve as métricas que serão aplicadas ao projeto como padrão de qualidade.<br/>Para cada métrica será dada uma descrição do que é a métrica, seus respectivos indicadores interpretativos, os resultados esperados para o projeto e as melhorias propostas para reverter quadros desfavoráveis, isto é, possíveis medidas que a equipe deve tomar para obter índices positivos quando estes estiverem comprometidos.
</p>

***

|Métrica|M.1.1.1 - Tempo de resposta|
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ possua boa performance para as funções que oferece |
|**Descrição**|Tempo de duração que o sistema leva desde iniciar um conjunto de tarefas até receber o primeira resposta|
|**Elementos de Medição**|A = tempo de entrada de um comando <br> B = tempo de recepção da primeira resposta <br> X = Resultado|
|**Fórmula**|X = B - A|
|**Escala da Medição**|Racional|
|**Coleta**||
|**Procedimentos**|Executar um comando e coletar os valores de tempo|
|**Análise**|Quanto maior X for, mais tempo está levando o sistema para efetuar um comando, logo menor a performance está sendo|
|**Providências**|Checar a complexidade do comando executado e avaliar se existem providências a serem tomadas para torná-lo mais otimizado|

***

|Métrica|M.1.3.1 - Número máximo de requisições|
|---|---|
|**Objetivo da Medição**|Garantir que o _software_ consiga lidar com o número de requisições que poderá ter sem derrubar o sistema ou perder performance|
|**Descrição**|Número máximo de requisições que podem ser processadas em um intervalo de tempo|
|**Elementos de Medição**|A = Tempo de operação <br> B = Número máximo de requisições processadas <br> X = Resultado|
|**Fórmula**|X = B/A|
|**Escala da Medição**|Racional|
|**Coleta**||
|**Procedimentos**|Executar máximo número de possível de uma requisição em um intervalo de tempo e pegar esse valor máximo|
|**Análise**|Quanto maior X for, maior a capacidade do sistema de processar um grande número de requisições|
|**Providências**|Checar o resultado da medição e se o sistema não possuir boa capacidade para lidar com o número de requisições que deveria lidar, mudar formas com que as requisições são processadas e/ou sistemas utilizados para processá-las.|