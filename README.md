# Painel de Métricas – Programa Goiás em Movimento Municípios (GMM)

Painel em HTML com as métricas do programa **GMM – Conservação de Vias Urbanas**
(Diretoria de Planejamento · Gerência de Controle de Programas Especiais), com os dados separados por ano (2021–2026).

**Ver online:** https://xgabrielfpacheco.github.io/painel-gmm/

## O que o painel mostra

- **Visão geral:** convênios firmados, lotes, valor pago e área executada, com a variação em relação ao ano anterior.
- **Municípios:** conveniados, não conveniados, com prestação de contas e com contrato firmado.
- **Valor pago × contemplado:** percentual do valor contemplado que já foi pago.
- **Ranking de anos** por valor pago.
- **Contemplado vs Pago:** gráfico de linha de 2021 a 2026.
- **Situação das obras:** finalizadas, em execução e a iniciar, além da situação das licitações.
- **Gráficos de barras por ano:** área pavimentada executada, aditivos, convênios e obras finalizadas.
- **Quadro completo por ano**, com busca por métrica.

### Como usar

- Use o menu lateral para escolher **Dashboard** (todos os anos) ou um ano específico.
- Clique em uma barra, no ranking ou no gráfico de linha para filtrar o painel pelo ano.
- Use o campo de busca no topo para filtrar as métricas do quadro completo.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `index.html` | O painel. Arquivo único, sem dependências externas, abre em qualquer navegador. |
| `painel de metricas.xlsx` | Planilha de origem dos dados (aba `RESUMO`, tabela "Relatório resumido anual"). |
| `Resumo geral.xlsx` | Planilha de resumo geral, com a aba `Painel` (versão em Excel do dashboard). |

## Fonte e limitações dos dados

- Os números vêm da aba `RESUMO` de `painel de metricas.xlsx` e estão **gravados dentro do `index.html`**.
  Se a planilha mudar, o painel não se atualiza sozinho: é preciso gerar o HTML novamente.
- Pagamentos atualizados em **05/11/2026**.
- As linhas de **prestação de contas por ano** não são exibidas, porque a planilha tem erros (`#REF!`, `#VALOR!`) nesses campos.
- A **situação das obras** (em execução, a iniciar, licitação) só existe para 2026 na planilha.
- Em alguns anos o valor pago supera o valor contemplado (por exemplo, 2022 e 2026). Na rosca, o anel aparece cheio e o centro mostra o percentual real.
