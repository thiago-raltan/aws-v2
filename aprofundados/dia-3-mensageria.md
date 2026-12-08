# Aprofundado do Dia 3 — SQS, SNS, EventBridge e Kinesis (o que você PRECISA levar decorado)

> **Leia no lugar da Parte B do [dia-3.md](../dias/dia-3.md).** API Gateway (Parte A) e containers (Parte C) continuam lá.
> Exemplos em C# · Limites conferidos na documentação oficial em 07/12/2026.
>
> **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª · Na 2ª, leia tabelas e pegadinhas. Na 3ª, só o resumo final.

---

## 1. Por que mensageria existe

```
Acoplado      API ──► Pagamento ──► Estoque ──► E-mail     um cai, o pedido falha
Desacoplado   API ──► [mensagem] ──► cada serviço no seu tempo
```

### Analogia: quatro jeitos de dar um recado

| Serviço | É como... | Ideia |
|---|---|---|
| **SQS** | A fila de pedidos da cozinha | Cada pedido é feito por **um** cozinheiro |
| **SNS** | O alto-falante da loja | Todos ouvem, **na hora**. Quem não estava, perdeu |
| **EventBridge** | A central de triagem dos correios | Lê o conteúdo e manda para o lugar **certo** |
| **Kinesis** | A esteira da fábrica, com câmera gravando | Passa sem parar, vários observam, e dá para **voltar a fita** |

---

## 2. ⭐ Qual escolher? (CAI MUITO)

| | **SQS** | **SNS** | **EventBridge** | **Kinesis Data Streams** |
|---|---|---|---|---|
| Modelo | Consumidor puxa | Empurra | Empurra por regra | Consumidor puxa |
| Quem recebe | **Um** consumidor por mensagem | **Todos** os assinantes | Quem casa com a regra | **Todos** os consumidores, cada um no seu ritmo |
| Some depois de ler? | Sim, quando você apaga | Não armazena | Não armazena (exceto archive) | **Não.** Fica até vencer a retenção |
| Ler de novo | ❌ | ❌ | ✅ com archive | ✅ |
| Ordem | FIFO, por grupo | FIFO, por grupo | Não garantida | Por **partition key** |
| Você gerencia | Nada | Nada | Nada | Shards (ou on-demand) |

### Árvore de decisão

```
Vários leitores independentes + reler dados + fluxo contínuo?  → Kinesis Data Streams
Só entregar o fluxo em S3/Redshift/OpenSearch?                 → Data Firehose
Filtrar por conteúdo, eventos da AWS ou de SaaS, agendar?      → EventBridge
Avisar vários ao mesmo tempo, simples?                         → SNS
Avisar vários SEM PERDER nada?                                 → SNS + SQS (fan-out)
Guardar trabalho para alguém processar depois?                 → SQS
Várias etapas com decisão e espera?                            → Step Functions
```

---

## 3. 🔢 TABELA DE NÚMEROS — decore esta seção

### SQS

| Item | Valor | Como lembrar |
|---|---|---|
| Tamanho da mensagem | Clássico **256 KB**, atual **1 MB**, incluindo atributos | Maior → S3 |
| Retenção | Padrão **4 dias**, de 1 min a **14 dias** | "4 até 14" |
| **Visibility timeout** | Padrão **30 s**, de 0 a **12 h** | "meio minuto a meio dia" |
| Long polling | Até **20 s** | |
| Delay (atraso) | Até **15 min** | |
| Lote | **10** mensagens | |
| Atributos por mensagem | **10** | |
| Em processamento (in flight) | Cerca de **120.000** | |
| FIFO | **300** operações/s, **3.000** msg/s em lote. Mais com **high throughput** | "300, vezes 10" |
| Deduplicação FIFO | **5 min** | |

### SNS e EventBridge

| Item | Valor |
|---|---|
| Mensagem SNS | Padrão **256 KB**, configurável até **1 MB** (só para SQS, Lambda e Firehose) |
| Retry do SNS para SQS e Lambda | Mais de 100 mil tentativas em **23 dias** |
| Evento do EventBridge | Clássico **256 KB**, atual **1 MB** por requisição |
| Entradas por `PutEvents` | **10** |
| Destinos por regra | **5** |
| Retry do EventBridge | **24 h e até 185 vezes** |

### Kinesis

