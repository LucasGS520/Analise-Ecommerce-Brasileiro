# E-commerce brasileiro (Olist): o que a exploração mostrou

Este documento explica o que existe na base pública da Olist, o que ela já sugere sobre o negócio e que perguntas vale investigar.

## Resumo

- **A base é confiável para começar.** São 99.441 pedidos, e as tabelas se encaixam bem. O período útil para comparar meses vai de janeiro de 2017 a agosto de 2018.
- **A entrega é a pista mais forte.** Pedidos atrasados têm nota média 2,27; os demais, 4,29.
- **O atraso não explica tudo.** Entre os pedidos entregues, cerca de dois terços das notas 1 e 2 vêm de quem recebeu no prazo.
- **Quase ninguém volta a comprar.** Só 3,1% das pessoas fizeram mais de um pedido.
- **As hipóteses ainda não foram testadas.** Esta etapa levantou 8 explicações possíveis; confirmá-las ou descartá-las é o próximo passo.

**Pergunta recomendada para seguir:** o que leva um pedido a atrasar, e quanto isso pesa na satisfação do cliente?

## 1. O que há na base

A Olist conecta vendedores a grandes lojas virtuais. A base acompanha cada pedido da compra até a avaliação do cliente, em 9 tabelas:

| Tabela | Linhas | O que cada linha representa |
|---|---|---|
| Pedidos | 99.441 | Um pedido, com situação e datas |
| Clientes | 99.441 | O cliente naquele pedido |
| Itens | 112.650 | Um item, com preço, frete e vendedor |
| Pagamentos | 103.886 | Uma parte do pagamento |
| Avaliações | 99.224 | Uma nota de 1 a 5, às vezes com comentário |
| Produtos | 32.951 | Um produto, com categoria e medidas |
| Vendedores | 3.095 | Um vendedor e sua localização |
| Localização | 1.000.163 | Um ponto no mapa ligado a um início de CEP |
| Tradução | 71 | O nome de uma categoria em inglês |

O pedido é o centro de tudo: itens, pagamentos e avaliações se ligam a ele.

### Dois cuidados ao usar os dados

- **Há dois códigos de cliente.** O `customer_id` muda a cada pedido. Para reconhecer a mesma pessoa, é preciso usar `customer_unique_id`. São 96.096 pessoas.
- **Um pedido pode ter várias linhas em outras tabelas.** Há pedidos com 21 itens ou 29 partes de pagamento. Sem resumir cada tabela por pedido antes de juntá-las, os valores são somados mais de uma vez.

## 2. Dá para confiar nos dados?

Sim, com ressalvas conhecidas. Nada foi corrigido nesta etapa.

| O que foi encontrado | Tamanho | O que significa |
|---|---|---|
| Meses quase vazios nas pontas | 329 pedidos em 2016; 20 em set e out/2018 | Ficam fora das comparações entre meses |
| Pedidos sem item | 775 | 767 foram cancelados ou estavam indisponíveis: são vendas perdidas |
| Pedidos sem avaliação | 768 | Ficam fora das análises de nota |
| Despacho registrado antes da aprovação | 1.359 | Exige cuidado ao medir cada etapa da entrega |
| Entrega registrada antes do despacho | 23 | Erro de registro, com pouco peso |
| Produtos sem categoria | 610 de 32.951 | Precisam aparecer como "sem categoria" |
| Valor pago diferente de produto + frete em mais de R$ 1 | 249 | Diferença a entender antes de uma análise financeira |
| Localização com linhas repetidas | 261.831 | Precisa ser resumida antes de virar mapa |

## 3. O que os dados já sugerem

### Vendas

- Os itens somam R$ 13,59 milhões em produtos e R$ 2,25 milhões em frete.
- O valor pago por pedido tem mediana de R$ 105 e média de R$ 161: poucos pedidos caros puxam a média para cima.
- O volume cresceu ao longo de 2017 e ficou entre 6 mil e 7,3 mil pedidos por mês em 2018.
- O maior dia foi 24/11/2017, a Black Friday, com 1.176 pedidos.
- Segunda-feira é o dia com mais pedidos; sábado, o com menos.
- As categorias de maior receita são beleza e saúde, relógios e presentes, e cama, mesa e banho.

