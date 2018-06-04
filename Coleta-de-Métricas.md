| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| **27/05/2018** | 0.1 | Criação do Documento | Gabriel Ziegler |
| **03/06/2018** | 0.2 | Adição de tópicos e desenvolvimento Número máximo de requisições |Thiago Ferreira|

## O Processo de Medição
### Número máximo de requisições
Para o processo de coleta do número de requisições que o sistema suporta, utilizou-se da ferramenta de medição, Apache JMeter. O responsável pela tarefa executou diversos testes utilizando a ferramenta.<br> Foram feitos testes, utilizando 10, 100, 500 e 5000 threads para análise de requisições.<br>
A equipe utilizou da ferramente para elaborar um plano de testes, onde, este seria composto por um grupo de threads que seria configurado para a quantidade de threads e o period de ramp-up, assim como a quantidade de loops que seriam executados. Dentro deste thread, foram inseridos os testes de requisição HTTP e um listener de Graph Results, onde estes resultados foram exportados em CSV para análise posterior.<br>
[Clique aqui para visualizar os resultados](https://github.com/Measurement-and-Metrics-2018-1/2017.1-SIGS/wiki/An%C3%A1lise-das-M%C3%A9tricas#performance)
### Utilização de CPU
### Utilização de memória
### Tempo de resposta
