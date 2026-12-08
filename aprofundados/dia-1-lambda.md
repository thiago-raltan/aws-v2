# Capítulo 1 — AWS Lambda (o que você PRECISA levar decorado)

> Guia de estudo para a **AWS Certified Developer – Associate**.
> Linguagem simples, exemplos em **C# / .NET 8**, foco no que cai na prova.
> Limites conferidos na documentação oficial da AWS em 07/12/2026.

---

## ⚠️ Antes de tudo: qual prova você vai fazer?

A AWS trocou a versão da prova:

| Versão | Válida até / a partir de |
|---|---|
| **DVA-C02** | até **30/11/2026** (aposentada) |
| **DVA-C03** | a partir de **01/12/2026** |

Como sua prova é daqui a 7 dias, ela será a **DVA-C03**. A boa notícia: **Lambda continua igual na prova**. A única mudança é que "ajuste de performance de Lambda" foi para o domínio de *Troubleshooting e Otimização* (que ficou maior: 18% → 22%).

Pesos da DVA-C03:

| Domínio | Peso |
|---|---|
| 1. Desenvolvimento com serviços AWS | 30% |
| 2. Segurança | 26% |
| 3. Testes e Deploy | 22% |
| 4. Troubleshooting e Otimização | 22% |

---

## 1. O que é o Lambda, em uma frase

**Lambda roda o seu código quando algo acontece, e você paga só pelo tempo em que o código está rodando.** Não existe servidor para você gerenciar.

### Analogia: o "freelancer sob demanda"

Pense num **freelancer** que só aparece quando você chama:

- Chegou um pedido (evento) → o freelancer aparece e faz o trabalho (sua função roda).
- Chegaram 500 pedidos juntos → a AWS manda 500 freelancers (escala sozinho).
- Ninguém chamou → ninguém aparece, e você **não paga nada**.
- A primeira vez que um freelancer novo chega, ele demora um pouco para "se arrumar" (**cold start**). Se ele já está na sala esperando, começa na hora (**warm start**).

---

## 2. 🔢 TABELA DE NÚMEROS — decore esta seção

| Item | Valor | Como lembrar |
|---|---|---|
| **Memória** | **128 MB a 10.240 MB** (10 GB), de 1 em 1 MB | "de 128 a 10 giga" |
| **CPU** | Não se configura CPU! Ela cresce **junto com a memória**. 1.769 MB = 1 vCPU. Máx. 6 vCPUs | "quer mais CPU? aumente a memória" |
| **Timeout** | Padrão **3 s**. Máximo **900 s (15 min)** na maioria das questões* | "15 minutos" |
| **Variáveis de ambiente** | **4 KB** no total (todas somadas) | "4 KB é pouquinho" |
| **/tmp (armazenamento temporário)** | **512 MB a 10.240 MB** | igual à memória: até 10 GB |
| **Pacote .zip (upload direto)** | **50 MB** compactado | "50 zipado" |
| **Pacote descompactado (código + layers)** | **250 MB** | "250 aberto" |
| **Imagem de container** | **10 GB** | "container = 10 GB" |
| **Layers** | **5** por função | "5 camadas" |
| **Payload síncrono** | **6 MB** de request e **6 MB** de response | "6 síncrono" |
| **Payload assíncrono** | **1 MB** (antes era **256 KB**)* | |
| **Response streaming** | até **200 MB** | |
| **Concorrência padrão** | **1.000** execuções simultâneas **por região** (pode pedir aumento) | "mil por região" |
| **Escala** | cada função ganha **1.000 ambientes novos a cada 10 segundos** | |
| **Retentativas no assíncrono** | **2** retentativas (total de 3 tentativas) | "tenta 1 + 2" |
| **Idade máxima do evento assíncrono** | até **6 horas** | |
| **Código armazenado (zip + layers) por região** | **75 GB** na prova antiga / hoje **300 GB** | quase não cai |
| **Descritores de arquivo / threads** | **1.024** | |

\* **Atenção às mudanças recentes:** em **novembro/2026** a AWS aumentou o timeout para **30 minutos (1.800 s)** e o payload assíncrono já tinha subido para **1 MB**. Questões de simulado e muitos cursos ainda dizem **15 minutos** e **256 KB**. Na prova, leia as alternativas: se aparecer "15 minutos" como limite clássico, é a resposta esperada. O raciocínio da questão quase sempre é o mesmo: **"processo muito longo? Não use Lambda, use ECS/Fargate, Step Functions ou Batch".**

### Preço (para entender, não para calcular)

Você paga por:
1. **Número de requisições** (US$ 0,20 por 1 milhão).
2. **Duração × memória**, medida em **GB-segundo**.

Free tier: **1 milhão de requisições** e **400.000 GB-s** por mês.

> 💡 Pegadinha: aumentar a memória pode **baixar o custo**, porque a função fica mais rápida (mais CPU) e roda menos tempo.

---

## 3. Ciclo de vida da função (cold start explicado)

Cada "freelancer" é um **ambiente de execução** (execution environment). Ele passa por 3 fases:

```
┌──────────┐    ┌──────────────────────┐    ┌────────────┐
│  INIT    │ →  │  INVOKE (várias vezes)│ →  │  SHUTDOWN  │
└──────────┘    └──────────────────────┘    └────────────┘
 cold start       reaproveita o ambiente      ambiente morre
```

