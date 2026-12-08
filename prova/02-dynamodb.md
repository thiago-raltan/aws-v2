# Simulado 02 — Amazon DynamoDB

**Nível:** médio a difícil · **Questões:** 12 · **Tempo:** 24 minutos · **Meta:** 10 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [02-dynamodb.resposta.md](02-dynamodb.resposta.md).

---

## Questão 1

Uma tabela provisionada recebe 10 novos itens de 1,5 KB por segundo. Ela tem um GSI com projeção `ALL`, e todos os itens têm os atributos do índice. Quantas WCUs são necessárias somando tabela e GSI?

- **A.** 20
- **B.** 40
- **C.** 10
- **D.** 30

**Minha resposta:** 

---

## Questão 2

Uma Query com leitura eventualmente consistente lê 1 MB de itens. O `FilterExpression` descarta quase tudo e devolve só 8 KB. Quantas RCUs são consumidas, aproximadamente?

- **A.** 256
- **B.** 1
- **C.** 128
- **D.** 2

**Minha resposta:** 

---

## Questão 3

Uma Query usa `Limit = 10` e um `FilterExpression` por status. Há centenas de itens com esse status, mas a chamada devolve só 2. Por quê?

- **A.** A Query atingiu o limite de 1 MB por página
- **B.** O `Limit` conta os itens avaliados antes do filtro
- **C.** O `Limit` conta os itens que sobram depois do filtro
- **D.** A leitura eventual escondeu os itens mais recentes

**Minha resposta:** 

---

## Questão 4

A tabela tem PK `ClienteId` e SK `PedidoId`. O código grava pedidos com `ConditionExpression = "attribute_not_exists(ClienteId)"`. O cliente C1 já tem o pedido P1. O que acontece ao gravar o pedido P2 de C1?

- **A.** Grava normalmente, porque não existe item com a chave C1 + P2
- **B.** Falha com `ValidationException`, pois não se pode usar a chave na condição
- **C.** Grava P2 e substitui P1, porque a partition key é a mesma
- **D.** Falha com `ConditionalCheckFailedException`, pois C1 já existe na tabela

**Minha resposta:** 

---

## Questão 5

Uma aplicação grava um pedido e logo consulta um GSI para exibi-lo. Às vezes ele não aparece. O requisito é mostrar sempre o dado recém-gravado. O que fazer?

- **A.** Aumentar a RCU do GSI para replicar mais rápido
- **B.** Usar `ConsistentRead = true` na consulta feita ao GSI
- **C.** Colocar DAX na frente da consulta ao GSI
- **D.** Ler o item na tabela base com `ConsistentRead`

**Minha resposta:** 

---

## Questão 6

Uma tabela com um LSI começa a recusar gravações de um cliente enorme com `ItemCollectionSizeLimitExceededException`. Os demais clientes gravam normalmente. Qual é a causa?

- **A.** A partition key passou de 10 GB, somando tabela e LSI
- **B.** Um item desse cliente passou do limite de 400 KB
- **C.** A partição desse cliente passou do limite de 1.000 WCU por segundo
- **D.** A tabela atingiu o limite de 5 LSIs

**Minha resposta:** 

---

## Questão 7

Uma aplicação usa DAX. Depois de um `PutItem` feito pelo DAX, o `GetItem` mostra o valor novo, mas uma `Query` que inclui o mesmo item ainda mostra o antigo. Por quê?

- **A.** O item passou do tamanho máximo aceito no cache
- **B.** O DAX não grava no DynamoDB, só no cache
- **C.** O DAX tem caches separados para itens e para consultas
- **D.** A Query sempre ignora o DAX e lê da tabela

**Minha resposta:** 

---

## Questão 8

Uma tabela on-demand atende 5.000 escritas/s de pico. Em uma campanha, o tráfego vai a 25.000/s em poucos minutos, com boa distribuição de chaves, e há throttling. Qual explicação é a mais provável?

- **A.** O TTL está consumindo a capacidade de escrita da tabela
- **B.** O modo on-demand não escala além de 5.000 escritas/s
- **C.** O on-demand exige que o auto scaling seja configurado
- **D.** O tráfego passou do dobro do pico anterior em menos de 30 minutos

**Minha resposta:** 

---

## Questão 9

Cinco equipes querem reagir às mudanças de uma tabela, cada uma com a própria Lambda lendo o DynamoDB Streams. O que é mais adequado?

- **A.** Uma Lambda lê o stream e publica os eventos no EventBridge
- **B.** Criar cinco GSIs, um para cada equipe consumir
- **C.** Criar cinco streams na mesma tabela, um por equipe
- **D.** Cinco Lambdas lendo o mesmo stream, uma por equipe, com batch menor

**Minha resposta:** 

---

## Questão 10

Uma policy permite `dynamodb:GetItem`, `Query` e `Scan` com a condição `ForAllValues:StringEquals` em `dynamodb:LeadingKeys`. Um teste mostra que usuários conseguem ler itens dos outros. Qual é a falha?

- **A.** O `LeadingKeys` só funciona em tabelas sem sort key
- **B.** O `Scan` não informa partition key e escapa da condição
- **C.** A condição deveria usar `dynamodb:Attributes` no lugar de `LeadingKeys`
- **D.** A policy precisa ser anexada ao Cognito User Pool

**Minha resposta:** 

---

## Questão 11

Todas as noites, um relatório faz Scan da tabela inteira e causa throttling na aplicação. Como reduzir o impacto? **(Escolha 2)**

- **A.** Exportar a tabela para o S3 e consultar com Athena
- **B.** Fazer o Scan com `Limit` menor e pausas entre as páginas
- **C.** Adicionar um `FilterExpression` para ler menos dados
- **D.** Usar parallel scan com o maior número de segmentos
- **E.** Trocar para leitura fortemente consistente

**Minha resposta:** 

---

## Questão 12

Uma chamada `TransactGetItems` lê 5 itens de 5 KB, uma vez por segundo. Quantas RCUs são necessárias?

- **A.** 10
- **B.** 14
- **C.** 20
- **D.** 5

**Minha resposta:** 

---

**Terminou?** Confira em [02-dynamodb.resposta.md](02-dynamodb.resposta.md).
