| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| **27/05/2018** | 0.1 | Criação do Documento | Gabriel Ziegler |
| **01/06/2018** | 0.2 | Elaboração da estrutura do artefato | Gabriel Ziegler |
| **02/06/2018** | 0.3 | Adição dos gráficos do teste de estresse com 50, 500 e 2500 requisições| Gabriel Ziegler |
| **03/06/2018** | 0.4 | Análise dos resultados das medições do teste de estresse| Gabriel Ziegler |
| **22/06/2018** | 0.5 | Linking Smartmeter to tools, linking coleta |

# Performance

As medições apresentadas a seguir seguem os planejamentos levantados no [GQM de Performance](GQM-Performance).

## Ferramenta utilizada para a coleta
<img src=https://jmeter.apache.org/images/jmeter.png><br>
[Apache JMeter](http://jmeter.apache.org/download_jmeter.cgi?Preferred=ftp%3A%2F%2Fapache.mirrors.tds.net%2Fpub%2Fapache.org%2F)<br>
[SmartMeter](https://www.smartmeter.io)
## A Coleta
Para uma análise mais aprofundada do processo de coleta das métricas de performance, [clique aqui](https://github.com/Measurement-and-Metrics-2018-1/2017.1-SIGS/wiki/Coleta-de-M%C3%A9tricas)
## Análise dos resultados

A análise dos resultados foi feita utilizando de ferramentas como [Jupyter](http://jupyter.org/) e [Plotly](https://plot.ly/) como recursos de visualização de dados em cima das métricas geradas com as [ferramentas de medição](Ferramentas-Performance).

Um gráfico apresentado foi o de latência por requisições executadas pela ferramenta de teste.

### Gráfico com 50 requisições

<div>
    <a href="https://plot.ly/~GabrielZiegler/16/?share_key=bIqaV50RJZdyGa5HilXGpX" target="_blank" title="request-test-50" style="display: block; text-align: center;"><img src="https://plot.ly/~GabrielZiegler/16.png?share_key=bIqaV50RJZdyGa5HilXGpX" alt="request-test-50" style="max-width: 100%;width: 600px;"  width="600" onerror="this.onerror=null;this.src='https://plot.ly/404.png';" /></a>
</div>

#### Análise

Comportamento do sistema homogêneo entre duas faixas predominantes de latência. Mínimos casa dos 200. Máximas entre 350 e 400 de latência. Comportamento OK.

### Gráfico com 500 requisições

<div>
    <a href="https://plot.ly/~GabrielZiegler/18/?share_key=caNmnCX7sHZSszz6PnIi0O" target="_blank" title="request-test-500" style="display: block; text-align: center;"><img src="https://plot.ly/~GabrielZiegler/18.png?share_key=caNmnCX7sHZSszz6PnIi0O" alt="request-test-500" style="max-width: 100%;width: 600px;"  width="600" onerror="this.onerror=null;this.src='https://plot.ly/404.png';" /></a>
</div>

#### Análise

Comportamento do sistema com mais divergências. Mínimos entre 200 e 250, com alguns *outliers* ultrapassando 250. Máximas entre 350 e 450 de latência. Comportamento já com algumas discrepâncias.

### Gráfico com 2500 requisições

<div>
    <a href="https://plot.ly/~GabrielZiegler/14/?share_key=eCMfwno2qfC8fhvZuXBMVc" target="_blank" title="request-test-2500" style="display: block; text-align: center;"><img src="https://plot.ly/~GabrielZiegler/14.png?share_key=eCMfwno2qfC8fhvZuXBMVc" alt="request-test-2500" style="max-width: 100%;width: 600px;"  width="600" onerror="this.onerror=null;this.src='https://plot.ly/404.png';" /></a>
</div>

#### Análise

Comportamento equilibrado em duas faixas predominantes. Mínimos aproximadamente em 200, com alguns *outliers* ultrapassando 250. Máximas entre 350 e 450 de latência com alguns *outliers* ultrapassando 500 e um ponto perto de 1000 de latência. O sistema mostrou-se mais vulnerável nesse teste, onde o *estresse* gerado ao sistema foi maior.

## Providências a serem tomadas