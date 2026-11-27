# Power BI e automação de dados

Construo painéis em Power BI e automatizo o trabalho repetitivo que vem antes deles: baixar arquivos de portais, ler PDFs e XMLs de nota fiscal e consolidar planilhas sem copiar e colar.

## Painéis em Power BI

| [Painel de vendas](https://github.com/luiz-custodio/powerbi-painel-de-vendas) | [Reajustes tarifários de energia](https://github.com/luiz-custodio/powerbi-reajustes-tarifarios) |
|---|---|
| [![Painel de vendas](https://raw.githubusercontent.com/luiz-custodio/powerbi-painel-de-vendas/main/imagens/01-visao-geral-claro.png)](https://github.com/luiz-custodio/powerbi-painel-de-vendas) | [![Reajustes tarifários](https://raw.githubusercontent.com/luiz-custodio/powerbi-reajustes-tarifarios/main/imagens/03-mapa-de-variacoes-escuro.png)](https://github.com/luiz-custodio/powerbi-reajustes-tarifarios) |
| Faturamento, margem e desempenho por vendedor, produto e cidade, a partir de uma planilha Excel, sempre contra o mesmo período do ano anterior. | Tarifas de cada distribuidora comparadas com o reajuste anterior, com histórico desde 2016 e mapa de calor. |

Os dois têm tema claro e escuro no mesmo relatório, trocado por um botão.

## Automação em Python

- **[XML de NF-e para Excel](https://github.com/luiz-custodio/nfe-xml-para-excel).** Lê uma pasta de notas fiscais e gera planilha com notas, itens e resumo por fornecedor, apontando duplicadas, arquivos corrompidos e totais que não fecham.
- **[PDF para planilha](https://github.com/luiz-custodio/pdf-para-planilha).** Extrai fornecedor, CNPJ, datas, total e itens de faturas em PDF com layouts diferentes e confere se o total fecha com os itens.
- **[Robô de portal](https://github.com/luiz-custodio/robo-portal-demo).** Lê uma planilha de clientes, faz login em um portal, baixa o arquivo de cada um e anota "ok" ou "erro" em cada linha; tenta de novo quando o site falha e continua de onde parou.

Todos trazem dados de exemplo sintéticos e testes automatizados.

## Como trabalho

- Antes de fechar, faço uma amostra com dois ou três arquivos seus, para você ver o resultado.
- Entrego com instruções de uso e sete dias de suporte.
- Só automatizo portais com acesso autorizado pelo dono da conta e não contorno captcha.

---

**English.** I build Power BI dashboards and automate the manual work that comes before them: downloading files from web portals, extracting data from PDFs and XML invoices, and consolidating spreadsheets. The repositories above include two Power BI reports (sales and utility tariffs, both with a light/dark theme switch) and three Python tools with synthetic sample data and automated tests.