### Entrega

- Metade dos pedidos chega em até 10,2 dias. A mediana vai de 7 dias em SP a 26 no AM.
- 6,8% dos pedidos entregues chegaram depois do dia prometido.
- O atraso muda muito com o mês: 12,4% em novembro de 2017, 14,1% em fevereiro e 19,0% em março de 2018.
- Também muda com o lugar: 4,5% em SP, 12,1% no RJ e 21,4% em AL.

### Satisfação

- 58% das avaliações dão nota 5, e 11,5% dão nota 1.
- Entre os pedidos atrasados, 62% das avaliações são nota 1 ou 2. Nos demais, 9%.
- Mesmo assim, os pedidos no prazo são tantos que concentram cerca de dois terços das notas 1 e 2 dadas a pedidos entregues.
- Pedidos com mais de um vendedor têm nota média 2,86 mesmo quando constam no prazo.

### Clientes, vendedores e pagamento

- SP concentra 42% dos pedidos e 60% dos vendedores.
- 10% dos vendedores fazem 67% da receita de produtos.
- O cartão responde por 78% do valor pago, e dois terços dos pagamentos em cartão são parcelados.

## 4. Hipóteses levantadas

Uma hipótese é uma explicação possível para um sinal. **Nenhuma foi testada nesta etapa.** Elas estão em ordem sugerida de prioridade.

### 1. O cliente reage mais à promessa quebrada do que à demora

- **Por que pensamos nisso:** AM e AP têm as entregas mais demoradas, mas só 3% de atraso e nota perto de 4,24, semelhante à de SP.
- **Como testar:** comparar pedidos com o mesmo tempo de entrega, uns no prazo e outros atrasados.
- **O que a enfraqueceria:** a nota cair com a demora mesmo quando o prazo é cumprido.
- **Por que importa:** se for verdade, prometer um prazo realista pode valer tanto quanto entregar mais rápido.

### 2. Os picos de atraso têm causas diferentes

- **Por que pensamos nisso:** em novembro de 2017 as vendas dispararam. Já fevereiro e março de 2018 atrasaram ainda mais, com volume parecido com o de janeiro.
- **Como testar:** separar, mês a mês, o tempo do vendedor até o despacho e o da transportadora até o cliente.
- **O que a enfraqueceria:** as duas etapas piorarem da mesma forma nos três meses.
- **Por que importa:** mostra se a solução está no vendedor, no transporte ou no planejamento de datas.

### 3. No RJ, o prazo é apertado ou a entrega é menos previsível

- **Por que pensamos nisso:** o RJ atrasa 12,1%, e MG, 4,6%, com medianas de entrega próximas (12 e 10 dias).
- **Como testar:** comparar o prazo prometido e a variação do tempo de entrega nos dois estados.
- **O que a enfraqueceria:** prazo e variação iguais nos dois.
- **Por que importa:** o RJ é o segundo maior estado em pedidos.

### 4. Pedidos com vários vendedores chegam em partes

- **Por que pensamos nisso:** a nota é 2,86 mesmo no prazo, e a base guarda só uma data de entrega por pedido.
- **Como testar:** comparar com pedidos de vários itens de um único vendedor.
- **O que a enfraqueceria:** a nota ser baixa em qualquer pedido com vários itens.
- **Por que importa:** são só 1.275 pedidos entregues, mas a insatisfação é alta e o problema pode estar na comunicação.

### 5. Uma primeira experiência ruim afasta o cliente

- **Por que pensamos nisso:** só 3,1% das pessoas compraram de novo.
- **Como testar:** comparar a recompra de quem teve e de quem não teve problema no primeiro pedido, com o mesmo tempo de observação.
- **O que a enfraqueceria:** recompra igual nos dois grupos.
- **Por que importa:** indica se melhorar a entrega ajudaria a reter clientes.

### 6. O frete alto limita as vendas longe dos vendedores

- **Por que pensamos nisso:** o frete equivale a 14% do preço em SP e passa de 20% em vários estados do Norte e do Nordeste.
- **Como testar:** comparar o valor dos pedidos e as categorias compradas por faixa de frete.
- **O que a enfraqueceria:** o mesmo perfil de compra em qualquer faixa.
- **Limite:** a base não mostra quem desistiu da compra, então o teste é indireto.