| Item | Valor |
|---|---|
| Escrita por shard | **1 MB/s ou 1.000 registros/s** |
| Leitura por shard | **2 MB/s**, dividida entre todos, e 5 leituras/s |
| Enhanced fan-out | **2 MB/s por consumidor**, cerca de **70 ms** |
| Registro | Clássico **1 MB**, atual **10 MB** |
| Retenção | Padrão **24 h**, até **365 dias** |
| Firehose: buffer | **60 a 900 s** |

---

## 4. SQS em detalhes (CAI MUITO)

### 4.1 O ciclo de uma mensagem

```
Producer ─SendMessage─► [FILA] ─ReceiveMessage─► Consumer
                           ▲                        │
                           │   invisível por 30 s   ├─ sucesso ──► DeleteMessage (some)
                           └────────────────────────┴─ não apagou ► volta a aparecer
```

- **Receber não apaga.** Só `DeleteMessage`, com o **ReceiptHandle** (que muda a cada recebimento).
- Por isso a entrega é ***at least once***: a mesma mensagem pode vir de novo. Seu código precisa ser **idempotente**.

### 4.2 Visibility timeout

| Problema | Ajuste |
|---|---|
| Processa em dobro | **Aumente**: deve ser maior que o tempo de processamento |
| Consumidor morre e a mensagem demora a voltar | **Diminua** |
| Tempo de processamento varia muito | Comece curto e estenda com **`ChangeMessageVisibility`** (um "ainda estou trabalhando") |
| Quer devolver logo | `ChangeMessageVisibility` com **0** |
| Consumidor é Lambda | Fila com **≥ 6 × timeout da função** |

### 4.3 Short x long polling

| | Short (padrão) | **Long** |
|---|---|---|
| `WaitTimeSeconds` | 0 | 1 a **20** |
| Consulta | Parte dos servidores: pode vir vazio **mesmo havendo mensagem** | Todos |
| Custo | Maior | **Menor** |

Configure na fila (`ReceiveMessageWaitTimeSeconds`) ou em cada chamada.

### 4.4 Standard x FIFO

| | **Standard** | **FIFO** |
|---|---|---|
| Vazão | Praticamente ilimitada | Limitada por partição |
| Ordem | Melhor esforço | Garantida **por `MessageGroupId`** |
| Duplicatas | Possíveis | Evitadas em 5 min |
| Nome | Qualquer | Termina em **`.fifo`** |
| Atraso por mensagem | ✅ | ❌ só na fila inteira |

**`MessageGroupId`** define quem espera quem:

```
Grupo A: A1 → A2 → A3     um por vez, em ordem
Grupo B: B1 → B2          em paralelo com o grupo A
```

- Um grupo só → tudo em série, lento. Um grupo por **cliente ou conta** → ordem e paralelismo.
- Uma mensagem com erro **segura o grupo dela**, não os outros.

**`MessageDeduplicationId`**: mesmo ID em até 5 minutos = aceita, mas não entrega de novo. Alternativa: ligar **content-based deduplication**, que usa o hash do corpo.

> 💡 Uma fila standard **não pode** ser convertida em FIFO. Crie outra.

> **Novidade (fair queues):** em fila **standard**, o `MessageGroupId` serve para identificar o cliente e evitar que um só cliente barulhento atrase os demais. Ali, ele **não** garante ordem.

### 4.5 DLQ

```
Fila ──► falhou maxReceiveCount vezes ──► DLQ ──► alarme + investigação ──► redrive (volta)
```

- Configurada com **redrive policy** na fila de **origem**. Mesma conta e mesma região.
- DLQ de FIFO é **FIFO**. DLQ de standard é **standard**.
- `maxReceiveCount` = 1 manda para a DLQ na primeira falha, qualquer que seja. Com Lambda, use pelo menos **5**.
- 💥 **Retenção:** em fila standard, o relógio **não zera** ao ir para a DLQ. Se a mensagem já tem 3 dias e a DLQ guarda 4, sobra 1. Dê à DLQ retenção **maior** (14 dias).
- Alarme certo: **`ApproximateNumberOfMessagesVisible` > 0** na DLQ.

### 4.6 Mensagem grande: padrão claim check

```
Producer ──► S3 (arquivo) ──► SQS (só a chave) ──► Consumer ──► S3 (baixa)
```

