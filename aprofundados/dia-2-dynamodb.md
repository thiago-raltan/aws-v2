# Aprofundado do Dia 2 — Amazon DynamoDB (o que você PRECISA levar decorado)

> **Leia no lugar da Parte A do [dia-2.md](../dias/dia-2.md).** Depois volte ao Dia 2 para S3 e cache.
> Exemplos em C# · Limites conferidos na documentação oficial em 07/12/2026.
>
> **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª · Na 2ª, leia tabelas e pegadinhas. Na 3ª, só o resumo final.

---

## 1. O que é o DynamoDB, em uma frase

**DynamoDB é um banco NoSQL serverless que encontra um item pela chave em milissegundos, com dez ou com dez bilhões de itens.**

### Analogia: o guarda-volumes

- Você guarda a mala e recebe um **número** (a chave).
- Com o número, o atendente vai **direto** ao armário, não importa o tamanho do guarda-volumes (**GetItem** e **Query**).
- Sem o número, ele abre **todos** os armários, um por um (**Scan**).
- Se todo mundo usa o mesmo corredor, forma fila ali, mesmo com os outros vazios (**hot partition**).

### Quando usar e quando não usar

| Use | Não use |
|---|---|
| Você sabe **como** vai buscar os dados | Precisa de JOIN e consultas livres → **RDS / Aurora** |
| Escala alta com latência baixa | Relatórios e análises → **S3 + Athena** |
| Carrinho, sessão, perfil, jogos, IoT | Arquivos → **S3** (guarde só a chave) |
| Serverless com Lambda, sem conexões para gerenciar | Busca por texto → **OpenSearch** |

> 💡 No SQL, você modela os dados e depois escreve as consultas. No DynamoDB é o contrário: **primeiro as consultas, depois as chaves.**

---

## 2. 🔢 TABELA DE NÚMEROS — decore esta seção

| Item | Valor | Como lembrar |
|---|---|---|
| Tamanho máximo do item | **400 KB**, contando os **nomes** dos atributos | "item de 400" |
| **1 RCU** | 1 leitura forte/s de até **4 KB**, ou **2** eventuais | "ler é 4" |
| **1 WCU** | 1 escrita/s de até **1 KB** | "escrever é 1" |
| Transacional | Custa o **dobro** | Prepara + confirma |
| Máximo por partição | **3.000 RCU** e **1.000 WCU** por segundo | "3 mil lê, mil escreve" |
| Query e Scan | **1 MB** por chamada, **antes** do filtro | Continue com `LastEvaluatedKey` |
| BatchGetItem | **100** itens, 16 MB | |
| BatchWriteItem | **25** operações, 16 MB | "25 para gravar" |
| Transação | **100** itens, **4 MB** | |
| Token de idempotência da transação | Vale **10 minutos** | |
| **LSI** | **5** por tabela, só na criação | "Local = Limitado" |
| **GSI** | **20** por tabela (ajustável), a qualquer hora | "Global = Grande" |
| LSI: dados por partition key | **10 GB** | Só em tabela com LSI |
| Streams | **24 horas** | "um dia" |
| TTL | Apaga em **alguns dias** (clássico: até 48 h) | Nunca é na hora |
| Burst capacity | Até **300 s** de capacidade não usada | "5 minutos de poupança" |
| PITR | Restaura para qualquer segundo dos últimos **35 dias** | |
| Cache de itens do DAX | TTL padrão de **5 minutos** | |

---

## 3. Chaves: a decisão mais importante

| Modelo | Chave primária | Serve para |
|---|---|---|
| **Simples** | Só **partition key** (PK) | Um item por chave: `UserId` |
| **Composta** | **PK + sort key** (SK) | Vários itens por chave, **ordenados**: `ClienteId` + `DataPedido` |

```
PK = "C1"  ┬─ SK = "2026-11-02#P10"   total: 50
           ├─ SK = "2026-12-01#P21"   total: 320
           └─ SK = "2026-12-05#P33"   total: 90
              └── tudo junto e em ordem: uma Query traz os pedidos do cliente C1
```

O conjunto de itens com a mesma PK se chama **item collection**.

### Como o DynamoDB espalha os dados

```
PK ──► função de hash ──► partição 1, 2, 3...
```

Cada **partição** é um pedaço físico com limite próprio (3.000 RCU e 1.000 WCU). Por isso a PK precisa de **alta cardinalidade** (muitos valores) **e** de acesso bem distribuído.