- **INIT**: baixa seu código, sobe o runtime (.NET), roda o **construtor da classe e o código estático**. Isso é o **cold start**.
- **INVOKE**: roda o **handler**. O mesmo ambiente pode atender **muitas** requisições, uma de cada vez.
- **SHUTDOWN**: depois de um tempo parado, a AWS destrói o ambiente.

### Regra de ouro (cai MUITO)

> **Coloque fora do handler tudo que é caro e pode ser reaproveitado**: clientes do SDK (`AmazonDynamoDBClient`), conexões de banco, `HttpClient`, configurações lidas uma vez.

Assim, isso roda **só no cold start** e as próximas chamadas ficam rápidas.

```csharp
using Amazon.DynamoDBv2;
using Amazon.Lambda.Core;

[assembly: LambdaSerializer(typeof(Amazon.Lambda.Serialization.SystemTextJson.DefaultLambdaJsonSerializer))]

namespace Pedidos.Lambda;

public class Function
{
    // ✅ Criado UMA vez por ambiente (no INIT). Reaproveitado nas próximas chamadas.
    private static readonly IAmazonDynamoDB _dynamo = new AmazonDynamoDBClient();

    // Handler: roda a CADA invocação
    public async Task<PedidoResponse> FunctionHandler(PedidoRequest request, ILambdaContext context)
    {
        context.Logger.LogInformation($"RequestId: {context.AwsRequestId}");
        context.Logger.LogInformation($"Tempo restante: {context.RemainingTime}");

        // ❌ NÃO faça: new AmazonDynamoDBClient() aqui dentro
        // ... regra de negócio ...
        return new PedidoResponse(Sucesso: true);
    }
}

public record PedidoRequest(string PedidoId, decimal Valor);
public record PedidoResponse(bool Sucesso);
```

### Dica de arquitetura (DDD + Ports & Adapters)

O handler do Lambda é só um **adapter de entrada** (driving adapter). Ele converte o evento AWS em um comando do seu domínio e chama um **caso de uso**. Assim seu domínio fica testável com **xUnit** sem nada da AWS:

```
SQSEvent / APIGatewayProxyRequest  →  [Adapter: Function.cs]  →  [Port: ICriarPedidoUseCase]  →  Domínio
                                                                         ↓
                                                         [Port: IPedidoRepository] → [Adapter: DynamoDbPedidoRepository]
```

### Coisas que você precisa saber sobre o ambiente

- **`/tmp` persiste entre invocações no mesmo ambiente** (útil como cache), mas **nunca conte com isso**.
- Lambda é **stateless**: guarde estado em DynamoDB, S3, ElastiCache etc.
- O formato do **handler em .NET** (class library) é:
  `NomeDoAssembly::Namespace.Classe::Metodo` → ex.: `Pedidos.Lambda::Pedidos.Lambda.Function::FunctionHandler`
- O objeto **`ILambdaContext`** traz: `AwsRequestId`, `FunctionName`, `FunctionVersion`, `RemainingTime`, `MemoryLimitInMB`, `Logger`.

---

## 4. As 3 formas de invocar uma Lambda (CAI MUITO)

Essa é a parte mais importante do capítulo. Quase toda questão de Lambda depende de saber **quem chama e como**.

### 4.1 Síncrona (request/response) — "liga e espera"

Quem chama **fica esperando** a resposta. Se der erro, **quem chamou** decide se tenta de novo. **A Lambda NÃO faz retry sozinha.**

Exemplos: **API Gateway, ALB, Function URL, Cognito, SDK/CLI (`InvocationType=RequestResponse`)**, CloudFront (Lambda@Edge), Step Functions.

### 4.2 Assíncrona (event) — "deixa recado"

Quem chama **joga o evento numa fila interna da Lambda e vai embora** (recebe HTTP 202). A Lambda processa depois.

Exemplos: **S3, SNS, EventBridge, CloudWatch Logs, CodeCommit, CloudFormation, SES**, SDK com `InvocationType=Event`.

Em caso de erro:
- Lambda faz **2 retentativas** automáticas (total de 3 tentativas), com espera crescente.
- Você pode configurar: **retentativas (0 a 2)** e **idade máxima do evento (60 s a 6 h)**.
- Para eventos que falharam de vez, você manda para:
  - **DLQ (Dead Letter Queue)**: só **SQS** ou **SNS**, e só para **falhas**.
  - **Destinations (recomendado, mais moderno)**: para **sucesso E falha**. Destinos: **SQS, SNS, outra Lambda, EventBridge** (e **S3** para falha).

> 💡 Pegadinha: "quero ser avisado quando der **sucesso**" → só **Destinations** resolve. DLQ é só para falha.
>
> 💡 Pegadinha: como pode haver retry, sua função precisa ser **idempotente** (processar duas vezes o mesmo evento não pode estragar nada). Use o `RequestId` ou um ID do evento e grave no DynamoDB com `ConditionExpression`.

### 4.3 Event Source Mapping (ESM) — "a Lambda vai buscar"

Aqui **ninguém chama a Lambda**. É o próprio serviço Lambda que fica **lendo (polling)** uma fonte e chama sua função com **lotes (batches)** de registros.