A **Extended Client Library** faz isso sozinha, até 2 GB. Analogia: a ficha da chapelaria.

### 4.7 Segurança

- **Queue policy** (resource-based): permite que **SNS, S3, EventBridge** ou **outra conta** gravem na fila.
- Criptografia: **SSE-SQS** (chaves do SQS) ou **SSE-KMS** (suas chaves). Cifra o **corpo**, não os atributos. Não ponha segredo em atributo.
- Com SSE-KMS e SNS ou S3 gravando na fila, a **key policy** precisa liberar esse serviço. Isso exige uma chave **customer managed**.

### 4.8 Código: consumidor em .NET (Worker Service)

```csharp
public class PedidoWorker(IAmazonSQS sqs, IProcessarPedido useCase, ILogger<PedidoWorker> log) : BackgroundService
{
    private const string Url = "https://sqs.sa-east-1.amazonaws.com/111122223333/pedidos";

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var r = await sqs.ReceiveMessageAsync(new ReceiveMessageRequest
            {
                QueueUrl = Url, MaxNumberOfMessages = 10, WaitTimeSeconds = 20
            }, ct);

            foreach (var m in r.Messages ?? [])
            {
                try
                {
                    await useCase.ExecutarAsync(JsonSerializer.Deserialize<Pedido>(m.Body)!, ct);
                    await sqs.DeleteMessageAsync(Url, m.ReceiptHandle, ct);   // só após o sucesso
                }
                catch (Exception ex)
                {
                    // não apaga: volta após o visibility timeout e, no limite, vai para a DLQ
                    log.LogError(ex, "Falha na mensagem {Id}", m.MessageId);
                }
            }
        }
    }
}
```

O worker é só um **adapter de entrada**. A regra fica no caso de uso, testável com xUnit.

### 4.9 Métricas

| Métrica | Diz |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Acúmulo. Base para **escalar** consumidores |
| `ApproximateAgeOfOldestMessage` | **Atraso** do processamento |
| `ApproximateNumberOfMessagesNotVisible` | Em processamento agora |
| `NumberOfEmptyReceives` | Alto? Ligue o long polling |

---

## 5. SNS em detalhes

**Tópico → assinaturas (subscriptions).** Destinos: SQS, Lambda, Firehose, HTTP/S, e-mail, SMS, push.

### 5.1 Fan-out com SQS

```
                 ┌─► SQS estoque ─► Lambda
Pedido ─► SNS ───┼─► SQS fiscal  ─► ECS
                 └─► Firehose    ─► S3 (histórico)
```

**Por que não SNS direto no serviço?** Com a fila no meio, cada um tem seu ritmo, seu retry e sua DLQ. Entrou um serviço novo? Só criar outra fila, **sem mexer no produtor**.

### 5.2 Filter policy

Por padrão, cada assinante recebe **tudo**. Com filtro, recebe só o que interessa. Pode olhar os **atributos** da mensagem ou o **corpo** (JSON).

```json
{ "tipo": ["PedidoCancelado"], "valor": [{ "numeric": [">=", 500] }] }
```

```csharp
await sns.PublishAsync(new PublishRequest
{
    TopicArn = topico,
    Message = JsonSerializer.Serialize(evento),
    MessageAttributes = new()
    {
        ["tipo"] = new MessageAttributeValue { DataType = "String", StringValue = "PedidoCancelado" },
        ["valor"] = new MessageAttributeValue { DataType = "Number", StringValue = "750" }
    }
});
```

### 5.3 O que mais cai

| Tema | Decore |
|---|---|
| **Raw message delivery** | Entrega o corpo puro, sem o envelope do SNS |
| **DLQ do SNS** | Fica na **assinatura**, não no tópico. Guarda o que não foi **entregue** |
| Retry personalizado | Só para **HTTP/S** |
| **SNS FIFO** | Entrega em filas SQS (FIFO ou standard). **Não** entrega em e-mail, SMS nem HTTP |
| Assinatura HTTP ou e-mail | Precisa ser **confirmada** |

> 💡 **DLQ do SNS x DLQ do SQS:** a do SNS recebe o que **não chegou** ao destino. A do SQS recebe o que chegou, mas **não foi processado**.

---

## 6. EventBridge em detalhes

### 6.1 As peças