| PK | Boa? | Por quê |
|---|---|---|
| `UserId`, `PedidoId` | ✅ | Muitos valores, acesso espalhado |
| `Status` | ❌ | 3 ou 4 valores |
| `Data` (dia) | ❌ | Todas as escritas de hoje no mesmo lugar |
| `ClienteId`, com um cliente gigante | ⚠️ | Um único valor pode esquentar |

### Hot partition: como resolver

| Situação | Solução |
|---|---|
| Muita **escrita** em uma PK | **Write sharding**: sufixo na chave (`2026-12-08#0` a `#9`). Na leitura, consulte os 10 e junte |
| Muita **leitura** do mesmo item | Cache: **DAX** ou ElastiCache |
| Pico curto | **Burst capacity** e **adaptive capacity** ajudam, automáticas e sem custo |

> 💡 **Pegadinha:** a adaptive capacity reforça a partição quente, mas **não passa** do teto de 3.000/1.000. Aumentar a capacidade da tabela não resolve uma chave ruim.

---

## 4. Cálculo de capacidade (CAI MUITO)

### Receita

1. **Arredonde o tamanho para cima:** múltiplo de 4 KB (leitura) ou 1 KB (escrita).
2. **Multiplique** pelos itens por segundo.
3. **Ajuste:** eventual ÷ 2 · transacional × 2.

