# E-commerce brasileiro (Olist): dicionário da base tratada

Este documento explica o que há em cada arquivo tratado, o que mudou em relação à entrada e o que ainda exige cuidado. O código está em `notebooks/02-tratamento.ipynb`.

## Como usar

Os arquivos ficam em `dados/`, em formato Parquet, que já guarda o tipo de cada coluna:

```python
summary = pd.read_parquet("../dados/order_summary_tratado.parquet")
```

| Arquivo | Linhas | Uma linha representa | Identificador |
|---|---|---|---|
| `order_summary_tratado` | 99.441 | Um pedido, já com totais e nota | `order_id` |
| `orders_tratado` | 99.441 | Um pedido, com situação e datas | `order_id` |
| `customers_tratado` | 99.441 | O cliente naquele pedido | `customer_id` |
| `order_items_tratado` | 112.650 | Um item do pedido | `order_id` + `order_item_id` |
| `order_payments_tratado` | 103.886 | Uma parte do pagamento | `order_id` + `payment_sequential` |
| `order_reviews_tratado` | 99.224 | Uma avaliação de um pedido | `review_id` + `order_id` |
| `products_tratado` | 32.951 | Um produto | `product_id` |
| `sellers_tratado` | 3.095 | Um vendedor | `seller_id` |
| `geolocation_tratado` | 19.010 | Um início de CEP no mapa | `geolocation_zip_code_prefix` |

**Qual usar:** para perguntas sobre pedidos, comece por `order_summary`. Para datas de cada etapa, use `orders`. Para produtos ou vendedores, parta de `order_items`.

## Cinco cuidados antes de analisar

1. **Pessoa é `customer_unique_id`.** O `customer_id` muda a cada pedido.
2. **Não junte itens, pagamentos e avaliações direto entre si.** Os valores se multiplicam. Use `order_summary` ou resuma por pedido antes.
3. **Para comparar meses, filtre `in_analysis_period`.** Fora de janeiro de 2017 a agosto de 2018 os meses estão quase vazios.
4. **Vazio não é zero.** Pedido sem item tem total vazio, e etapa que não aconteceu tem data vazia.
5. **Para comparar estados de vendedores, retire `state_zip_mismatch`.** Nesses 35 casos o estado parece errado, e foi mantido como veio.

## O que mudou

Três princípios: corrigir só o que tem resposta segura, sinalizar o suspeito sem alterar o valor e não apagar pedidos, itens, pagamentos ou avaliações.

### Corrigido

| Tabela | Problema | Tratamento | Quantidade |
|---|---|---|---|
| Todas | Datas como texto; CEP perdia o zero à esquerda se lido como número | Datas convertidas; CEP como texto de 5 dígitos | Todas as linhas |
| `order_payments` | Pagamento em zero parcelas | Vazio | 2 |
| `order_reviews` | Espaços e quebras de linha sobrando | Removidos | 1.998 títulos e 11.493 mensagens |
| `order_reviews` | Texto só com espaços | Vazio | 2 títulos e 27 mensagens (incluídos acima) |
| `products` | Sem categoria | `sem_categoria` / `uncategorized` | 610 |
| `products` | Categoria sem tradução para o inglês | Tradução feita à mão | 2 categorias, 13 produtos |
| `products` | Peso igual a zero | Vazio | 4 |
| `sellers` | Cidade com erro de escrita, estado junto ou outro dado no campo | Cidade do CEP, quando o estado coincide | 61 |
| `sellers` | `andira-pr` | `andira`, corrigido à mão: o CEP levaria à cidade vizinha | 1 |
| `geolocation` | Linhas repetidas | Removidas | 261.831 |
| `geolocation` | Pontos fora do Brasil | Removidos | 33 (42 contando as repetidas) |
| `geolocation` | Vários pontos por CEP | Uma linha por CEP, na posição mediana | De 19.015 para 19.010 CEPs |

Em algumas das 61 trocas, o campo não trazia cidade (`centro`, `bahia`, um e-mail). Nelas, a cidade vem só do CEP.

### Sinalizado, sem alterar o valor

| Coluna | Tabela | O que marca | Quantidade |
|---|---|---|---|
| `shipped_before_purchase` | `orders` | Despacho antes da compra | 166 |
| `shipped_before_approval` | `orders` | Despacho antes da aprovação; inclui os 166 acima | 1.359 |
| `delivered_before_shipping` | `orders` | Entrega antes do despacho | 23 |
| `status_date_mismatch` | `orders` | Entregue sem data de entrega (8) ou cancelado com data de entrega (6) | 14 |
| `shipping_limit_out_of_range` | `order_items` | Prazo de despacho em 2020, fora do período da base | 4 |
| `state_zip_mismatch` | `sellers` | Estado diferente do estado do CEP | 35 |
| `payment_mismatch` | `order_summary` | Valor pago difere de itens + frete em mais de R$ 1 | 249 |

### Mantido de propósito

- **383 itens com frete zero:** podem ser frete grátis.
- **9 pagamentos de valor zero:** 6 vouchers e 3 sem forma definida (`not_defined`). Não mudam somas, mas entram em contagens.
- **547 pedidos com mais de uma avaliação:** todas ficam; `is_latest_review` marca a última.
- **Valores extremos plausíveis**, como o item de R$ 6.735: não há sinal de erro.
- **Cidade do cliente:** já vem padronizada, e boa parte das diferenças em relação ao CEP são distritos reais.