| Peça | O que faz |
|---|---|
| **Event bus** | Canal. *default* (eventos da AWS), *custom* (seus), *partner* (SaaS) |
| **Rule** | Padrão do evento + até 5 destinos |
| **Input transformer** | Muda o formato antes de entregar |
| **API destination** | Chama uma API HTTP externa, com autenticação |
| **Archive / replay** | Guarda e reenvia, para o **mesmo bus** |
| **Schema registry** | Catálogo de formatos. Gera classes para o seu código |
| **Pipes** | Origem → filtro → enriquecimento → destino, ponto a ponto |
| **Scheduler** | Agenda milhares de tarefas |

> **Novidade:** a AWS criou um novo tipo de *custom event bus*, com *subscribers*. O modelo com **regras e 5 destinos** agora aparece como **Classic** na documentação. Para a prova, estude o modelo de regras.

### 6.2 Formato e padrão

```json
{
  "source": "loja.pedidos",
  "detail-type": "PedidoCriado",
  "detail": { "pedidoId": "P1", "total": 1500, "canal": "app" }
}
```

```json
{
  "source": ["loja.pedidos"],
  "detail": {
    "total": [{ "numeric": [">", 1000] }],
    "canal": [{ "anything-but": "loja-fisica" }]
  }
}
```

Campos diferentes = **E**. Valores na mesma lista = **OU**. Operadores úteis: `prefix`, `suffix`, `numeric`, `exists`, `anything-but`.

### 6.3 Usos que aparecem na prova

| Cenário | Resposta |
|---|---|
| Avisar quando um deploy ou pipeline falhar | Regra no bus **default** → SNS |
| Agir quando uma EC2 mudar de estado | Regra no bus **default** → Lambda |
| Rodar uma Lambda às 2h, **horário de Brasília** | **Scheduler** com fuso horário |
| Lembrete único daqui a 3 dias | **Scheduler**, expressão `at(...)` |
| SQS → enriquecer → Step Functions, sem código de cola | **Pipes** |
| Outra conta enviar eventos | **Resource policy** no event bus |
| Reprocessar após corrigir um bug | **Archive + replay** |

**Scheduler:** `rate(5 minutes)`, `cron(0 2 * * ? *)` (6 campos) e `at(2026-12-20T09:00:00)`. Precisão de 60 segundos.

### 6.4 Falhas

```csharp
var r = await eb.PutEventsAsync(req);
if (r.FailedEntryCount > 0)                       // HTTP 200 pode ter falha parcial
    foreach (var e in r.Entries.Where(e => e.ErrorCode is not null))
        log.LogWarning("Evento recusado: {Codigo} {Msg}", e.ErrorCode, e.ErrorMessage);
```

Destino fora do ar: tenta por 24 h, até 185 vezes. Depois **descarta**, a menos que a regra tenha **DLQ** no destino.

> 💡 Regra criada e nada acontece? Confira, nesta ordem: o **padrão** casa com o evento? Está no **bus certo**? O destino tem **permissão** para o EventBridge?

### 6.5 SNS x EventBridge

| Prefira **SNS** | Prefira **EventBridge** |
|---|---|
| Milhares de assinantes | Roteamento por conteúdo rico |
| SMS, e-mail, push | Eventos de serviços AWS e SaaS |
| Latência mínima | Schema, replay, transformação |

---

## 7. Kinesis Data Streams em detalhes

### 7.1 Como funciona

```
Producers ─► [shard 1] ─► Consumer A (posição 120)
             [shard 2] ─► Consumer B (posição 87)     cada um com a sua posição
             └ a partition key escolhe o shard
```

- Mesma partition key → mesmo shard → **em ordem**. Ex.: `SensorId`.
- O registro recebe um **sequence number** dentro do shard.
- Ler **não apaga**.

### 7.2 Modos

| | **On-demand** | **Provisioned** |
|---|---|---|
| Shards | Automáticos | Você define |
| Use | Tráfego imprevisível, menos gestão | Tráfego estável, controle de custo |

### 7.3 Quantos shards?

```
Maior entre:   MB/s de entrada ÷ 1
               registros/s ÷ 1.000
               MB/s de saída TOTAL ÷ 2      (sem enhanced fan-out)
```

