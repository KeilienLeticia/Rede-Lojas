# Painel Comercial · Rede de Lojas de Eletrônicos

Dashboard de vendas em **Power BI** para uma rede de 12 lojas de eletrônicos em 11 UFs, cobrindo 2024 e 2025.
Ele responde três perguntas de gestão:

1. **Quanto vendemos e com que margem?** Faturamento, lucro, quantidade de vendas e ticket médio, comparados com o ano anterior.
2. **Estamos batendo a meta?** Quanto falta em reais e em dias de venda, e quantos meses e quantas lojas bateram a meta.
3. **Onde está o problema?** Um mapa por UF, o desempenho por região e o ranking das lojas pela % da meta.

> Dados fictícios, de uma base de aula usada para fins didáticos.

![Painel desktop](img/painel-desktop.jpg)

## Destaques

| Indicador | 2024 | 2025 | Variação |
|---|---|---|---|
| Faturamento | R$ 12,0 mi | R$ 13,6 mi | **+12,6%** |
| Lucro | R$ 2,9 mi | R$ 3,3 mi | **+14,1%** |
| % da meta | 99,0% | 96,9% | **−2,1 p.p.** |

**Principais insights**

- O faturamento cresceu dois dígitos, mas a meta cresceu mais. Em 2025 a rede ficou a **R$ 436,7 mil** da meta, o equivalente a cerca de 12 dias de venda.
- O ticket médio ficou estável (−0,2%). O crescimento veio do **volume**: +12,9% em quantidade de vendas.
- Metade da rede (6 de 12 lojas) bateu a meta em 2025. **Copacabana (RJ)**, com 75,1%, e **Beira-Mar (SC)**, com 84,3%, puxam o resultado para baixo. Já **Aldeota (CE)**, com 110,9%, e **Adrianópolis (AM)**, com 109,0%, lideram.
- Nordeste (100,3%) e Norte (109,0%) superaram a meta. Sudeste (95,3%) e Sul (93,3%) concentram o gap.

![Painel filtrado em 2025](img/painel-desktop-2025.jpg)

## Layout para celular

O painel tem um layout próprio para celular, com cartões em grade 2x2 e visuais redesenhados para tela estreita.

![Painel no celular](img/painel-celular.jpg)

## Modelo de dados

Modelo estrela, com relacionamentos 1:N de direção única:

```
            dCalendario (tabela de datas)
              │  Data
     ┌────────┴────────┐
  fVendas            fMetas
     │  ID Loja        │  ID Loja
     ├──────── dLojas ─┘
     │  ID Produto
  dProdutos
```

| Tabela | Tipo | Conteúdo |
|---|---|---|
| `fVendas` | Fato | Uma linha por venda: data, loja, produto, quantidade, valor e custo |
| `fMetas` | Fato | Meta mensal por loja |
| `dLojas` | Dimensão | Loja, cidade, UF e região |
| `dProdutos` | Dimensão | Produto e categoria |
| `dCalendario` | Dimensão | Calendário 2024–2025 gerado em **Python** (pandas), marcado como tabela de datas, com colunas de semestre, trimestre, mês e dia da semana |
| `_Medidas` | Medidas | Tabela só para medidas, organizadas em pastas |

## Medidas DAX

As medidas estão organizadas em pastas dentro da tabela `_Medidas`:

- **1. Vendas:** `Faturamento`, `Custo`, `Lucro`, `Margem %`, `Qtd Vendas`, `Ticket Médio`
- **2. Metas:** `Meta`, `% Meta`
- **3. Ano Anterior:** `Faturamento AA`, `Lucro AA`, `Qtd Vendas AA` e `Ticket Médio AA` (com `SAMEPERIODLASTYEAR`), além das respectivas `Var %`
- **4. Visuais HTML:** medidas que geram o HTML/SVG dos cartões, do anel de meta e do mapa de regiões

```dax
Faturamento = SUM ( fVendas[Valor Venda] )
Margem %    = DIVIDE ( [Lucro], [Faturamento] )
% Meta      = DIVIDE ( [Faturamento], [Meta] )

Faturamento AA =
CALCULATE ( [Faturamento], SAMEPERIODLASTYEAR ( dCalendario[Data] ) )
```

### Visuais em HTML dentro do DAX

Os cartões, o anel de meta e o mapa por UF não são visuais nativos. São **medidas DAX que montam HTML e SVG**, exibidos com o visual *HTML Content*. Isso permite:

- formatação de números no padrão brasileiro (`R$ 13,6 mi`, `R$ 600 mil`);
- selos de variação ▲/▼ que só aparecem quando há um único ano no filtro;
- um anel de progresso em SVG, com o arco do que falta e a marca de 100%;
- um mapa do Brasil em *tile map* (uma célula por UF), colorido pela faixa de atingimento da meta;
- layout responsivo com `vh`/`vw` e *media queries*, sem JavaScript e sem depender da internet.

## Como abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop) e um Python com `pandas` configurado em *Opções → Script do Python*.
2. Clone o repositório e abra `Vendas lojas.pbip`.
3. Em *Transformar dados*, ajuste o caminho do arquivo `Base_Vendas_Rede_Lojas.xlsx` nas consultas `fVendas`, `fMetas`, `dLojas` e `dProdutos`.
4. Clique em **Atualizar**.

O projeto está no formato **PBIP** (Power BI Project): o modelo fica em TMDL e o relatório em JSON. Isso deixa medidas, relacionamentos e layout legíveis e versionáveis no Git.

## Tecnologias

Power BI Desktop (PBIP/TMDL/PBIR) · DAX · Power Query (M) · Python (pandas) · HTML/CSS/SVG
