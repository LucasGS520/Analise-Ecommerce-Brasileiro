# E-commerce brasileiro (Olist)

Projeto de **análise de dados** em Jupyter, para aprendizado e portfólio.

As regras globais (`~/.claude/`) valem aqui. O método, as regras de notebook e os gráficos vêm do plugin `data`, ligado em `.claude/settings.json`. Este arquivo guarda só o que é deste projeto.

## Objetivo

- **Pergunta de negócio:** em que categorias uma empresa importadora, ainda sem linha de produtos definida, deve começar a vender no e-commerce? Critério de escolha: maior mercado, medido pela receita.
- **Quem vai ler:** quem avalia o portfólio; o texto explica o método e o raciocínio.

## Dados

- Fonte: dataset público de e-commerce brasileiro da Olist.
- Dados reais ou fictícios: dataset público; trate como reais (versionar só o `.zip` de `dados/originais/`).

## Pastas

| Pasta | Uso |
|---|---|
| `dados/originais/` | Arquivos como foram recebidos. Protegida: nunca alterar nem apagar |
| `dados/` | Base de trabalho: cópias extraídas e dados tratados, distinguidos pelo nome (ex.: `_tratado`). Muda só por código reproduzível |
| `notebooks/` | As análises, um notebook por assunto |
| `saidas/` | Só o que será lido ou usado fora do notebook, em uma pasta por notebook. Criar exige confirmação |
| `estilos/` | Opcional: identidade visual dos gráficos (`design-system.md`) |

Notebooks são numerados: `01-exploracao.ipynb`, `02-assunto.ipynb`. Eles rodam a partir da própria pasta, por isso leem os dados em `../dados/` e, quando há saída confirmada, gravam em `../saidas/<notebook>/`.

## Definições de negócio

Registre aqui o significado das colunas e o cálculo das métricas, conforme forem confirmados.

- **Base das análises:** os nove `dados/*_tratado.parquet`, gerados por `notebooks/02-tratamento.ipynb`. Colunas, regras e limites estão em `saidas/02-tratamento/relatorio.md`.
- **Grão e chaves:** `order_summary` e `orders` têm uma linha por `order_id`; `order_items` usa `order_id` + `order_item_id`; `order_payments`, `order_id` + `payment_sequential`; `order_reviews`, `review_id` + `order_id`; `geolocation`, uma linha por início de CEP.
- **Pessoa** é `customer_unique_id`; `customer_id` muda a cada pedido.
- **Vendas consideradas:** itens com `in_analysis_period`, sem pedidos `canceled` e `unavailable`.
- **Receita:** soma de `price`, sem frete.
- **Atraso:** dia da entrega posterior ao dia prometido.
- **Insatisfação:** nota 1 ou 2 em `latest_review_score`. A nota é do pedido, não do item: conte cada pedido uma vez por categoria.
- **Crescimento:** janeiro a agosto de 2018 contra os mesmos meses de 2017, sempre ao lado do total da base.