**Exemplo:** entram 6 MB/s em 4.000 registros/s, e 3 aplicações leem tudo (18 MB/s de saída).
Sem EFO: maior entre 6, 4 e 9 = **9 shards**. Com EFO, a leitura deixa de limitar: **6 shards**.

### 7.4 Consumidores

| Tipo | Vazão | Latência | Custo |
|---|---|---|---|
| **Compartilhado** (`GetRecords`) | 2 MB/s por shard para **todos** | Cerca de 200 ms com 1 consumidor, cresce com mais | Menor |
| **Enhanced fan-out** (`SubscribeToShard`) | 2 MB/s por shard **para cada um** | Cerca de 70 ms | Maior |

**KCL:** biblioteca que divide os shards entre workers, trata falhas e guarda o progresso (checkpoint) em uma tabela do **DynamoDB**, com uma linha por shard.

- **Um shard tem no máximo um worker** por aplicação. 4 shards e 6 workers = 2 parados.
- KCL lenta com erro de throughput? Pode ser a **tabela do DynamoDB** com pouca capacidade.
- Duas aplicações diferentes precisam de **nomes diferentes**, senão dividem a mesma tabela.

### 7.5 Resharding

| | Quando | Efeito |
|---|---|---|
| **Split** | Shard **quente** | 1 vira 2: mais vazão, mais custo |
| **Merge** | Shards **frios** | 2 viram 1: menos custo |

### 7.6 Escrever bem

- `PutRecords` (até 500 registros) é mais eficiente que `PutRecord`. 💥 Pode falhar **em parte**: confira `FailedRecordCount` e reenvie **só os que falharam**.
- `PutRecords` não garante a ordem entre os registros do lote. Ordem rígida por chave → `PutRecord` em sequência.
- `ProvisionedThroughputExceededException`: backoff, chave mais variada, split ou on-demand.

### 7.7 Lambda com Kinesis

- Um lote por shard ao mesmo tempo. Mais paralelismo: **`ParallelizationFactor`** (até 10).
- Erro **trava o shard**: `BisectBatchOnFunctionError`, `MaximumRetryAttempts`, `MaximumRecordAgeInSeconds` e on-failure destination.
- Atraso: métrica **`IteratorAge`** (na Lambda) ou `GetRecords.IteratorAgeMilliseconds` (no stream). Se passar da retenção, você **perde dados**.

---

## 8. Amazon Data Firehose

| | **Data Streams** | **Firehose** |
|---|---|---|
| Para | **Processar** com seu código | **Entregar** sem código |
| Latência | Milissegundos | Quase tempo real (buffer) |
| Guarda | 24 h a 365 dias | Não |
| Reler | ✅ | ❌ |
| Escala | Shards ou on-demand | Automática |
| Destinos | Qualquer um, via código | **S3, Redshift, OpenSearch, Splunk, Snowflake, HTTP** |

- Transforma com **Lambda** no caminho e converte para **Parquet**.
- Entrega por **tempo ou tamanho**, o que vier primeiro.
- Dupla comum: **Data Streams → Firehose → S3**. Processa em tempo real **e** arquiva.

---

## 9. Retry e falha: quem faz o quê

| Caminho | Quem repete | Para onde vai a falha |
|---|---|---|
| SQS → seu código | A fila, após o visibility timeout | DLQ **na fila** |
| SQS → Lambda | A fila | DLQ **na fila** |
| SNS → Lambda | SNS repete a entrega. A Lambda repete a **execução** 2 vezes | DLQ da assinatura / destination da função |
| EventBridge → destino | EventBridge, 24 h | DLQ **do destino na regra** |
| Kinesis → Lambda | Repete o lote e **trava o shard** | On-failure destination do event source mapping |

### Idempotência (a resposta para "processado duas vezes")

```csharp
// Registra o ID do evento. Se já existir, é repetição.
try
{
    await db.PutItemAsync(new PutItemRequest
    {
        TableName = "EventosProcessados",
        Item = new()
        {
            ["Id"] = new AttributeValue { S = evento.Id },
            ["ExpiraEm"] = new AttributeValue { N = DateTimeOffset.UtcNow.AddDays(7).ToUnixTimeSeconds().ToString() }
        },
        ConditionExpression = "attribute_not_exists(Id)"
    });
}
catch (ConditionalCheckFailedException) { return; }  // já processado
```

> Cuidado: se o processamento falhar **depois** desse registro, a repetição será ignorada. O ideal é gravar o ID e o resultado na **mesma transação**.