Fontes: **SQS, Kinesis Data Streams, DynamoDB Streams**, Amazon MQ, MSK/Kafka, DocumentDB.

> Analogia: no síncrono e assíncrono, o cliente bate na sua porta. No ESM, **você vai até a caixa de correio** buscar as cartas.

#### Resumo visual

| Tipo | Quem faz retry? | Exemplos | Palavra-chave na questão |
|---|---|---|---|
| **Síncrona** | Quem chamou (cliente) | API Gateway, ALB, SDK | "resposta imediata", "usuário espera" |
| **Assíncrona** | Lambda (2x) | S3, SNS, EventBridge | "DLQ", "Destinations", "202" |
| **ESM (polling)** | Depende da fonte | SQS, Kinesis, DynamoDB Streams | "batch", "shard", "ordem" |

---

## 5. Event Source Mapping em detalhes

### 5.1 SQS → Lambda

- **Batch size**: até **10** (padrão) e até **10.000** em fila padrão se você configurar uma **janela de batching** (até 300 s). Fila **FIFO: no máximo 10**.
- Se a função dá erro, **o lote inteiro volta para a fila** (depois que o *visibility timeout* expira).
- **Regra para decorar:** **Visibility timeout da fila ≥ 6 × timeout da função.** Senão a mensagem "reaparece" enquanto ainda está sendo processada e é processada duas vezes.
- **DLQ aqui é configurada na FILA SQS** (redrive policy com `maxReceiveCount`), **não na Lambda**.
- **Falha parcial do lote** (`ReportBatchItemFailures`): você diz quais mensagens falharam e só elas voltam para a fila.
- **Maximum concurrency** (2 a 1.000): limita quantas Lambdas a fila SQS dispara (protege um banco lá na frente).
- FIFO: a ordem é garantida **por Message Group ID**.

```csharp
using Amazon.Lambda.Core;
using Amazon.Lambda.SQSEvents;

public class SqsFunction
{
    // Lembre de ligar "ReportBatchItemFailures" no Event Source Mapping!
    public async Task<SQSBatchResponse> FunctionHandler(SQSEvent sqsEvent, ILambdaContext context)
    {
        var falhas = new List<SQSBatchResponse.BatchItemFailure>();

        foreach (var mensagem in sqsEvent.Records)
        {
            try
            {
                await ProcessarAsync(mensagem.Body);
            }
            catch (Exception ex)
            {
                context.Logger.LogError($"Falha na msg {mensagem.MessageId}: {ex.Message}");
                // Só ESTA mensagem volta para a fila
                falhas.Add(new SQSBatchResponse.BatchItemFailure { ItemIdentifier = mensagem.MessageId });
            }
        }

        return new SQSBatchResponse(falhas);
    }

    private static Task ProcessarAsync(string body) => Task.CompletedTask;
}
```

### 5.2 Kinesis Data Streams e DynamoDB Streams → Lambda

- Processa **em ordem, por shard**.
- **Se um registro falhar, o shard inteiro TRAVA** até ele dar certo ou expirar (retenção do stream). Isso aparece como **`IteratorAge` subindo** no CloudWatch.
- Para destravar, configure:
  - **`MaximumRetryAttempts`** (limite de retentativas)
  - **`MaximumRecordAgeInSeconds`** (descarta registros velhos)
  - **`BisectBatchOnFunctionError`** (divide o lote no meio para achar o registro "podre")
  - **On-failure destination** (SQS, SNS ou S3) para guardar o que falhou
- **Parallelization factor (1 a 10)**: processa até 10 lotes **por shard** ao mesmo tempo (mantendo a ordem por chave de partição).
- Concorrência máxima "natural" = **nº de shards** (× parallelization factor).

> 💡 Pegadinha: "**IteratorAge alto**" = a Lambda está **atrasada** lendo o stream. Soluções: aumentar shards, aumentar parallelization factor, melhorar a performance da função, tratar erros.

### 5.3 Filtros de evento

Você pode colocar **filtros** no ESM (ex.: só processar mensagens com `"tipo": "PEDIDO"`). Eventos filtrados **nem chegam** na função, então você **não paga** por eles.

---

## 6. Concorrência (CAI MUITO)

**Concorrência = quantas execuções estão rodando AO MESMO TEMPO.**

Fórmula útil: `concorrência = requisições por segundo × duração média (s)`
Ex.: 100 req/s × 2 s = **200** de concorrência.

### Os 3 conceitos

| Conceito | O que faz | Custo extra? | Analogia |
|---|---|---|---|
| **Unreserved (padrão)** | Todas as funções da conta dividem os **1.000** da região | Não | Uma piscina compartilhada |
| **Reserved concurrency** | **Garante E limita** um número para uma função | **Não** | Raia exclusiva na piscina (e ninguém passa do limite dela) |
| **Provisioned concurrency** | Deixa N ambientes **já inicializados** (sem cold start) | **Sim** | Freelancers já sentados esperando |

Detalhes importantes:

