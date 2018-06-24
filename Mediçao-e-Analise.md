## Equipe de Medição e Análise

| Nome |  Disciplina  |  Github  |  
|---|:---:|---|
|Gabriel Gomes Ziegler|gabrielziegler3@gmail.com|[@gabrielziegler3](https://github.com/gabrielziegler3)|
|Thiago Ferreira|thiagoiferreira@outlook.com|[@TPFChaos](https://github.com/TPFChaos)|
|Bruno Matias Casas |brunomatiascasas@hotmail.com|[@Matias0422](https://github.com/Matias0422)|  
|Carlos Enrique Rodrigues Aragon|carlosaragon3@hotmail.com|[@carlosaragon](https://github.com/carlosaragon)| 
|Francisco Wallacy Coutinho Braz|z.wallacy@gmail.com|[@wallacybraz](https://github.com/wallacybraz)|

### Atividades Realizadas

* [Cronograma](Cronograma)
* [Processo de medição](Processo-de-medição)
* [GQM - Usabilidade](GQM-Usabilidade)
* [Ferramentas - Usabilidade](Ferramentas-Usabilidade)
* [GQM - Performance](GQM-Performance)
* [Ferramentas - Performance](Ferramentas-Performance)
* [Coletando as Métricas](Coleta-de-Métricas)
* [Análise das Métricas](Análise-das-Métricas)
* [Relatos de Experiências](Relatos-Experiencia)
* [Conclusão das Medições](Conclusao-Medicoes)
# 1. Introdução
<p align="justify">
O SIGS é um projeto de um website para UnB (Universidade de Brasília). O projeto tem como finalidade facilitar e automatizar o processo de alocação de salas da universidade pelos funcionários da prefeitura, coordenadores e demais interessados.</p>
<p align='justify'>Este sistema é desenvolvido por graduandos da Universidade de Brasília, do curso de Bacharelado em Engenharia de Software. O projeto é a consolidação de ideias de professores, coordenadores, decanos e da comunidade acadêmica visando o desenvolvimento das áreas envolvidas.</p>
<p align='justify'> A escolha deste projeto como objeto de análise para o trabalho de medição se justifica quando vamos mais a fundo no que o sistema se propõe. O SIGS tem a pretensão de   inovar e automatizar o processo de alocação de salas dentro da Universidade de Brasília .  O grupo acredita que para que sua implantação seja justificada e tenha sucesso deve-se garantir alguns quesitos em relação ao funcionamento do mesmo.</p>
<p align='justify'>Os pontos vistos como críticos pelo grupo são a usabilidade e a performance. </p><p align='justify'>A usabilidade justificados pela necessidade de o sistema ser amigável a pessoas com diferentes aptidões e familiaridade com softwares .</p>
<p align='justify'>A performance se justifica pela necessidade de que dado o contexto as atividades realizadas pelo software devem ser mais rápidas e eficientes do que a forma como eram executadas antes de sua utilização.</p>

# 2. Referencial Teórico
<p align='justify'>
Com o propósito de estabelecer a base teórica em que esse trabalho será construído buscamos nos questionar sobre alguns pontos como: Quais as etapas de um processo de medição?Como definir o que será medido?</p>
<p align='justify'>Na busca das respostas desses questionamentos, durante o decorrer deste trabalho, o grupo se baseou nos seguintes referenciais.</p>

## Goal Question Metric (GQM):
<p align='justify'>
Uma abordagem top-down que foi primordialmente concebido por Victor Basili e Weiss. Tem sua orientação baseada em definir objetivos que guiam o processo de derivar métricas de software a partir de perguntas.</p>

![GQM](images/gqm_image.png)

É composto por 3 níveis, conceitual(objetivo), operacional(questão), quantitativo(métrica). Primeiramente para o nível conceitual são definidos os objetivos da organização, ou seja, as metas a serem atingidas pelo programa de medição. Para o objetivo é especificado o propósito da medição, objeto a ser medido, foco e o ponto de vista ao qual a medição será obtida. Já o nível operacional é definido um conjunto de perguntas que são elaboradas com relação a cada objetivo identificado no nível anterior. Por ultimo o nível quantitativo, um conjunto de métricas (objetivas e subjetivas) é estabelecido, de maneira a atender a cada pergunta elaborada no nível anterior.
 
## ISO/IEC 25023:2016:
<p align='justify'>
A norma que define medidas de qualidade para avaliar quantitativamente a qualidade do sistema e do software em termos de características e subcaracterísticas definidas na ISO / IEC 25010. Que consiste em:</p>
<p align='justify'>- Um conjunto básico de medidas de qualidade para cada característica e subcaracterística apresentada na ISO / ISEC 25010;</p>
<p align='justify'>- Uma explicação de como aplicar medidas de qualidade de produtos e sistemas de software.</p>
<p align='justify'>Porém não atribui faixas de valores das medidas a níveis nominais ou a graus de conformidade, porque esses valores são definidos com base na natureza do sistema, produto ou parte do produto e, dependendo de fatores como categoria do software, nível de integridade e necessidades dos usuários. Alguns atributos podem ter um intervalo desejável de valores, o que não depende de necessidades específicas do usuário, mas depende de fatores genéricos; por exemplo, fatores cognitivos humanos. Visto que as medidas de qualidade propostas destinam-se principalmente a ser usadas para garantia de qualidade e melhoria de produtos de sistema e software durante ou após o processo de ciclo de vida de desenvolvimento.
</p>