---

## 10. Sintoma → causa → solução

| Sintoma | Causa | Solução |
|---|---|---|
| Mensagem processada 2 vezes | Visibility timeout curto | Aumentar + idempotência |
| Mensagem some sem processar | Retenção venceu, ou apagou antes de processar | Mais retenção, apagar só no fim |
| `ReceiveMessage` vazio com fila cheia | Short polling, ou mensagens em processamento | Long polling |
| FIFO lenta | Poucos message groups | Mais grupos, lotes, high throughput |
| FIFO parada em um cliente | Mensagem com erro segura o grupo | DLQ com `maxReceiveCount` |
| SNS não chega à fila | Queue policy ou KMS | Liberar `sns.amazonaws.com` |
| Assinante recebe tudo | Sem filtro | Filter policy |
| Evento não aciona a regra | Padrão ou bus errado | Testar o padrão |
| Kinesis: throttling em 1 shard | Partition key repetida | Chave variada, split |
| Kinesis: consumidores lentos | Dividem 2 MB/s | Enhanced fan-out |
| `IteratorAge` sobe | Consumo mais lento que a entrada | Mais shards, paralelismo, retenção maior |
| Registros perdidos no `PutRecords` | Falha parcial ignorada | Reenviar os que falharam |

---

## 11. 🪤 PEGADINHAS DE PROVA

1. **Receber não apaga** no SQS.
2. Ler não apaga no Kinesis. É **outra** lógica.
3. Uma fila com 3 tipos de consumidor **divide** as mensagens. Para todos receberem tudo: **SNS + 3 filas**.
4. SNS **não guarda** mensagens.
5. FIFO ordena **dentro do grupo**.
6. FIFO não tem atraso **por mensagem**.
7. Fila standard não vira FIFO.
8. DLQ de FIFO precisa ser FIFO.
9. Retenção da DLQ deve ser **maior**: o relógio da standard não zera.
10. DLQ do SNS fica na **assinatura**.
11. Long polling economiza. Short polling pode vir vazio à toa.
12. Com Lambda: visibility ≥ **6 ×** timeout.
13. Delay máximo do SQS: **15 min**. Agendar para dias? **EventBridge Scheduler** ou Step Functions.
14. `PutEvents` e `PutRecords` podem falhar **em parte** com HTTP 200.
15. Mais workers que shards não acelera.
16. Firehose **não** tem replay nem tempo real de verdade.
17. Enhanced fan-out ajuda **leitura**, não escrita.
18. Split aumenta a vazão. Merge reduz o custo.
19. EventBridge descarta após 24 h, sem DLQ.
20. Filtre no **SNS**, não no código do consumidor.

---

## 12. 📝 Mini simulado (tente antes de abrir a resposta)

**1.** Três microsserviços leem da **mesma** fila SQS e cada um recebe só parte dos pedidos. Todos precisam receber **todos**. O que fazer?

A. Aumentar o visibility timeout
B. Publicar em um tópico SNS com uma fila SQS por microsserviço
C. Trocar para FIFO
D. Reduzir o lote para 1

<details><summary>Resposta</summary>

**B.** Fan-out. Na fila, cada mensagem vai para um consumidor só. **A**, **C** e **D** não mudam isso.
</details>

**2.** O processamento de vídeos leva de 1 minuto a 3 horas. Um visibility timeout fixo de 3 horas atrasa a retomada quando um worker morre. Qual é a melhor abordagem?

A. Visibility timeout de 12 horas
B. Apagar a mensagem ao recebê-la
C. Delay queue de 15 minutos
D. Visibility timeout curto, estendido com `ChangeMessageVisibility` durante o trabalho

<details><summary>Resposta</summary>

**D.** Se o worker morre, para de estender e a mensagem volta logo. **A** piora a retomada. **B** perde a mensagem em falhas. **C** só atrasa o início.
</details>

**3.** Mensagens que falharam chegam à DLQ e somem antes da análise. A fila e a DLQ guardam por 4 dias. Qual é a causa?

A. Em fila standard, a idade da mensagem conta desde o envio original
B. A DLQ apaga após a leitura
C. O `maxReceiveCount` está alto
D. O long polling está desligado

<details><summary>Resposta</summary>