- **Reserved concurrency = 0** → a função fica **desligada** (todas as chamadas sofrem throttle). Truque usado como "botão de emergência".
- Reserved concurrency serve para **proteger recursos lá na frente** (ex.: um RDS que aguenta 50 conexões → reserve 50).
- Reservar 200 para uma função **tira** 200 do total das outras.
- **Provisioned concurrency** é configurada em uma **versão ou alias**, **nunca no `$LATEST`**. Pode ser escalada com **Application Auto Scaling** (por horário ou por utilização).

### Throttling (quando passa do limite)

- Síncrona → erro **HTTP 429 `TooManyRequestsException`** para quem chamou.
- Assíncrona → Lambda **tenta de novo sozinha por até 6 horas**, depois vai para DLQ/Destination.
- ESM (SQS) → a mensagem volta para a fila.
- Métrica no CloudWatch: **`Throttles`**.

### Cold start: como reduzir (pergunta clássica)

1. **Provisioned Concurrency** (resposta mais comum na prova).
2. **SnapStart**: tira uma "foto" (snapshot) do ambiente já inicializado e restaura dela. Suporta **Java, Python e .NET**. Não funciona junto com provisioned concurrency, EFS ou /tmp acima de 512 MB.
3. Código caro **fora do handler**.
4. Pacote menor (menos dependências).
5. Para .NET: **Native AOT** ou **ReadyToRun** reduzem muito o tempo de inicialização.

---

## 7. Versões e Aliases (CAI MUITO, com CodeDeploy)

### Versões

- **`$LATEST`**: a versão que você edita. É **mutável**.
- **Publicar versão** (1, 2, 3...): vira uma **foto imutável** (código + configuração). Não dá mais para mudar.
- Cada versão tem um **ARN próprio**:
  - `arn:aws:lambda:us-east-1:123456789012:function:pedidos:3` → ARN **qualificado** (versão 3)
  - `arn:aws:lambda:us-east-1:123456789012:function:pedidos` → ARN **não qualificado** (aponta para `$LATEST`)

### Aliases

- **Alias = um apelido que aponta para uma versão.** Ex.: `prod → v3`, `dev → $LATEST`.
- O alias é **mutável** (você muda para onde ele aponta) e tem ARN fixo. Seus clientes (API Gateway, S3, etc.) apontam para o alias e você nunca mais mexe neles.
- **Alias com peso (weighted alias)**: `prod` manda **90% para v3 e 10% para v4**. Isso é um **canary**.
- Um alias **não pode apontar para outro alias**.

> Analogia: versão = **foto impressa** (não muda). Alias = **porta-retratos com nome** ("prod"). Você troca a foto dentro do porta-retratos sem mudar o nome na parede.

### Deploy seguro com CodeDeploy (aparece no Dia 5 também)

O CodeDeploy muda o peso do alias aos poucos:

| Tipo | Exemplo | O que faz |
|---|---|---|
| **Canary** | `Canary10Percent5Minutes` | 10% por 5 min, depois 100% |
| **Linear** | `Linear10PercentEvery1Minute` | +10% a cada minuto |
| **AllAtOnce** | `AllAtOnce` | 100% na hora |

- **Hooks**: `BeforeAllowTraffic` e `AfterAllowTraffic` (são Lambdas de validação).
- **Rollback automático** se um **alarme do CloudWatch** disparar.
- No **SAM**: `AutoPublishAlias` + `DeploymentPreference`.

---

## 8. Configurações e recursos extras

### 8.1 Variáveis de ambiente

- Máximo **4 KB** no total.
- São criptografadas em repouso com **KMS** (chave da AWS por padrão, ou sua própria CMK).
- **Encryption helpers**: criptografar no **cliente** antes de salvar (aí você descriptografa no código com `kms:Decrypt`).
- **Segredo de verdade (senha de banco)?** → use **Secrets Manager** (tem rotação automática) ou **SSM Parameter Store** (SecureString). Pode usar a extensão **AWS Parameters and Secrets Lambda Extension** para cache.
- Variáveis reservadas úteis: `AWS_REGION`, `AWS_LAMBDA_FUNCTION_NAME`, `_X_AMZN_TRACE_ID`.

### 8.2 Layers

- Pacote de código/bibliotecas **compartilhado** entre funções.
- Máximo **5 layers** por função; tudo junto (função + layers) ≤ **250 MB descompactado**.
- O conteúdo vai para a pasta **`/opt`**.
- Layers são **versionados** e **imutáveis**.
- **Não existem para imagens de container** (no container você coloca tudo no Dockerfile).

### 8.3 Extensions

- Rodam junto da função (como uma layer) para **monitoramento, segurança, cache de segredos**.
- Externas rodam como **processo separado**; ganham fase própria no ciclo de vida.

### 8.4 Imagens de container

- Até **10 GB**.
- A imagem precisa implementar a **Lambda Runtime API** → use as **imagens base da AWS** (`public.ecr.aws/lambda/dotnet:8`) ou instale o **Runtime Interface Client**.
- Imagem fica no **Amazon ECR**.
- Para testar local: **Runtime Interface Emulator (RIE)**.

### 8.5 Arquitetura

- **x86_64** ou **arm64 (Graviton2)**. Graviton é até **~20% mais barato** e com melhor preço/performance.

### 8.6 Armazenamento: qual usar?

