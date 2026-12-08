# Respostas 02 — Amazon DynamoDB

Abra só depois de responder o [02-dynamodb.md](02-dynamodb.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | B | C | B | A | D | A | C | D | A | B | A e B | C |

### 1. Resposta: B

- ❌ **A.** Considera só a tabela e esquece que o GSI também grava.
- ✅ **B.** 1,5 KB arredonda para 2. São 2 × 10 = 20 na tabela e mais 20 no GSI.
- ❌ **C.** Ignora o tamanho do item e o índice.
- ❌ **D.** Usa 1,5 sem arredondar para cima.

> 🪤 **Onde o povo erra:** Esquecer que **cada GSI é outra gravação**, paga à parte e com a própria capacidade.

### 2. Resposta: C

- ❌ **A.** É o valor para leitura fortemente consistente.
- ❌ **B.** Calcula sobre os 8 KB devolvidos, depois do filtro.
- ✅ **C.** 1.024 KB ÷ 4 = 256 para leitura forte, ÷ 2 = 128. Conta o que foi lido.
- ❌ **D.** Calcula os 8 KB com leitura forte.

> 🪤 **Onde o povo erra:** Calcular sobre o que **voltou**. A cobrança é sobre o que foi **lido**, antes do filtro.

### 3. Resposta: B

- ❌ **A.** Com `Limit = 10`, parou por causa do limite de itens.
- ✅ **B.** Leu 10, aplicou o filtro e sobraram 2. Continue com `LastEvaluatedKey`.
- ❌ **C.** Se fosse assim, viriam 10.
- ❌ **D.** Pode atrasar uma escrita recente, mas não centenas de itens.

> 🪤 **Onde o povo erra:** Ler `Limit` como o `TOP 10` do SQL. No DynamoDB, é "**avalie** 10", não "devolva 10".

### 4. Resposta: A

- ✅ **A.** A condição é avaliada sobre o item com a **mesma chave completa**.
- ❌ **B.** Pode. É a forma comum de evitar sobrescrita.
- ❌ **C.** As chaves completas são diferentes. P1 fica intacto.
- ❌ **D.** A condição não procura em outros itens da mesma partition key.

> 🪤 **Onde o povo erra:** Pensar na condição como um `WHERE` na tabela. Ela enxerga **um único item**: o da chave que você está gravando.

### 5. Resposta: D

- ❌ **A.** A capacidade de leitura não controla a replicação.
- ❌ **B.** O GSI não aceita leitura forte. A chamada dá erro.
- ❌ **C.** O cache pode até aumentar o atraso.
- ✅ **D.** A leitura forte funciona na tabela e nos LSIs.

> 🪤 **Onde o povo erra:** Tentar "ligar" a consistência forte no GSI. Ela **não existe** ali, com nenhuma configuração.

### 6. Resposta: A

- ✅ **A.** O limite de 10 GB por item collection existe em tabelas com LSI.
- ❌ **B.** Isso geraria erro de validação de tamanho do item.
- ❌ **C.** Seria um erro de throughput, e não de tamanho.
- ❌ **D.** Esse limite aparece na criação, não em gravações.

> 🪤 **Onde o povo erra:** Confundir três limites: **400 KB** por item, **10 GB** por PK com LSI e **1.000 WCU** por partição.

### 7. Resposta: C

- ❌ **A.** Nesse caso, o `GetItem` também seria afetado.
- ❌ **B.** O DAX é write-through: grava na tabela também.
- ✅ **C.** A escrita atualiza o item cache. O query cache só muda quando o TTL vence.
- ❌ **D.** Com leitura eventual, ela usa o query cache.

> 🪤 **Onde o povo erra:** Imaginar o DAX como um cache único que "sabe" quais consultas contêm o item.

### 8. Resposta: D

- ❌ **A.** As exclusões do TTL não consomem WCU.
- ❌ **B.** Escala. O problema é a velocidade do salto.
- ❌ **C.** Auto scaling é do modo provisioned.
- ✅ **D.** O on-demand absorve de imediato até o dobro do pico anterior. Para saltos maiores, aqueça a tabela antes.

> 🪤 **Onde o povo erra:** Achar que on-demand nunca sofre throttling. Ele tem limites de **aceleração** e **por partição**.

### 9. Resposta: A

- ✅ **A.** Um só leitor no stream e, no EventBridge, uma regra por equipe.
- ❌ **B.** GSI é para consultas e não avisa mudanças.
- ❌ **C.** A tabela tem um único stream.
- ❌ **D.** O recomendado é no máximo 2 leitores por shard. Mais que isso pode causar throttling.

> 🪤 **Onde o povo erra:** Tratar o Streams como tópico de publicação. Ele aceita **poucos** leitores, e o fan-out vem depois.

### 10. Resposta: B

- ❌ **A.** Funciona com chave simples ou composta.
- ✅ **B.** Com `ForAllValues`, uma chave ausente resulta em verdadeiro. Retire `Scan` ou exija a presença da chave.
- ❌ **C.** Isso limita colunas, não linhas.
- ❌ **D.** A permissão fica na role usada pelo usuário, não no User Pool.

> 🪤 **Onde o povo erra:** Confiar só na condição e esquecer de olhar **quais ações** estão permitidas.

### 11. Resposta: A e B

- ✅ **A.** A exportação não consome a capacidade de leitura da tabela.
- ✅ **B.** Espalha o consumo ao longo do tempo.
- ❌ **C.** O filtro não reduz a leitura.
- ❌ **D.** Acelera e concentra ainda mais o consumo.
- ❌ **E.** Dobra o consumo.

> 🪤 **Onde o povo erra:** Escolher parallel scan por ser "mais rápido". A pergunta era sobre **impacto**, não sobre velocidade.

### 12. Resposta: C

- ❌ **A.** Esquece que a leitura transacional custa o dobro.
- ❌ **B.** Soma os 25 KB e arredonda no fim, como se fosse uma Query.
- ✅ **C.** 5 KB arredonda para 8 KB = 2 unidades. 2 × 5 itens × 2 (transação) = 20.
- ❌ **D.** Usa a regra de leitura eventual.

> 🪤 **Onde o povo erra:** Somar os tamanhos antes de arredondar. Isso só vale para **Query e Scan**. Em Get, Batch e transação, arredonde **item a item**.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| FilterExpression | KeyConditionExpression | Descarta depois de pagar × lê só o necessário |
| `Limit` | `TOP` do SQL | Itens avaliados × itens devolvidos |
| LSI | GSI | Leitura forte, criado com a tabela × só eventual, a qualquer hora |
| Query (custo) | GetItem (custo) | Soma e arredonda × arredonda item a item |
| 400 KB | 10 GB | Por item × por partition key com LSI |
| Hot partition | Falta de capacidade | Muda a chave × aumenta a capacidade |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 12 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 10?** Releia o tema em [dia-2-dynamodb.md](../aprofundados/dia-2-dynamodb.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html>
- <https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html>
- <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html>
- <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.consistency.html>
- <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html>