## Limites conhecidos

- **Posição no mapa:** 279 clientes e 7 vendedores não têm o CEP em `geolocation`. A posição dos demais é aproximada.
- **Estado do vendedor:** em 33 dos 35 casos sinalizados, a cidade informada existe no estado do CEP e não no cadastrado, o que sugere erro no estado.
- **Cidade do vendedor:** a lista de cidades vem da própria base. Um erro de escrita que também apareça nela não é detectado.
- **Nota do pedido:** `latest_review_score` é a última avaliação. O relatório da exploração usou a média, então médias de nota podem variar um pouco.
- **`payment_mismatch`** é falso quando falta item ou pagamento, porque não há o que comparar.

## Colunas

As colunas de origem mantêm o nome, inclusive `product_name_lenght` e `product_description_lenght`, escritas assim na fonte. **Novas** indica colunas criadas no tratamento. Os significados foram interpretados pelos nomes e valores da base.

### `order_summary`

| Coluna | Significado |
|---|---|
| `order_id`, `customer_id` | Códigos do pedido e do cliente no pedido |
| `customer_unique_id`, `customer_state` | Pessoa e estado do cliente |
| `order_status`, `order_purchase_timestamp` | Situação e momento da compra |
| `in_analysis_period` | Compra entre janeiro de 2017 e agosto de 2018 |
| `item_count`, `seller_count` | Número de itens e de vendedores diferentes; zero se não há item |
| `total_price`, `total_freight` | Soma de preço e de frete, em R$; vazio se não há item |
| `payment_count`, `total_payment` | Número de partes do pagamento e valor pago, em R$ |
| `review_count`, `latest_review_score` | Número de avaliações e nota da última, de 1 a 5 |
| `payment_mismatch` | Ver sinais acima |

### `orders`

| Coluna | Significado |
|---|---|
| `order_id`, `customer_id`, `order_status` | Códigos e situação do pedido |
| `order_purchase_timestamp` | Compra |
| `order_approved_at` | Aprovação do pagamento |
| `order_delivered_carrier_date` | Despacho: entrega à transportadora |
| `order_delivered_customer_date` | Entrega ao cliente |
| `order_estimated_delivery_date` | Data prometida, sempre registrada à meia-noite |
| **Novas** | `in_analysis_period` e os quatro sinais de `orders` |

### `customers`

| Coluna | Significado |
|---|---|
| `customer_id` | Cliente naquele pedido |
| `customer_unique_id` | Pessoa |
| `customer_zip_code_prefix` | 5 primeiros dígitos do CEP, como texto |
| `customer_city`, `customer_state` | Cidade e estado |

### `order_items`

| Coluna | Significado |
|---|---|
| `order_id`, `order_item_id` | Pedido e número do item dentro dele |
| `product_id`, `seller_id` | Produto e vendedor |
| `shipping_limit_date` | Prazo do vendedor para despachar |
| `price`, `freight_value` | Preço e frete do item, em R$ |
| **Nova** | `shipping_limit_out_of_range` |

### `order_payments`

| Coluna | Significado |
|---|---|
| `order_id`, `payment_sequential` | Pedido e ordem da parte do pagamento |
| `payment_type` | Forma: `credit_card`, `boleto`, `voucher`, `debit_card` ou `not_defined` |
| `payment_installments` | Número de parcelas |
| `payment_value` | Valor, em R$ |

### `order_reviews`

| Coluna | Significado |
|---|---|
| `review_id`, `order_id` | Avaliação e pedido; o mesmo `review_id` pode cobrir pedidos diferentes da mesma pessoa |
| `review_score` | Nota de 1 a 5 |
| `review_comment_title`, `review_comment_message` | Título e texto, vazios quando não há |
| `review_creation_date`, `review_answer_timestamp` | Criação da avaliação e momento da resposta |
| **Nova** | `is_latest_review`: verdadeiro na última resposta de cada pedido |

### `products`

| Coluna | Significado |
|---|---|
| `product_id` | Produto |
| `product_category_name` | Categoria em português |
| `product_name_lenght`, `product_description_lenght` | Número de caracteres do nome e da descrição |
| `product_photos_qty` | Número de fotos |
| `product_weight_g` | Peso, em gramas |
| `product_length_cm`, `product_height_cm`, `product_width_cm` | Comprimento, altura e largura, em centímetros |
| **Nova** | `product_category_name_english`: categoria em inglês |

### `sellers`

| Coluna | Significado |
|---|---|
| `seller_id` | Vendedor |
| `seller_zip_code_prefix` | 5 primeiros dígitos do CEP, como texto |
| `seller_city`, `seller_state` | Cidade padronizada; estado como veio |
| **Novas** | `seller_city_original` (texto da entrada) e `state_zip_mismatch` |

### `geolocation`

| Coluna | Significado |
|---|---|
| `geolocation_zip_code_prefix` | 5 primeiros dígitos do CEP, como texto |
| `geolocation_lat`, `geolocation_lng` | Latitude e longitude medianas dos pontos |
| `geolocation_city`, `geolocation_state` | Cidade e estado mais frequentes no CEP |
| **Nova** | `point_count`: número de pontos usados |