| Precisa de... | Use |
|---|---|
| Espaço temporário (até 10 GB), some quando o ambiente morre | **/tmp** |
| Arquivos **compartilhados** entre execuções e funções, persistentes | **Amazon EFS** (precisa de **VPC**) |
| Objetos, arquivos grandes, acesso por API | **S3** |
| Bibliotecas compartilhadas | **Layers** |

---

## 9. Lambda e VPC (rede)

- **Por padrão**, a Lambda roda numa VPC da AWS e **tem internet**, mas **não enxerga** seus recursos privados (RDS privado, ElastiCache).
- Para acessar um **RDS em subnet privada** → configure a Lambda **na sua VPC** (subnets + security group).
  - A Lambda cria **ENIs** (interfaces de rede) → precisa da permissão `ec2:CreateNetworkInterface` etc. → policy gerenciada **`AWSLambdaVPCAccessExecutionRole`**.
- 💥 **Pegadinha clássica:** Lambda dentro da VPC **PERDE o acesso à internet** (e aos serviços públicos da AWS como S3/DynamoDB).
  - Solução: subnet **privada** + **NAT Gateway** em subnet pública.
  - Ou: **VPC Endpoints** (Gateway Endpoint para S3/DynamoDB; Interface Endpoint para outros).
  - ❌ Colocar a Lambda numa subnet pública **NÃO dá IP público** para ela. Não resolve.
- Muitas conexões no RDS? → **RDS Proxy** (pool de conexões, usa IAM/Secrets Manager).

---

## 10. Permissões (segurança da Lambda)

Existem **duas direções** — confundir isso é erro clássico:

| | **Execution Role** (IAM Role) | **Resource-based policy** |
|---|---|---|
| Responde a pergunta | "O que **a Lambda pode fazer**?" | "**Quem pode chamar** a Lambda?" |
| Exemplo | Lambda lê do DynamoDB, escreve logs | S3, SNS, API Gateway, outra conta podem invocar |
| Comando | define a role na criação | `aws lambda add-permission` |

Policies gerenciadas para decorar:

| Policy | Para quê |
|---|---|
| `AWSLambdaBasicExecutionRole` | Escrever logs no **CloudWatch Logs** (sem ela, não tem log!) |
| `AWSLambdaSQSQueueExecutionRole` | Ler da SQS (ESM) |
| `AWSLambdaKinesisExecutionRole` | Ler do Kinesis |
| `AWSLambdaDynamoDBExecutionRole` | Ler do DynamoDB Streams |
| `AWSLambdaVPCAccessExecutionRole` | Criar ENIs na VPC |
| `AWSXRayDaemonWriteAccess` | Mandar traces para o X-Ray |

> 💡 Regra: em **ESM (polling)**, quem precisa de permissão para ler a fila/stream é a **execution role**. Em **assíncrono/push (S3, SNS)**, quem precisa é a **resource-based policy** (permitindo o S3/SNS chamar a função).
>
> 💡 **Não existe** "access key dentro do código". A Lambda pega credenciais temporárias da **execution role** automaticamente (variáveis `AWS_ACCESS_KEY_ID`, `AWS_SESSION_TOKEN`).

---

## 11. Monitoramento e troubleshooting

### CloudWatch Logs

- Grupo de log: **`/aws/lambda/<nome-da-funcao>`**.
- Precisa da permissão de logs (`AWSLambdaBasicExecutionRole`).
- Cada execução termina com uma linha `REPORT` mostrando **Duration, Billed Duration, Memory Size, Max Memory Used, Init Duration** (init só aparece em cold start).

### Métricas do CloudWatch (decore os nomes)

| Métrica | O que significa |
|---|---|
| `Invocations` | quantas vezes foi chamada |
| `Errors` | erros da **função** (exceção no seu código, timeout) |
| `Throttles` | chamadas barradas por falta de concorrência |
| `Duration` | tempo de execução |
| `ConcurrentExecutions` | execuções simultâneas |
| `IteratorAge` | atraso no Kinesis/DynamoDB Streams |
| `DeadLetterErrors` | falha ao mandar para a DLQ |
| `DestinationDeliveryFailures` | falha ao mandar para o Destination |

### X-Ray (tracing)

- Ligue o **Active Tracing** na função.
- Precisa de **`AWSXRayDaemonWriteAccess`** na execution role.
- O daemon do X-Ray **já roda** dentro da Lambda; endereço na variável `AWS_XRAY_DAEMON_ADDRESS`.
- Em .NET: pacote `AWSXRayRecorder` ou **Powertools for AWS Lambda (.NET)** (Logging, Metrics, Tracing, Idempotency).
- **Lambda Insights**: métricas de sistema (CPU, memória, rede) via extensão.

### Tabela "sintoma → causa"

