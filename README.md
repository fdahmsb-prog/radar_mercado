# Radar de Mercados

Sistema interativo de análise de ações da B3, criptomoedas, Ibovespa, dólar e euro, com:

- **Análise**: gráfico de velas, médias móveis (MM20/50/200, MME 9/21), Bollinger, IFR, MACD, Estocástico, Fibonacci, pivôs, suportes e resistências, ADX, ATR e padrões de candle.
- **Ativos**: ações da B3 por setor e segmento, criptomoedas por categoria, índices e câmbio.
- **Comparar**: desempenho em base 100 e correlação entre ativos.
- **Simular aportes**: aportes mensais em um ativo ao longo do histórico.
- **Investir**: opções de investimento, indicação por objetivo e simulador comparativo de renda fixa e variável.
- **Informativos** e **Biblioteca**: links de notícias, fontes oficiais, livros, artigos e vídeos.

## Fontes de dados

| Ativo | Fonte | Observação |
|---|---|---|
| Criptomoedas | API pública da Binance | sem cadastro |
| Ações da B3 | brapi.dev | PETR4, VALE3, ITUB4 e MGLU3 sem token; demais e Ibovespa exigem token gratuito |
| Dólar e euro | AwesomeAPI | sem cadastro, até 360 dias |

O token da brapi é colado no próprio site (Análise → Fontes de dados) e fica salvo só no navegador. **Não coloque o token no código.**

## Publicação

Site estático de um único arquivo (`index.html`), sem build.
No Vercel: Add New → Project → importar este repositório → Framework Preset **Other** → Deploy.

Ferramenta educacional. Nada aqui é recomendação de investimento.