**A.** Aumente a retenção da DLQ para 14 dias. **B** é falso: só o delete apaga. **C** e **D** não removem mensagens da DLQ.
</details>

**4.** Um consumidor financeiro só quer eventos com `valor` acima de 10.000, publicados em um tópico SNS. Qual solução processa MENOS mensagens?

A. Filtrar dentro da Lambda
B. Um tópico para cada valor
C. Filter policy numérica na assinatura
D. Uma DLQ para valores baixos

<details><summary>Resposta</summary>

**C.** As outras mensagens nem são entregues. **A** paga a execução. **B** é inviável. **D** não é para isso.
</details>

**5.** Uma clínica precisa enviar um lembrete 48 horas antes de cada consulta, cada uma em um horário. Qual solução exige MENOS esforço?

A. SQS com atraso de 48 horas
B. EventBridge Scheduler com agendamento único por consulta
C. Lambda a cada minuto, varrendo a tabela
D. EC2 com cron

<details><summary>Resposta</summary>

**B.** Feito para isso. **A** é impossível: o máximo é 15 min. **C** e **D** dão mais trabalho e custo.
</details>

**6.** Sensores enviam 12 MB/s em 9.000 registros/s para o Kinesis. Uma única aplicação lê tudo. Quantos shards no mínimo?

A. 6
B. 9
C. 21
D. 12

<details><summary>Resposta</summary>

**D.** Maior entre 12 (entrada), 9 (registros) e 6 (saída). **C** soma, e o certo é pegar o maior.
</details>

**7.** Uma aplicação KCL tem 5 shards e 5 instâncias, e não dá conta. A equipe subiu para 10 instâncias e nada mudou. Por quê?

A. Cada shard é processado por no máximo um worker
B. A KCL não suporta várias instâncias
C. Faltou ativar FIFO
D. A retenção é de 24 h

<details><summary>Resposta</summary>

**A.** Aumente os shards ou acelere o processamento. **B** é falso. **C** é do SQS. **D** não muda a velocidade.
</details>

**8.** Um banco deve processar lançamentos **em ordem por conta**. Uma mensagem inválida da conta 10 não pode parar as **outras** contas nem bloquear a conta 10 para sempre. Como configurar?

A. Fila standard com DLQ
B. FIFO com um único grupo
C. FIFO com `MessageGroupId` = conta e uma DLQ FIFO
D. Kinesis com um shard

<details><summary>Resposta</summary>

**C.** O grupo isola a conta e a DLQ libera o bloqueio. **A** não garante ordem. **B** e **D** param todos.
</details>

**9.** Uma equipe quer ser avisada por e-mail sempre que um pipeline do CodePipeline falhar. Qual solução exige MENOS código?

A. Lambda que consulta o pipeline a cada minuto
B. Regra do EventBridge para o evento de falha, com destino em um tópico SNS
C. Kinesis com Firehose
D. Fila SQS consultada pela equipe

<details><summary>Resposta</summary>

**B.** Os serviços AWS já publicam eventos no bus default. **A** exige código. **C** e **D** não enviam e-mail.
</details>

**10.** Após corrigir um bug, é preciso reprocessar os eventos de ontem de um event bus customizado. O que deveria estar configurado?

A. DLQ no tópico
B. Schema registry
C. Long polling
D. Archive no event bus, para usar o replay

<details><summary>Resposta</summary>

**D.** Guarda e reenvia. **A** só guarda falhas de entrega. **B** cataloga formatos. **C** é do SQS.
</details>

**11.** Um produtor usa `PutRecords` e recebe HTTP 200, mas alguns registros não aparecem no stream. O que corrigir?

A. Verificar `FailedRecordCount` e reenviar só os registros que falharam
B. Aumentar a retenção
C. Ativar enhanced fan-out
D. Reenviar sempre o lote inteiro

<details><summary>Resposta</summary>

**A.** A falha pode ser parcial. **B** e **C** não tratam escrita. **D** duplica os que deram certo.
</details>

**12.** Um time quer gravar o clickstream no S3 em Parquet, sem código de consumo e sem gerenciar capacidade. Atraso de 5 minutos é aceitável. O que usar?

A. Kinesis Data Streams com KCL
B. SQS com Lambda
C. Amazon Data Firehose
D. EventBridge Pipes com EC2

<details><summary>Resposta</summary>