| Sintoma | Causa provável | Solução |
|---|---|---|
| `Task timed out after 3.00 seconds` | timeout padrão de 3 s | aumentar timeout / otimizar |
| Função lenta e faz cálculo pesado | pouca CPU | **aumentar a memória** |
| Erro **429** | throttle (concorrência) | reserved concurrency / pedir aumento de cota / SQS na frente |
| Sem logs no CloudWatch | falta permissão de logs | `AWSLambdaBasicExecutionRole` |
| Lambda na VPC não acessa a internet/S3 | sem NAT / endpoint | NAT Gateway ou VPC Endpoint |
| Mensagem SQS processada 2x | visibility timeout curto | visibility ≥ 6× timeout + idempotência |
| `IteratorAge` subindo | stream travado / lento | bisect, retries, mais shards, parallelization factor |
| `AccessDeniedException` dentro do código | execution role sem permissão | adicionar permissão na role |
| S3 não consegue disparar a Lambda | falta resource-based policy | `add-permission` |
| API Gateway devolve **502** | resposta da Lambda em formato errado (proxy) | retornar `statusCode`, `headers`, `body` (string) |
| API Gateway devolve **504** | Lambda passou do timeout de integração do API GW (**29 s** padrão) | otimizar / processamento assíncrono |

---

## 12. Lambda com API Gateway, ALB e Function URL

### API Gateway (detalhes no Dia 3)

- **Lambda Proxy Integration**: o API Gateway manda o request inteiro para a Lambda, e a Lambda **tem que** responder neste formato:

```csharp
using Amazon.Lambda.APIGatewayEvents;

public APIGatewayProxyResponse FunctionHandler(APIGatewayProxyRequest request, ILambdaContext context)
{
    return new APIGatewayProxyResponse
    {
        StatusCode = 200,
        Headers = new Dictionary<string, string> { ["Content-Type"] = "application/json" },
        Body = "{\"mensagem\":\"ok\"}"   // Body é STRING!
    };
}
```

- Timeout de integração do API Gateway: **29 segundos** (padrão). Mesmo que a Lambda tenha 15 min, o cliente recebe **504** depois de 29 s.

### ALB (Application Load Balancer)

- A Lambda vira um **target group**. O ALB converte HTTP em JSON.
- **Multi-value headers** precisam ser habilitados no target group se você usa query strings/headers repetidos.

### Function URL

- URL HTTPS **dedicada** para a função (`https://<id>.lambda-url.<regiao>.on.aws`), sem API Gateway.
- Autenticação: **`NONE`** (pública) ou **`AWS_IAM`** (assinatura SigV4).
- Suporta **CORS** e **response streaming**.
- Pode ficar em um **alias** ou no `$LATEST` (não em uma versão numerada).
- Quando usar: webhook simples, sem precisar de throttling/usage plans/API keys/cache (que só o API Gateway tem).

### Lambda@Edge vs CloudFront Functions

| | **CloudFront Functions** | **Lambda@Edge** |
|---|---|---|
| Linguagem | JavaScript | Node.js, Python |
| Tempo | < 1 ms | até 5 s (viewer) / 30 s (origin) |
| Eventos | só viewer request/response | viewer **e** origin request/response |
| Rede / chamar outros serviços | ❌ | ✅ |
| Uso | reescrever URL, headers, cache key | lógica mais pesada, chamar APIs |
| Onde cria | — | **sempre em us-east-1** |

---

## 13. Deploy e empacotamento

- **Console**: até 50 MB zip direto; acima disso, envie pelo **S3**.
- **CLI .NET**: `dotnet lambda deploy-function` (ferramenta `Amazon.Lambda.Tools`).
- **CloudFormation**:
  - Código **inline** (`ZipFile`) só para **Node.js e Python**, e pequeno.
  - Código no S3: `S3Bucket`, `S3Key`, `S3ObjectVersion`.
  - 💥 **Pegadinha:** se você subir um zip novo com **o mesmo nome** no S3 e rodar o stack, o CloudFormation **não atualiza** a função (ele não vê mudança). Solução: mudar `S3Key` ou `S3ObjectVersion` (bucket versionado).
- **SAM** (Dia 5): `AWS::Serverless::Function`, `sam build`, `sam deploy`, `sam local invoke` (testa local com Docker), `sam local start-api`.
- **Lambda Annotations Framework (.NET)**: atributos como `[LambdaFunction]` e `[HttpApi]` geram o template SAM pra você.

---

## 14. Otimização de performance (Domínio 4 na DVA-C03)

Checklist para responder questões de "como deixar mais rápido / mais barato":

1. **Aumente a memória** → ganha CPU e rede proporcional. Use o **AWS Lambda Power Tuning** (Step Functions) para achar o ponto ideal.
2. **Inicialização fora do handler** (clientes SDK, conexões).
3. **Provisioned Concurrency** ou **SnapStart** contra cold start.
4. **Pacote enxuto**; em .NET, **Native AOT / ReadyToRun**.
5. **arm64 (Graviton)** para custo.
6. **Batch** maior em SQS/Kinesis para menos invocações.
7. **Filtros de evento** para não invocar à toa.
8. **Não use Lambda esperando outra Lambda** (custo dobrado). Para orquestrar várias etapas e esperas → **Step Functions**.
9. Processos longos (> 15 min) ou que precisam de servidor → **ECS/Fargate**, **AWS Batch**, ou divida em etapas com **Step Functions**.

---

## 15. 🪤 PEGADINHAS DE PROVA (leia na véspera)