### 7. O resultado depende de poucos vendedores

- **Por que pensamos nisso:** 10% deles fazem 67% da receita de produtos.
- **Como testar:** acompanhar se os maiores vendedores permanecem os mesmos e quanto pesam a cada mês.
- **O que a enfraqueceria:** o grupo mudar sempre, sem perda de receita.
- **Por que importa:** mede o risco de perder um vendedor grande.

### 8. O parcelamento viabiliza compras maiores

- **Por que pensamos nisso:** no cartão, o pagamento parcelado tem valor mediano de R$ 134, contra R$ 68 no à vista.
- **Como testar:** comparar o parcelamento em produtos de preço parecido.
- **O que a enfraqueceria:** a diferença sumir dentro da mesma faixa de preço.
- **Cuidado:** pode ser o contrário, com a compra cara levando ao parcelamento.

## 5. Perguntas para as próximas análises

**Entrega**
1. O atraso nasce no vendedor ou na transportadora?
2. Ele se concentra em alguns vendedores, rotas ou categorias?
3. O prazo prometido é realista em cada estado?
4. Dá para prever o risco de atraso já no momento da compra?

**Satisfação**

5. O que explica as notas baixas de pedidos que chegaram no prazo?
6. A partir de quantos dias de atraso a nota despenca?
7. Do que os clientes reclamam nos comentários? Cerca de 41% das avaliações têm texto.
8. Que categorias unem receita alta e nota baixa?

**Vendas**

9. O crescimento veio de mais vendedores, mais categorias ou mais pedidos por vendedor?
10. Que categorias cresceram ou perderam espaço?
11. A Black Friday trouxe clientes que voltaram depois?

**Clientes**

12. Quem compra de novo tem algo em comum: categoria, região ou valor?
13. Quanto tempo passa entre a primeira e a segunda compra?

**Vendedores e frete**

14. Vendedores grandes entregam melhor do que os pequenos?
15. Que regiões têm muitos compradores e poucos vendedores por perto?
16. Quanto do frete se explica por peso, tamanho e distância?

**Pagamento**

17. O uso de boleto e cartão muda com a região ou o valor da compra?
18. O que leva um pedido a ser cancelado ou ficar indisponível?

## 6. O que a base não responde

- **Conversão:** não há visitas nem carrinhos abandonados.
- **Lucro:** não há custos, comissões nem margem.
- **Comparação entre anos completos:** 2018 vai só até agosto, e há uma única Black Friday com volume relevante.
- **Causa:** os números mostram o que acontece junto. Atraso e nota baixa andam juntos, mas isso sozinho não prova que um provoca o outro.
- **Estados pequenos:** RR (41 pedidos entregues), AP (67) e AC (80) oscilam muito e não sustentam conclusões isoladas.

## 7. Por onde seguir

A sugestão é começar pela **entrega**, com as hipóteses 1, 2 e 3 e as perguntas 1 a 3. É onde o sinal é mais forte e a base tem mais detalhes: datas de cada etapa, prazo prometido, local e nota.

Logo depois vem a **pergunta 5**, sobre as notas baixas de pedidos no prazo. Sem ela, a maior parte da insatisfação ficaria sem explicação.

## Como os números foram calculados

- **Atraso:** o pedido foi entregue em um dia posterior ao prometido. Contando também a hora, a taxa passaria de 6,8% para 8,1%, porque o prazo é sempre registrado à meia-noite.
- **Tempo de entrega:** dias entre a compra e a chegada ao cliente, só para pedidos entregues.
- **Mediana:** o valor do meio, com metade dos pedidos abaixo e metade acima. Sofre menos com casos extremos do que a média.
- **Receita:** soma do preço dos itens, sem frete e incluindo todos os pedidos com item, mesmo os poucos cancelados.
- **Fontes:** a maior parte dos números está em `notebooks/01-exploracao.ipynb`. Os de categorias, dia da semana, Black Friday, distribuição das notas, comentários e valor por pedido vêm da leitura inicial dos mesmos arquivos e ainda não estão no notebook.
