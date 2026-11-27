<div align="center">

# Luiz Custodio

**Power BI · Automação de Excel · Integração de APIs · Python**

Transformo rotinas manuais de dados em processos que rodam sozinhos e terminam em um painel confiável.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-003E7C?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![APIs REST e SOAP](https://img.shields.io/badge/APIs-REST%20e%20SOAP-2FA37A?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-45BA4B?style=flat-square&logo=playwright&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

</div>

## Painéis em Power BI

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/luiz-custodio/powerbi-painel-de-vendas"><img src="https://raw.githubusercontent.com/luiz-custodio/powerbi-painel-de-vendas/main/imagens/01-visao-geral-claro.png" alt="Painel de vendas"></a>
<br><b><a href="https://github.com/luiz-custodio/powerbi-painel-de-vendas">Painel de vendas</a></b><br>
Faturamento, margem e desempenho por vendedor, produto e cidade a partir de uma planilha Excel, sempre contra o mesmo período do ano anterior.
</td>
<td width="50%" valign="top">
<a href="https://github.com/luiz-custodio/powerbi-reajustes-tarifarios"><img src="https://raw.githubusercontent.com/luiz-custodio/powerbi-reajustes-tarifarios/main/imagens/03-mapa-de-variacoes-escuro.png" alt="Reajustes tarifários de energia"></a>
<br><b><a href="https://github.com/luiz-custodio/powerbi-reajustes-tarifarios">Reajustes tarifários de energia</a></b><br>
Tarifas de cada distribuidora comparadas com o reajuste anterior, com histórico desde 2016 e mapa de calor.
</td>
</tr>
</table>

Os dois têm tema claro e escuro no mesmo relatório, trocado por um botão.

## Automação de Excel

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/luiz-custodio/macro-excel-para-python"><img src="https://raw.githubusercontent.com/luiz-custodio/macro-excel-para-python/main/docs/capa.png" alt="Macro de Excel refeita em Python"></a>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/luiz-custodio/macro-excel-para-python">Macro de Excel refeita em Python</a></b><br><br>
Uma macro gerava um extrato por vendedor com o Excel aberto. O programa grava os mesmos arquivos, com a mesma formatação e o mesmo gráfico, sem abrir o Excel: 0,8 s contra 10,3 s na mesma máquina.<br><br>
O resultado é conferido com o próprio Excel: 14.872 células comparadas, nenhuma divergência.
</td>
</tr>
</table>

## Integração de APIs

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/luiz-custodio/ccee-client"><img src="https://raw.githubusercontent.com/luiz-custodio/ccee-client/main/docs/terminal.png" alt="Cliente Python para a Plataforma de Integração da CCEE"></a>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/luiz-custodio/ccee-client">Cliente Python para a Plataforma de Integração da CCEE</a></b><br><br>
Biblioteca e linha de comando para os web services SOAP do mercado de energia: autenticação com certificado digital, paginação, novas tentativas com espera progressiva e erros com código e identificador da transação.<br><br>
31 testes automatizados, que rodam sem rede e sem credenciais.
</td>
</tr>
</table>

## Automação em Python

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/luiz-custodio/robo-portal-demo"><img src="https://raw.githubusercontent.com/luiz-custodio/robo-portal-demo/main/docs/previa.png" alt="Robô de portal"></a>
<br><b><a href="https://github.com/luiz-custodio/robo-portal-demo">Robô de portal</a></b><br>
Lê uma planilha de clientes, faz login, baixa o arquivo de cada um e anota "ok" ou "erro" em cada linha. Continua de onde parou.
</td>
<td width="33%" valign="top">
<a href="https://github.com/luiz-custodio/pdf-para-planilha"><img src="https://raw.githubusercontent.com/luiz-custodio/pdf-para-planilha/main/docs/previa.png" alt="PDF para planilha"></a>
<br><b><a href="https://github.com/luiz-custodio/pdf-para-planilha">PDF para planilha</a></b><br>
Extrai fornecedor, CNPJ, datas, total e itens de faturas em layouts diferentes e confere se o total fecha.
</td>
<td width="33%" valign="top">
<a href="https://github.com/luiz-custodio/nfe-xml-para-excel"><img src="https://raw.githubusercontent.com/luiz-custodio/nfe-xml-para-excel/main/docs/previa.png" alt="XML de NF-e para Excel"></a>
<br><b><a href="https://github.com/luiz-custodio/nfe-xml-para-excel">XML de NF-e para Excel</a></b><br>
Lê uma pasta de notas fiscais e gera a planilha com notas, itens e resumo, apontando duplicadas e totais que não fecham.
</td>
</tr>
</table>

## Como trabalho

- Antes de fechar, faço uma amostra com dois ou três arquivos seus, para você ver o resultado.
- Entrego com instruções de uso e sete dias de suporte.
- Só automatizo portais e APIs com acesso autorizado pelo dono da conta, e não contorno captcha.

---

<sub><b>English.</b> I build Power BI dashboards, integrate REST and SOAP APIs, and automate the manual data work in between: downloading files from web portals, extracting data from PDFs and XML invoices, and consolidating spreadsheets. The repositories above include two Power BI reports, an Excel macro rewritten in Python and checked cell by cell against Excel, a Python client for a certificate-authenticated SOAP platform, and three automation tools, all with automated tests or synthetic sample data.</sub>