1. **"Mais CPU"** → aumente a **memória**. Não existe configuração de CPU.
2. **Timeout padrão é 3 segundos**, não 15 minutos. Máximo clássico: 15 min (novo: 30 min).
3. **DLQ** = só falha, só SQS/SNS. **Destinations** = sucesso e falha, mais destinos. Prova prefere **Destinations** para coisas novas.
4. **DLQ de SQS → Lambda** se configura **na fila SQS**, não na função.
5. **Visibility timeout ≥ 6× timeout da função.**
6. Retry automático da Lambda só no **assíncrono** (2 vezes). No síncrono, quem tenta de novo é o **cliente**.
7. **Reserved concurrency** é **grátis** e **limita**. **Provisioned** é **pago** e **elimina cold start**.
8. Provisioned concurrency **não** funciona em `$LATEST`; só **versão ou alias**.
9. Versões são **imutáveis**; aliases são **mutáveis**; alias **não aponta para alias**.
10. Lambda **na VPC perde internet** → **NAT Gateway** ou **VPC endpoint**. Subnet pública não resolve.
11. **Variáveis de ambiente: 4 KB**. Segredo grande/rotacionado → Secrets Manager.
12. **Layers: 5**, 250 MB descompactado total, conteúdo em `/opt`.
13. **Zip 50 MB / descompactado 250 MB / container 10 GB.**
14. **Payload síncrono 6 MB.** Arquivo grande? Coloque no **S3** e passe a **chave** no evento.
15. Kinesis/DynamoDB Streams com erro **travam o shard** → `BisectBatchOnFunctionError` + `MaximumRetryAttempts` + on-failure destination.
16. **429** = throttling. **502** no API GW = formato de resposta errado. **504** = timeout do API GW (29 s).
17. Execution role = o que a Lambda **faz**. Resource policy = quem **chama** a Lambda.
18. Cold start em **Java/.NET** → **SnapStart** ou **Provisioned Concurrency**.
19. **Lambda@Edge** é criada em **us-east-1**.
20. CloudFormation não atualiza a função se o **S3Key/versão não mudou**.
21. Quer **zero logs**? Sem `logs:CreateLogGroup/CreateLogStream/PutLogEvents`, a Lambda roda, mas não loga.
22. Para "desligar" uma função na hora → **reserved concurrency = 0**.

---

## 16. 📝 Mini simulado (tente antes de abrir a resposta)

**1.** Uma função Lambda .NET faz cálculos pesados e está lenta. Ela usa 512 MB de memória, e o CloudWatch mostra que usa só 150 MB. Qual a forma mais simples de acelerar?

A) Aumentar o timeout B) Aumentar a memória C) Configurar mais vCPUs D) Usar provisioned concurrency

<details><summary>Resposta</summary>

**B.** CPU é proporcional à memória. Não existe opção de vCPU (C). Provisioned (D) resolve cold start, não processamento lento.
</details>

---

**2.** Um bucket S3 dispara uma Lambda a cada upload. Às vezes a função falha e o evento é perdido. A equipe quer guardar os eventos que falharam **e** ser avisada dos que deram sucesso. O que usar?

A) DLQ em SQS B) Lambda Destinations C) Aumentar retentativas para 5 D) SQS FIFO

<details><summary>Resposta</summary>

**B.** S3 invoca de forma **assíncrona**; Destinations cobre **sucesso e falha**. DLQ só falha. Retentativas vão no máximo até 2.
</details>

---

**3.** Uma Lambda consome uma fila SQS. O timeout da função é 60 s. Mensagens estão sendo processadas duas vezes. O que corrigir?

<details><summary>Resposta</summary>

Ajustar o **visibility timeout da fila para pelo menos 360 s (6 × 60 s)** e tornar o processamento **idempotente**.
</details>

---

**4.** Uma API com Lambda tem cold starts de 4 s em .NET nas manhãs de segunda, quando o tráfego começa. Qual solução elimina cold start de forma previsível?

<details><summary>Resposta</summary>

**Provisioned Concurrency** em um **alias**, com **Application Auto Scaling agendado** para a manhã de segunda. (SnapStart também reduz bastante, mas "elimina de forma previsível" = Provisioned.)
</details>

---

**5.** Uma Lambda acessa um RDS em subnet privada. Depois de colocada na VPC, ela parou de conseguir chamar uma API externa da internet. Por quê, e como resolver?

<details><summary>Resposta</summary>

Lambda na VPC **não tem IP público**. Coloque-a em **subnets privadas** com rota para um **NAT Gateway** (em subnet pública com Internet Gateway).
</details>

---

**6.** Uma função crítica nunca pode ficar sem capacidade, mesmo quando outras funções da conta tiverem pico. O que configurar (sem custo extra)?

<details><summary>Resposta</summary>

**Reserved concurrency** na função crítica.
</details>

---

**7.** Uma Lambda lê do Kinesis. Um registro malformado faz a função falhar e o `IteratorAge` só cresce. O que fazer? (escolha 2)

A) Aumentar memória B) Habilitar `BisectBatchOnFunctionError` C) Configurar `MaximumRetryAttempts` e um on-failure destination D) Habilitar DLQ na função E) Aumentar o timeout

<details><summary>Resposta</summary>

**B e C.** O registro "podre" trava o shard. DLQ da função (D) é para assíncrono, não para ESM.
</details>

---

**8.** Você quer liberar a versão nova de uma Lambda para 10% dos usuários por 10 minutos e, se nenhum alarme disparar, liberar para todos. Como?

<details><summary>Resposta</summary>