**C.** Entrega e converte sozinho. **A** e **B** exigem código. **D** não atende ao "sem gerenciar".
</details>

**13.** Uma assinatura liga um tópico SNS a uma fila SQS cifrada com uma customer managed key. As mensagens não chegam. **(Escolha 2 verificações)**

A. A queue policy permite que o SNS envie mensagens
B. O tópico tem DLQ
C. A key policy permite que o SNS use a chave
D. O visibility timeout é de 12 horas
E. O long polling está ligado

<details><summary>Resposta</summary>

**A e C.** O SNS precisa gravar na fila e usar a chave. **B** guardaria as falhas, mas não as corrige (e a DLQ fica na assinatura). **D** e **E** afetam a leitura.
</details>

**14.** Quatro aplicações leem o mesmo stream e cada uma precisa de latência baixa e vazão própria. O que usar?

A. Mais partition keys
B. Enhanced fan-out para cada aplicação
C. Retenção de 365 dias
D. Merge de shards

<details><summary>Resposta</summary>

**B.** 2 MB/s dedicados por shard e por consumidor. **A** espalha a escrita. **C** guarda por mais tempo. **D** reduz a capacidade.
</details>

**15.** Uma fila SQS standard aciona uma cobrança em cartão. Alguns clientes foram cobrados duas vezes. **(Escolha 2)**

A. Reduzir a retenção da fila
B. Tornar a cobrança idempotente, com um ID único gravado sob condição
C. Usar short polling
D. Garantir que o visibility timeout seja maior que o tempo de processamento
E. Aumentar o número de consumidores

<details><summary>Resposta</summary>

**B e D.** A segunda reduz as repetições, e a primeira torna as restantes inofensivas. **A**, **C** e **E** não evitam duplicidade.
</details>

**Meu resultado:** ____ / 15

---

## 13. 🧠 Resumo de 1 minuto (flashcards)

- **SQS** fila, 1 consumidor por mensagem · **SNS** todos recebem · **EventBridge** regras · **Kinesis** stream com replay
- **SQS** retenção 4 → 14 dias · visibility 30 s → 12 h · long polling 20 s · delay 15 min · lote 10
- **Mensagem** 256 KB (clássico) → 1 MB (atual) · maior: S3
- **Processou em dobro** visibility timeout + idempotência
- **FIFO** ordem por `MessageGroupId` · dedup 5 min · nome `.fifo`
- **DLQ** na fila de origem · `maxReceiveCount` · retenção de 14 dias
- **SNS + SQS** fan-out sem perder nada · **filter policy** filtra antes
- **DLQ do SNS** na assinatura
- **EventBridge** 5 destinos · retry de 24 h e 185 vezes · archive/replay · Scheduler
- **Shard** entra 1 MB/s ou 1.000/s, sai 2 MB/s · **EFO** 2 MB/s por consumidor
- **KCL** 1 worker por shard · checkpoint no DynamoDB
- **Hot shard** split · **frio** merge
- **`PutRecords` / `PutEvents`** confira a falha parcial
- **Firehose** entrega no S3 sem código, 60 a 900 s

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

- SQS: [Mensagens](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html) · [FIFO](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-fifo.html) · [Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) · [DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) · [Polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html) · [Fair queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fair-queues.html) · [Métricas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- SNS: [Retry](https://docs.aws.amazon.com/sns/latest/dg/sns-message-delivery-retries.html) · [DLQ](https://docs.aws.amazon.com/sns/latest/dg/sns-dead-letter-queues.html) · [Filtros](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) · [FIFO](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-delivery.html) · [Mensagens grandes](https://docs.aws.amazon.com/sns/latest/dg/large-message-payloads.html)
- EventBridge: [Quotas](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-quota.html) · [PutEvents](https://docs.aws.amazon.com/eventbridge/latest/APIReference/API_PutEvents.html) · [Retry](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html) · [Archive](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive.html) · [Pipes](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes.html) · [Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
- Kinesis: [Limites](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html) · [Dimensionar](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html) · [Enhanced fan-out](https://docs.aws.amazon.com/streams/latest/dev/enhanced-consumers.html) · [Consumidores](https://docs.aws.amazon.com/streams/latest/dev/troubleshooting-consumers.html) · [Firehose](https://docs.aws.amazon.com/firehose/latest/dev/limits.html)