| Caso | Conta | Resultado |
|---|---|---|
| 15 leituras fortes/s de 7 KB | 8 ÷ 4 = 2 × 15 | **30 RCU** |
| 15 leituras eventuais/s de 7 KB | 30 ÷ 2 | **15 RCU** |
| 15 leituras transacionais/s de 7 KB | 30 × 2 | **60 RCU** |
| 12 escritas/s de 4,5 KB | 5 × 12 | **60 WCU** |
| 12 escritas transacionais/s de 4,5 KB | 60 × 2 | **120 WCU** |
| 1.200 escritas/**minuto** de 900 bytes | 20/s × 1 | **20 WCU** |

### Três detalhes que derrubam

- **Query:** soma o tamanho de **todos** os itens lidos e arredonda **no fim**. Ler 40 itens de 500 bytes = 20 KB = 5 RCU fortes (ou 2,5 eventuais).
- **GetItem e BatchGetItem:** arredondam **item a item**. Os mesmos 40 itens dariam 40 RCU fortes. Agrupar em uma item collection sai mais barato.
- **GSI:** cada escrita na tabela que afeta o índice gasta WCU **também no índice**.

### Treino no papel

1. 200 leituras eventuais/s de 3 KB
2. 5 escritas transacionais/s de 2,1 KB
3. 900 leituras fortes/minuto de 13 KB

<details><summary>Conferir</summary>

1. 3→4 KB = 1 × 200 ÷ 2 = **100 RCU**
2. 3 × 5 × 2 = **30 WCU**
3. 15/s × 4 (13→16 KB) = **60 RCU**
</details>

### Modos de capacidade

| | **On-demand** | **Provisioned** |
|---|---|---|
| Paga | Por requisição | Por capacidade reservada |
| Use | Carga nova, imprevisível, com picos | Carga estável. Com **auto scaling** |
| Cuidado | Atende na hora até o **dobro do pico anterior**. Crescer mais que isso em menos de 30 min pode causar throttling | O auto scaling **demora** para reagir a um pico repentino |

- Dá para mudar de provisioned para on-demand até **4 vezes em 24 h**. O caminho de volta é livre.
- No on-demand também existe hot partition: o teto por partição continua.

---

## 5. Consistência de leitura

| | **Eventual** (padrão) | **Forte** |
|---|---|---|
| Vê a última escrita? | Talvez não, por um instante | Sim |
| Custo | Metade | Cheio |
| Como pedir | Nada | `ConsistentRead = true` |
| Tabela e LSI | ✅ | ✅ |
| **GSI** | ✅ | ❌ **nunca** |
| **DAX** | Vem do cache | **Passa direto** para a tabela |

---

## 6. Ler dados

| Operação | Traz | Custo |
|---|---|---|
| **GetItem** | 1 item, pela chave completa | O menor |
| **BatchGetItem** | Até 100 itens, por chaves, até de tabelas diferentes | Soma dos itens |
| **Query** | Itens de **uma** PK | Só o que leu |
| **Scan** | A **tabela toda** | O maior |

### Query

- **PK só com `=`.** Na SK: `=`, `<`, `<=`, `>`, `>=`, `BETWEEN` e `begins_with`. Não existe `contains` nem `<>` na chave.
- Vem em ordem crescente da SK. Mais recentes primeiro → **`ScanIndexForward = false`**.
- "Os 5 últimos pedidos" → `ScanIndexForward = false` + `Limit = 5`.

```csharp
public async Task<List<Dictionary<string, AttributeValue>>> PedidosDoMesAsync(string clienteId, string mes)
{
    var itens = new List<Dictionary<string, AttributeValue>>();
    Dictionary<string, AttributeValue>? inicio = null;
    do
    {
        var r = await _db.QueryAsync(new QueryRequest
        {
            TableName = "Pedidos",
            KeyConditionExpression = "ClienteId = :c AND begins_with(DataPedido, :m)",
            FilterExpression = "#s = :pago",              // depois da leitura: NÃO economiza RCU
            ExpressionAttributeNames = new() { ["#s"] = "Status" },   // Status é palavra reservada
            ExpressionAttributeValues = new()
            {
                [":c"] = new AttributeValue { S = clienteId },
                [":m"] = new AttributeValue { S = mes },  // "2026-12"
                [":pago"] = new AttributeValue { S = "PAGO" }
            },
            ScanIndexForward = false,
            ExclusiveStartKey = inicio
        });
        itens.AddRange(r.Items ?? []);
        inicio = r.LastEvaluatedKey;                      // tem valor? Há mais páginas
    } while (inicio is { Count: > 0 });
    return itens;
}
```

### Expressões: quem é quem

| Expressão | Serve para | Economiza RCU? |
|---|---|---|
| **KeyConditionExpression** | Escolher a PK e a faixa da SK | ✅ |
| **FilterExpression** | Descartar **depois** de ler | ❌ |
| **ProjectionExpression** | Escolher atributos | ❌ (só reduz tráfego) |
| **ConditionExpression** | Só **gravar** se... | Não se aplica |
| **UpdateExpression** | O que mudar: `SET`, `REMOVE`, `ADD`, `DELETE` | Não se aplica |

> 💡 **Pegadinha:** uma página pode voltar **vazia** e ainda ter `LastEvaluatedKey`: o filtro descartou tudo daquele 1 MB. Continue paginando até ele vir vazio.

### Scan, quando não há jeito

- **Parallel scan**: cada worker usa um `Segment` diferente, e `TotalSegments` é igual ao número de workers. Mais rápido, porém consome mais capacidade de uma vez.
- `Limit` menor por página reduz o impacto em quem usa a tabela.
- Relatório frequente? Exporte para o **S3** e use **Athena**.

---

## 7. Índices (CAI MUITO)

**Índice é uma cópia dos dados, organizada por outra chave.** Analogia: o livro é ordenado por capítulo, e o índice remissivo no fim, por palavra.

| | **LSI** (Local) | **GSI** (Global) |
|---|---|---|
| Partition key | **A mesma** da tabela | **Outra** |
| Sort key | Outra, obrigatória | Outra, opcional |
| Criar | **Só junto com a tabela** | A qualquer momento |
| Apagar | Só apagando a tabela | A qualquer momento |
| Leitura forte | ✅ | ❌ |
| Capacidade | Usa a da tabela | **Própria** |
| Atributo não projetado | Busca na tabela (custa mais) | **Não vem** |
| Quantidade | 5 | 20 |
| Limite de 10 GB por PK | Sim | Não |
| Operações | Query, Scan | Query, Scan (**não** aceita GetItem) |

**Como decidir em 5 segundos:**

```
Precisa de outra PARTITION KEY?        → GSI
Tabela já existe?                      → GSI
Mesma PK, outra ordenação e leitura FORTE, tabela nova? → LSI
```

**Projeções:** `KEYS_ONLY` (menor), `INCLUDE` (alguns atributos), `ALL` (tudo, mais caro). As chaves da tabela vão sempre.

**Sparse index** (índice esparso): só entra no GSI o item que **tem** o atributo da chave. Para listar só pedidos pendentes, grave `PendenteDesde` apenas nos pendentes e remova quando concluir. O índice fica pequeno e barato.

> 💥 **Pegadinha clássica:** GSI com **pouca WCU** causa throttling nas escritas da **tabela**. Dê ao GSI pelo menos a mesma capacidade de escrita da tabela.

> **Novidade:** um GSI pode ter chaves com até **4 atributos** cada. Antes, era preciso concatenar texto (`BR#SP#Campinas`). Em simulados, ainda vale a concatenação.

---

## 8. Escrever com segurança (CAI MUITO)

### 8.1 Condition expression

| Objetivo | Condição |
|---|---|
| Não sobrescrever | `attribute_not_exists(PK)` |
| Só atualizar se existir | `attribute_exists(PK)` |
| Não deixar estoque negativo | `Estoque >= :qtd` |
| Ninguém mudou desde que li | `Versao = :lida` |

Condição falsa → **`ConditionalCheckFailedException`** (400). **Não repita às cegas:** leia de novo e decida. E ela **gasta WCU** mesmo falhando.

> 💡 `PutItem` **substitui o item inteiro**. `UpdateItem` muda **só** os atributos citados e cria o item, se não existir.

### 8.2 Optimistic locking

```
Ana lê v5 ──────────────► grava se v=5 → ok, vira v6
Beto lê v5 ─────────────────────────────► grava se v=5 → FALHA (já é v6) → relê e tenta de novo
```

```csharp
try
{
    await _db.UpdateItemAsync(new UpdateItemRequest
    {
        TableName = "Produtos",
        Key = new() { ["Id"] = new AttributeValue { S = id } },
        UpdateExpression = "SET Preco = :p, Versao = Versao + :um",
        ConditionExpression = "Versao = :lida",
        ExpressionAttributeValues = new()
        {
            [":p"] = new AttributeValue { N = preco.ToString(CultureInfo.InvariantCulture) },
            [":um"] = new AttributeValue { N = "1" },
            [":lida"] = new AttributeValue { N = versaoLida.ToString() }
        },
        ReturnValues = ReturnValue.UPDATED_NEW
    });
}
catch (ConditionalCheckFailedException)
{
    throw new ConflitoDeVersaoException(id);   // quem chama relê e decide
}
```

No modelo de alto nível, `[DynamoDBVersion]` faz isso sozinho.

### 8.3 Contador atômico

`SET Visitas = Visitas + :um` não precisa de leitura antes, e duas escritas simultâneas não se perdem.

> 💡 **Não é idempotente.** Se a rede falha e o SDK repete, pode contar duas vezes. Serve para curtidas. Para **dinheiro ou estoque**, use condição ou transação.

### 8.4 Batch x transação

| | **Batch** | **Transação** |
|---|---|---|
| Tudo ou nada | ❌ | ✅ |
| Custo | Normal | **Dobro** |
| Limite | 25 gravações / 100 leituras | 100 itens, 4 MB |
| Aceita condição | ❌ | ✅ |
| Aceita update | ❌ (só Put e Delete) | ✅ |
| Falha parcial | `UnprocessedItems` / `UnprocessedKeys` | Cancela tudo |
| Serve para | Carga em massa | Pedido + estoque + pagamento |

```csharp
await _db.TransactWriteItemsAsync(new TransactWriteItemsRequest
{
    ClientRequestToken = pedido.Id,      // repetir em até 10 min não duplica (token de até 36 caracteres)
    TransactItems =
    [
        new() { Put = new Put { TableName = "Pedidos", Item = itemPedido,
                ConditionExpression = "attribute_not_exists(PedidoId)" } },
        new() { Update = new Update { TableName = "Produtos", Key = chaveProduto,
                UpdateExpression = "SET Estoque = Estoque - :q",
                ConditionExpression = "Estoque >= :q",
                ExpressionAttributeValues = new() { [":q"] = new AttributeValue { N = "1" } } } }
    ]
});
```

- **`TransactionCanceledException`**: leia os motivos (`CancellationReasons`). O SDK **não** repete sozinho.
- A transação cancelada por condição **também** consome capacidade.
- Uma transação não pode tocar o **mesmo item duas vezes**.

---

## 9. Dica de arquitetura (DDD + Ports & Adapters)

```
Caso de uso ──► [Port: IPedidoRepository] ──► [Adapter: DynamoPedidoRepository] ──► DynamoDB
     │                                                    │
     └── testes xUnit com um fake                         └── traduz ConditionalCheckFailedException
                                                              para uma exceção do domínio
```

O domínio não conhece `AttributeValue` nem exceções da AWS. Um **aggregate** com seus filhos combina bem com uma item collection: PK = `PEDIDO#123`, SK = `CABECALHO`, `ITEM#1`, `ITEM#2`. Uma única Query traz o agregado inteiro.

> **Single-table design:** guardar vários tipos de entidade na mesma tabela, com chaves genéricas (`PK`, `SK`), para ler tudo em uma Query.

| API no .NET | Nível | Quando |
|---|---|---|
| `AmazonDynamoDBClient` | Baixo: controle total | Condições, transações, desempenho |
| `DynamoDBContext` | Alto: mapeia classes | CRUD rápido, versão automática |
| Document model (`Table`) | Médio: documentos | Itens sem classe fixa |

---

## 10. TTL

- Atributo do tipo **Number** com **epoch em segundos**. Se for texto ou milissegundos, não funciona como esperado.
- **Não gasta WCU** e não custa nada.
- Até ser apagado, o item vencido **ainda aparece** nas leituras. Filtre: `ExpiraEm > :agora`.
- A exclusão aparece no **Streams** como feita pelo serviço. Dá para arquivar no S3 os itens vencidos.

```csharp
["ExpiraEm"] = new AttributeValue { N = DateTimeOffset.UtcNow.AddHours(2).ToUnixTimeSeconds().ToString() }
```

---

## 11. Streams

**Um diário com toda mudança, em ordem por item, guardado por 24 h.**

| View type | Contém | Use quando |
|---|---|---|
| `KEYS_ONLY` | Só as chaves | Basta saber o que mudou |
| `NEW_IMAGE` | Como ficou | Atualizar busca ou cache |
| `OLD_IMAGE` | Como era | Arquivar o que foi apagado |
| `NEW_AND_OLD_IMAGES` | Antes e depois | **Comparar** |

- Aciona **Lambda** por event source mapping. A **execution role** precisa ler o stream.
- Máximo recomendado: **2 consumidores por shard**. Precisa de mais? Use uma Lambda que publica no **SNS ou EventBridge**, ou **Kinesis Data Streams for DynamoDB**.
- O view type não muda depois de criado: desative o stream e crie outro.
- A entrega é *at least once*: a função precisa ser **idempotente**.
- **Transactional outbox:** grave o pedido no DynamoDB e deixe o Streams publicar o evento. Evita "gravou no banco, mas não enviou a mensagem".

---

## 12. DAX

| Pergunta | Resposta |
|---|---|
| O que é? | Cache em memória para DynamoDB, com a **mesma API** |
| Ganho | De milissegundos para **microssegundos** |
| Onde fica? | Em um cluster na sua **VPC** |
| Escrita | **Write-through**: grava na tabela e no cache |
| Dois caches | **Item cache** (Get) e **query cache** (Query e Scan), independentes |
| Não ajuda em | Leitura **forte**, carga só de escrita |

> 💡 Gravar um item atualiza o item cache, mas **não** o query cache. Uma Query pode vir velha até o TTL vencer.

**DAX ou ElastiCache?** Cache do DynamoDB com pouca mudança de código → DAX. Resultado calculado, sessão ou dados de várias fontes → ElastiCache.

---

## 13. Segurança, backup e várias regiões

| Tema | Decore |
|---|---|
| Criptografia em repouso | **Sempre ligada.** Padrão: chave AWS owned. Pode usar AWS managed ou customer managed |
| Acesso privado na VPC | **Gateway endpoint**, sem custo adicional |
| Usuário vê só as suas linhas | Condição **`dynamodb:LeadingKeys`** |
| Usuário vê só alguns atributos | Condição **`dynamodb:Attributes`** |
| Backup contínuo | **PITR**, até 35 dias. Restaura em uma **tabela nova** |
| Várias regiões ativas | **Global tables** |

```json
{
  "Effect": "Allow",
  "Action": ["dynamodb:GetItem", "dynamodb:Query", "dynamodb:PutItem"],
  "Resource": "arn:aws:dynamodb:sa-east-1:111122223333:table/Perfis",
  "Condition": { "ForAllValues:StringEquals": {
    "dynamodb:LeadingKeys": ["${cognito-identity.amazonaws.com:sub}"] } }
}
```

Com essa policy, o app acessa o DynamoDB **direto**, com credenciais do Cognito Identity Pool, e cada usuário só enxerga a própria PK. Repare que `Scan` não está na lista.

**Global tables:** no modo padrão, a replicação leva cerca de 1 segundo e, em conflito, **vence a última escrita** (*last writer wins*).

---

## 14. Comandos que ajudam

```bash
# Criar com chave composta e on-demand
aws dynamodb create-table --table-name Pedidos \
  --attribute-definitions AttributeName=ClienteId,AttributeType=S AttributeName=DataPedido,AttributeType=S \
  --key-schema AttributeName=ClienteId,KeyType=HASH AttributeName=DataPedido,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

# Ver quanto uma consulta gastou
aws dynamodb query --table-name Pedidos \
  --key-condition-expression "ClienteId = :c" \
  --expression-attribute-values '{":c":{"S":"C1"}}' \
  --return-consumed-capacity TOTAL

# Ligar TTL
aws dynamodb update-time-to-live --table-name Sessoes \
  --time-to-live-specification "Enabled=true,AttributeName=ExpiraEm"
```

> Na API, PK é **HASH** e SK é **RANGE**. Você só declara em `attribute-definitions` os atributos usados em **chaves** (da tabela ou de índices). Os outros são livres.

---

## 15. Erros: repetir ou não?

| Erro | Repetir? | O que fazer |
|---|---|---|
| `ProvisionedThroughputExceededException` | ✅ com backoff | Hot key? Capacidade? GSI? |
| `ThrottlingException`, `RequestLimitExceeded` | ✅ com backoff | Reduzir o ritmo, pedir quota |
| 500 e 503 | ✅ | Em escrita simples, confira antes se gravou |
| `ConditionalCheckFailedException` | ❌ | Reler e decidir |
| `ValidationException` | ❌ | Corrigir a requisição |
| `ResourceNotFoundException` | ❌ | Tabela, região ou conta errada |
| `AccessDeniedException` | ❌ | IAM ou KMS |
| `TransactionCanceledException` | Depende | Conflito: sim. Condição: não |
| `ItemCollectionSizeLimitExceededException` | Reduza os dados antes | Passou de 10 GB na PK, em tabela com **LSI** |

### Sintoma → causa → solução

| Sintoma | Causa | Solução |
|---|---|---|
| Throttling com tabela ociosa | Hot partition | Outra PK, sharding, cache |
| Escrita sofre throttling e há GSI | GSI sem WCU | Aumentar a WCU do GSI |
| Query traz dados incompletos | Página de 1 MB | `LastEvaluatedKey` |
| Batch "perdeu" itens | Não tratou `UnprocessedItems` | Repetir só eles, com backoff |
| Dado recém-gravado não aparece | Leitura eventual ou GSI | `ConsistentRead` na tabela |
| Sessão vencida ainda funciona | TTL atrasado | Conferir a data no código |
| Contador maior que o real | Retry de contador atômico | Condição ou transação |
| Custo de leitura alto | Scan | GSI + Query |

---

## 16. 🪤 PEGADINHAS DE PROVA

1. **Filtro não economiza RCU.** Só a chave economiza.
2. `ProjectionExpression` também não economiza.
3. **GSI nunca** tem leitura forte.
4. **LSI só na criação** da tabela.
5. GSI sem WCU **trava a tabela**.
6. Leitura = **4 KB**. Escrita = **1 KB**. Não troque.
7. "Por minuto" → divida por 60.
8. Eventual ÷ 2. Transacional × 2.
9. `PutItem` troca o item **inteiro**.
10. `BatchWriteItem` não faz update nem aceita condição.
11. Batch pode falhar **em parte**, mesmo com HTTP 200.
12. Contador atômico não é idempotente.
13. Condição que falha também gasta WCU.
14. TTL em **segundos**, e a exclusão **atrasa**.
15. DAX não ajuda em leitura forte.
16. Streams guarda só **24 h**. Precisa de mais? Kinesis.
17. Item de no máximo **400 KB**. Maior: S3 + referência.
18. Aumentar a RCU da tabela não conserta hot partition.
19. `GetItem` exige a chave **completa** (PK **e** SK, se houver).
20. PITR restaura em **tabela nova**, não por cima.

---

## 17. 📝 Mini simulado (tente antes de abrir a resposta)

**1.** Uma aplicação faz 60 leituras eventualmente consistentes por segundo de itens de 11 KB. Quantas RCUs?

A. 180
B. 60
C. 90
D. 165

<details><summary>Resposta</summary>

**C.** 11→12 KB = 3 × 60 = 180, ÷ 2 = 90. **A** é a leitura forte. **B** esquece o tamanho. **D** não arredonda.
</details>

**2.** Uma Query lê 80 itens de 300 bytes da mesma partition key com leitura forte. Quantas RCUs ela consome, aproximadamente?

A. 6
B. 80
C. 24
D. 1

<details><summary>Resposta</summary>

**A.** 80 × 300 = 24.000 bytes ≈ 23,4 KB → 24 KB ÷ 4 = 6. A Query soma tudo e arredonda no fim. **B** seria com GetItem item a item.
</details>

**3.** Um fórum tem a tabela com PK `ForumId` e SK `TopicoId`. É preciso listar os tópicos de um fórum por **data**, com **leitura fortemente consistente**. A tabela ainda não foi criada. O que usar?

A. GSI com PK `Data`
B. Scan com filtro
C. DAX
D. LSI com SK `Data`

<details><summary>Resposta</summary>

**D.** Mesma PK, outra ordenação e leitura forte. **A** não tem leitura forte e mistura fóruns. **B** lê tudo. **C** não muda a ordenação.
</details>

**4.** Um e-commerce vende o último item do estoque para dois clientes ao mesmo tempo. Qual é a correção mais simples?

A. Ler com `ConsistentRead` antes de gravar
B. `UpdateItem` com a condição `Estoque >= :qtd`
C. Aumentar a WCU
D. `BatchWriteItem`

<details><summary>Resposta</summary>

**B.** A checagem e a escrita são uma operação só. **A** deixa espaço entre ler e gravar. **C** não trata concorrência. **D** não aceita condição.
</details>

**5.** Uma tabela guarda votos com PK `CandidatoId`. São só 3 candidatos e milhares de votos por segundo, com throttling. Como escalar as escritas?

A. Ativar DAX
B. Criar um GSI por candidato
C. Acrescentar um sufixo aleatório à PK e somar os resultados na leitura
D. Trocar para leituras eventuais

<details><summary>Resposta</summary>

**C.** Write sharding espalha a escrita. **A** e **D** tratam leitura. **B** acrescenta mais escrita.
</details>

**6.** Uma importação usa `BatchWriteItem`, recebe HTTP 200, mas faltam itens na tabela. Por quê?

A. O batch é transacional e foi desfeito
B. O TTL apagou os itens
C. Os itens estão em outro índice
D. Itens voltaram em `UnprocessedItems` e não foram reenviados

<details><summary>Resposta</summary>

**D.** Reenvie só esses, com exponential backoff. **A** é falso. **B** não age na hora. **C** não faz sentido: os itens ficam na tabela.
</details>

**7.** Uma transferência debita uma conta e credita outra, em itens diferentes. Nenhuma das duas pode acontecer sozinha. O que usar?

A. `TransactWriteItems`
B. Dois `UpdateItem` em sequência
C. `BatchWriteItem`
D. Streams com Lambda para o crédito

<details><summary>Resposta</summary>

**A.** Tudo ou nada. **B** pode parar no meio. **C** não é atômico nem atualiza. **D** credita depois, sem atomicidade.
</details>

**8.** Um app precisa dos **10 pedidos mais recentes** de um cliente. PK `ClienteId`, SK `DataPedido`. Qual é a forma mais eficiente?

A. Scan com filtro e ordenação no código
B. Query com `ScanIndexForward = false` e `Limit = 10`
C. Query sem limite e ordenação no código
D. BatchGetItem com 10 datas

<details><summary>Resposta</summary>

**B.** Lê só 10 itens, do fim para o começo. **A** lê a tabela. **C** lê o histórico todo. **D** exige conhecer as datas.
</details>

**9.** Um sistema de suporte quer listar apenas chamados **abertos**, 1% do total, com o menor custo. O que fazer?

A. Scan com `FilterExpression` em `Status`
B. GSI com PK `Status` e projeção `ALL`
C. GSI esparso sobre um atributo que só existe nos chamados abertos
D. LSI criado agora na tabela existente

<details><summary>Resposta</summary>

**C.** O índice só contém os abertos. **A** lê tudo. **B** indexa todos os chamados e tem PK de baixa cardinalidade. **D** não é possível.
</details>

**10.** Cada usuário logado pelo Cognito deve acessar o DynamoDB direto do app e ver só os próprios itens. Como garantir?

A. Filtrar no aplicativo
B. Criar uma tabela por usuário
C. Usar API key
D. Condição `dynamodb:LeadingKeys` com a identidade do Cognito

<details><summary>Resposta</summary>

**D.** O IAM compara a PK com a identidade. **A** pode ser burlado. **B** não escala. **C** não identifica o usuário no DynamoDB.
</details>

**11.** Sessões expiram em 30 minutos e usam TTL. Auditores notaram que sessões vencidas ainda são aceitas. Qual é a correção?

A. Verificar o horário de expiração na leitura
B. Reduzir o TTL para 1 minuto
C. Ativar Streams
D. Gravar o TTL em milissegundos

<details><summary>Resposta</summary>

**A.** A exclusão não é imediata. **B** não muda o atraso e derruba sessões válidas. **C** só avisa depois da exclusão. **D** quebra o TTL.
</details>

**12.** Uma promoção faz milhares de leituras por segundo do **mesmo produto**, com throttling. A leitura pode ter alguns segundos de atraso. Qual é a solução com menos mudança de código?

A. Write sharding
B. DAX
C. LSI
D. Leituras transacionais

<details><summary>Resposta</summary>

**B.** Atende do cache com a mesma API. **A** trata escrita. **C** não espalha a leitura. **D** dobra o custo.
</details>

**13.** Uma função chama `UpdateItem` para somar 1 a um contador de **créditos pagos**. Após falhas de rede, alguns clientes têm créditos a mais. Por quê, e o que fazer?

A. O DynamoDB perdeu escritas. Usar leitura forte
B. O item passou de 400 KB. Dividir
C. O retry repetiu a soma. Usar transação com token de idempotência ou uma condição
D. O Streams duplicou a escrita. Desligar

<details><summary>Resposta</summary>

**C.** O contador atômico não é idempotente. **A**, **B** e **D** não explicam créditos **a mais**.
</details>

**14.** Uma tabela provisionada com GSI sofre throttling de escrita, embora consuma 30% da WCU. **(Escolha 2 causas possíveis)**

A. O GSI tem WCU insuficiente
B. As leituras são eventuais
C. O TTL está desligado
D. As escritas se concentram em poucas partition keys
E. A tabela usa criptografia

<details><summary>Resposta</summary>

**A e D.** Índice atrasado e hot partition. **B**, **C** e **E** não limitam a escrita.
</details>

**15.** Após criar um pedido, o sistema deve publicar um evento para outros serviços, sem risco de gravar e não publicar. **(Escolha 2)**

A. Gravar o pedido e depois chamar o SNS na mesma função
B. Ativar DynamoDB Streams na tabela
C. Fazer Scan a cada 5 minutos
D. Usar uma Lambda acionada pelo stream para publicar o evento
E. Ativar PITR

<details><summary>Resposta</summary>

**B e D.** Se gravou, o evento está no stream. **A** pode falhar entre as duas chamadas. **C** é caro e atrasado. **E** é backup.
</details>

**Meu resultado:** ____ / 15

---

## 18. 🧠 Resumo de 1 minuto (flashcards)

- **RCU** 4 KB forte, 2 eventuais · **WCU** 1 KB · transação **× 2**
- **Item** 400 KB · **página** 1 MB · **partição** 3.000 / 1.000
- **Batch** 100 lê, 25 grava · **transação** 100 itens
- **Query** usa a chave · **Scan** lê tudo · **filtro** não economiza
- **LSI** mesma PK, só na criação, leitura forte · **GSI** outra PK, a qualquer hora, só eventual
- **GSI sem WCU** trava a tabela · **sparse index** = só itens com o atributo
- **Não sobrescrever** `attribute_not_exists` · **concorrência** versão + condição
- **Contador atômico** rápido, não idempotente
- **Tudo ou nada** `TransactWriteItems` (token de 10 min)
- **TTL** Number, epoch em segundos, atrasa, grátis
- **Streams** 24 h · antes e depois = `NEW_AND_OLD_IMAGES`
- **DAX** microssegundos, só eventual, mesma API
- **Hot partition** alta cardinalidade, sharding, cache
- **Só as minhas linhas** `dynamodb:LeadingKeys`
- **Backup** PITR 35 dias, em tabela nova

---

## ✍️ Minhas anotações

-
-
-
-
-

| O que errei | O que pensei | O certo |
|---|---|---|
| | | |
| | | |
| | | |

---

### Fontes oficiais consultadas

- [Limites](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html) · [Quotas](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html) · [Capacidade](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html) · [On-demand](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html) · [Burst e adaptive](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/burst-adaptive-capacity.html)
- [Partition key](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html) · [Condições de chave](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html) · [Índices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html) · [GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
- [Itens e condições](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) · [Transações](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) · [Erros](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Programming.Errors.html) · [Condições IAM](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/specifying-conditions.html)
- [TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) · [Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html) · [DAX](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.concepts.html) · [PITR](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html) · [Global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html)