**CodeDeploy** com `Canary10Percent10Minutes` sobre um **alias** (no SAM: `AutoPublishAlias` + `DeploymentPreference`), com **alarmes do CloudWatch** para rollback.
</details>

---

**9.** A senha do banco precisa ser rotacionada a cada 30 dias e usada pela Lambda. Onde guardar?

<details><summary>Resposta</summary>

**AWS Secrets Manager** (rotação automática). Variável de ambiente não rotaciona e tem limite de 4 KB.
</details>

---

**10.** Um time sobe o código no S3 com o mesmo nome (`app.zip`) e roda o CloudFormation, mas a Lambda não muda. Por quê?

<details><summary>Resposta</summary>

O template não mudou (mesmo `S3Bucket`/`S3Key`). É preciso mudar o **`S3Key`** ou o **`S3ObjectVersion`** (com versionamento no bucket).
</details>

---

**11.** Uma Lambda chamada pelo API Gateway às vezes leva 40 s. O cliente recebe erro. Qual erro e por quê?

<details><summary>Resposta</summary>

**504 Gateway Timeout**: o timeout de integração do API Gateway é **29 s**. Solução: processar de forma assíncrona (ex.: API → SQS → Lambda, e o cliente consulta o status depois).
</details>

---

**12.** Uma Lambda precisa ler 3 GB de arquivos temporários durante a execução. O que configurar?

<details><summary>Resposta</summary>

Aumentar o **armazenamento efêmero `/tmp`** (até 10 GB). Se os arquivos tiverem que ser compartilhados/persistentes → **EFS**.
</details>

---

**13.** Uma Lambda está escrevendo num banco que aguenta no máximo 100 conexões. Em picos, o banco cai. Qual a correção mais simples?

<details><summary>Resposta</summary>

Configurar **reserved concurrency = 100** (ou menos) e, se for SQS, **maximum concurrency** no ESM. Para RDS, também **RDS Proxy**.
</details>

---

**14.** Quem precisa de permissão para que o SNS consiga invocar a Lambda?

<details><summary>Resposta</summary>

A **resource-based policy** da Lambda (`lambda:InvokeFunction` para o principal `sns.amazonaws.com`).
</details>

---

**15.** Qual o formato do handler de uma Lambda .NET 8 (class library)?

<details><summary>Resposta</summary>

`Assembly::Namespace.Classe::Metodo`, por exemplo `Pedidos.Lambda::Pedidos.Lambda.Function::FunctionHandler`.
</details>

---

## 17. 🧠 Resumo de 1 minuto (flashcards)

- **Memória** 128 MB–10 GB · **CPU** acompanha memória
- **Timeout** padrão 3 s · máx. 15 min (agora 30)
- **Env vars** 4 KB · **Layers** 5 · **/tmp** até 10 GB
- **Zip** 50 MB · **aberto** 250 MB · **container** 10 GB
- **Payload** sync 6 MB · async 256 KB → 1 MB
- **Concorrência** 1.000 por região · 429 = throttle
- **Async** = 2 retries · até 6 h · DLQ (falha) / Destinations (sucesso + falha)
- **SQS** visibility ≥ 6× timeout · `ReportBatchItemFailures`
- **Kinesis/DDB Streams** erro trava shard · bisect + retries + on-failure
- **Reserved** grátis e limita · **Provisioned** pago e sem cold start
- **Versão** imutável · **Alias** mutável e com pesos · CodeDeploy canary/linear
- **VPC** = sem internet → NAT Gateway / VPC endpoint
- **Execution role** = o que ela faz · **Resource policy** = quem a chama
- **API GW** timeout 29 s · 502 formato · 504 timeout

---

## Próximos capítulos (plano ajustado para a DVA-C03)

| Dia | Aprofundado | Arquivo do dia |
|---|---|---|
| 1 | ✅ Lambda (este arquivo) | [Fundamentos e Step Functions](../dias/dia-1.md) |
| 2 | [DynamoDB](dia-2-dynamodb.md) | [S3 (criptografia e **presigned URLs**), CloudFront, ElastiCache, RDS](../dias/dia-2.md) |
| 3 | [SQS, SNS, EventBridge, Kinesis](dia-3-mensageria.md) | [API Gateway e **containers (ECR, ECS, EKS, Fargate)**](../dias/dia-3.md) |
| 4 | [IAM, STS, Cognito, KMS](dia-4-seguranca.md) | [Secrets Manager, Parameter Store, certificados e **segurança de IA**](../dias/dia-4.md) |
| 5 | [CI/CD, Beanstalk, CloudFormation, SAM, CDK](dia-5-deploy.md) | [CloudWatch, X-Ray, otimização](../dias/dia-5.md) |
| 6 (FDS) | — | [Simulado](../dias/dia-6.md) |
| 7 (FDS) | — | [Revisão das pegadinhas](../dias/dia-7.md) |

---

### Fontes oficiais consultadas

- [Lambda quotas (limites)](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- [Anúncio do timeout de 30 minutos (19/11/2026)](https://aws.amazon.com/blogs/compute/announcing-30-minute-timeout-for-on-demand-aws-lambda-event-functions/)
- [Comparação DVA-C02 x DVA-C03](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html)
- [Guia oficial da DVA-C03](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html)
