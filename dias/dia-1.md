# DIA 1 — Fundamentos, Lambda e Step Functions

**Tempo:** cerca de 5 horas · **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª

| Bloco | Tempo |
|---|---|
| Parte A — Fundamentos | 1h15 |
| Parte B — Lambda (a mais importante) | 1h45 |
| Parte C — Step Functions | 45 min |
| Pegadinhas + mini simulado | 45 min |
| Resumo + anotações | 20 min |

> **Como reler:** na 1ª leitura, leia tudo. Na 2ª, leia tabelas, pegadinhas e o que você anotou. Na 3ª, só o resumo do final, cobrindo as respostas.
>
> Quando um número mudou há pouco tempo, mostro o **clássico** (o que aparece em simulados) e o **atual** (documentação em 07/12/2026).

---

# PARTE A — FUNDAMENTOS

## A1. Onde as coisas rodam

| Termo | O que é | Analogia |
|---|---|---|
| **Region** | Área geográfica, ex.: `sa-east-1` (São Paulo) | Cidade |
| **Availability Zone (AZ)** | Um ou mais data centers isolados dentro da região | Bairro com energia própria |
| **Edge location** | Ponto de cache perto do usuário (CloudFront) | Loja de bairro |
| **Account** | Sua conta: fronteira de segurança e de cobrança | Seu CNPJ |

**Regra:** alta disponibilidade = usar **mais de uma AZ**.

**Shared responsibility model** (responsabilidade compartilhada): a AWS cuida da segurança **da** nuvem (prédio, hardware, infraestrutura). Você cuida da segurança **na** nuvem (seus dados, permissões, código e configuração).

## A2. IAM: quem pode fazer o quê

**IAM** (Identity and Access Management) é a portaria da AWS. Toda chamada passa por ela.

| Conceito | O que é | Quando usar |
|---|---|---|
| **User** | Identidade fixa, com credenciais de longa duração | Evite. Prefira credenciais temporárias |
| **Group** | Conjunto de users | Dar a mesma permissão a várias pessoas |
| **Role** | Identidade **sem senha**, que alguém "veste" por um tempo | **Quase sempre a resposta certa** |
| **Policy** | Documento JSON com as permissões | Anexada a user, group, role ou recurso |

**Analogia:** user é o funcionário com crachá fixo. Role é o colete de "brigadista": quem veste ganha o poder, e quem tira perde.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["dynamodb:GetItem", "dynamodb:PutItem"],
    "Resource": "arn:aws:dynamodb:sa-east-1:111122223333:table/Pedidos",
    "Condition": { "Bool": { "aws:SecureTransport": "true" } }
  }]
}
```

- **Effect**: Allow ou Deny. **Action**: a operação. **Resource**: o alvo, identificado por um **ARN** (endereço único do recurso). **Condition**: só vale se...
- **Principal** (quem) só aparece em policies anexadas a **recursos**, como um bucket.

**A regra de ouro da avaliação:**

```
Tem Deny explícito? ──sim──► NEGADO (sempre vence)
        │não
Tem Allow? ──sim──► PERMITIDO
        │não
     NEGADO (deny implícito: o padrão é "não")
```

**Least privilege:** dê só a permissão necessária, só no recurso necessário.

## A3. Credenciais: como o seu código se identifica

O SDK procura credenciais em uma ordem fixa e **para na primeira que achar**. No SDK for .NET:

1. Credenciais passadas **no código**
2. **Variáveis de ambiente** (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`)
3. Web identity token (usado no EKS, por exemplo)
4. **Profile** (arquivos `~/.aws/credentials` e `~/.aws/config`)
5. **Role do container** (ECS)
6. **Role da instância EC2**, obtida pelo IMDS

> 🪤 **Questão clássica:** "A EC2 tem uma role correta, mas a aplicação usa outra permissão." Causa: há variável de ambiente ou arquivo de credenciais antigo na máquina, que vem **antes** da role na ordem.

**IMDS** (Instance Metadata Service) fica em `http://169.254.169.254`. Por ele a EC2 descobre dados sobre si mesma e pega as credenciais da role. O **IMDSv2** exige um token obtido por `PUT`, o que é mais seguro.

### CLI: comandos que caem

| Comando ou opção | Para quê |
|---|---|
| `aws configure --profile dev` | Criar um perfil |
| `aws s3 ls --profile dev` | Usar um perfil |
| `aws sts get-caller-identity` | "Quem sou eu?" Primeiro passo em erro de permissão |
| `aws sts decode-authorization-message` | Decodificar a mensagem de erro de autorização |
| `--dry-run` (comandos do EC2) | Testar se tenho permissão sem executar |
| `--page-size 100` | Páginas menores por chamada. Resolve **timeout** em listas grandes e traz o mesmo resultado |
| `--max-items 50` | Limita quantos itens aparecem. Continue com `--starting-token` |

**CloudShell** é um terminal no navegador, já autenticado com o seu usuário do console. Bom para testar sem instalar nada.

## A4. SDK for .NET: erros, retry e paginação

| Código | Significado | Repetir? |
|---|---|---|
| **400** | Pedido inválido | Não, corrija (exceto quando o erro é de throttling) |
| **403** | Sem permissão | Não, corrija a policy |
| **404** | Não existe | Não |
| **429 / ThrottlingException** | Chamadas demais (**throttling**) | **Sim, com backoff** |
| **5xx** | Erro do lado da AWS | **Sim, com backoff** |

**Exponential backoff + jitter:** espere cada vez mais (1s, 2s, 4s...) e some um valor **aleatório** (jitter). Sem jitter, todos os clientes voltam juntos e derrubam o serviço de novo.

**Analogia:** o telefone deu ocupado. Você espera cada vez mais antes de religar, e cada pessoa espera um tempo diferente.

O SDK já faz retry sozinho. No modo *standard*, são 3 tentativas no total por padrão.

```csharp
// Ajuste de retry no cliente
var config = new AmazonDynamoDBConfig
{
    RetryMode = RequestRetryMode.Standard,
    MaxErrorRetry = 5
};
// Sem access key no código: o SDK usa a role automaticamente
var db = new AmazonDynamoDBClient(config);

// Paginação: as listas voltam em páginas. O paginator busca todas.
var s3 = new AmazonS3Client();
var pages = s3.Paginators.ListObjectsV2(new ListObjectsV2Request { BucketName = "meu-bucket" });
await foreach (var obj in pages.S3Objects)
    Console.WriteLine(obj.Key);
```

**Serialização** é transformar objeto em texto ou bytes (JSON, por exemplo) para trafegar. Desserializar é o caminho de volta. Dica prática: dados binários em JSON precisam ir em **Base64**, o que aumenta o tamanho em cerca de um terço.

> **SDK v4:** coleções não preenchidas vêm como `null` (na v3 vinham vazias). Cheque antes de iterar.

## A5. Infraestrutura mínima que a prova supõe que você sabe

| Serviço | Em uma frase | Decore |
|---|---|---|
| **EC2** | Máquina virtual | *User data* = script que roda na primeira inicialização |
| **EC2 Auto Scaling** | Cria e remove EC2 conforme a carga | *Target tracking*: "mantenha a CPU em 50%" |
| **EBS** | Disco de uma EC2 | Vive em **uma AZ** |
| **EFS** | Pasta compartilhada por várias máquinas | **Várias AZs**, e a Lambda também monta |
| **VPC** | Sua rede privada | Dividida em **subnets** (públicas e privadas) |
| **Security group** | Firewall da instância | **Stateful**: a resposta volta sozinha. Só tem regras de Allow |
| **Network ACL** | Firewall da subnet | **Stateless**: precisa liberar ida e volta. Tem Allow e Deny |
| **Internet gateway** | Porta da subnet pública para a internet | |
| **NAT gateway** | Deixa a subnet privada **sair** para a internet | Ninguém de fora entra por ele |
| **VPC endpoint** | Acesso a serviço AWS sem passar pela internet | **Gateway**: só S3 e DynamoDB. **Interface** (PrivateLink): a maioria dos outros |
| **ALB** | Balanceador HTTP (camada 7) | Roteia por caminho ou host. Pode chamar Lambda |
| **NLB** | Balanceador TCP/UDP (camada 4) | Altíssima performance, IP fixo |
| **Route 53** | DNS | Registro **alias** aponta para recursos AWS, inclusive no domínio raiz |

**Route 53, políticas:** *weighted* (por percentual), *latency* (menor latência), *failover* (principal e reserva), *geolocation* (país do usuário).

**Sticky sessions** no ALB prendem o usuário a um servidor. Para ser realmente escalável, guarde a sessão **fora** do servidor (ElastiCache ou DynamoDB). Isso é uma aplicação **stateless**.

### ✍️ Minhas anotações — Fundamentos

-
-
-

---

# PARTE B — LAMBDA

## B1. O que é, em uma frase

**Lambda roda sua função quando algo acontece, sem você cuidar de servidor, e cobra pelo tempo que ela roda.**

**Analogia:** táxi. EC2 é carro próprio: você paga parado na garagem. Na Lambda, você paga só a corrida.

| Use quando | Não use quando |
|---|---|
| Eventos, APIs, tarefas curtas | Processo longo, além do timeout máximo |
| Carga irregular ou imprevisível | Precisa controlar o sistema operacional |
| Quer menor esforço operacional | Carga alta e constante (container pode custar menos) |

## B2. 🔢 Números para decorar

| Item | Valor | Como lembrar |
|---|---|---|
| Memória | **128 MB a 10.240 MB** | De 128 até 10 GB |
| CPU | Vem **junto com a memória**. 1 vCPU em **1.769 MB** | Quer CPU? Aumente a memória |
| Timeout padrão | **3 s** | Curto de propósito |
| Timeout máximo | Clássico: **15 min (900 s)**. Atual: **30 min (1.800 s)** | Ver aviso abaixo |
| Payload síncrono | **6 MB** na ida e 6 MB na volta | Sync = 6 |
| Payload assíncrono | Clássico: **256 KB**. Atual: **1 MB** | |
| `/tmp` | **512 MB a 10.240 MB** | Disco temporário |
| Variáveis de ambiente | **4 KB** no total | Só configuração pequena |
| Layers | **5** por função | Cinco dedos |
| Pacote .zip | **50 MB** zipado (upload direto), **250 MB** descompactado, com layers | Maior que isso? Use imagem |
| Imagem de container | **10 GB** | |
| Concorrência | **1.000** por conta e região (dá para aumentar) | Dividida por **todas** as funções |
| Sempre livre | **100** sem reserva | Dá para reservar até 900 |
| Velocidade de escala | **+1.000 execuções a cada 10 s** por função | |
| Retry assíncrono | **2** novas tentativas (3 no total) | Espera 1 min, depois 2 min |
| Idade máxima do evento assíncrono | **6 h** | |

> ⚠️ **Sobre os 15 ou 30 minutos:** a documentação atual diz **1.800 s**. Quase todo simulado ainda diz 900 s. Se a tarefa dura **horas**, Lambda está fora nos dois casos. Se o enunciado parece girar em torno dos 15 minutos, veja qual alternativa faz sentido para esse limite.

> ⚠️ **.NET:** o runtime `dotnet8` está *deprecated* na Lambda desde 10/11/2026. Ele ainda roda, mas pode ficar sem patches. O runtime gerenciado atual é o **`dotnet10`**. O código deste guia vale para os dois.

## B3. Anatomia e ciclo de vida

```csharp
[assembly: LambdaSerializer(typeof(DefaultLambdaJsonSerializer))]

public class Function
{
    // FORA do handler: roda uma vez por ambiente e é REAPROVEITADO
    private static readonly AmazonDynamoDBClient Db = new();
    private static readonly string Tabela = Environment.GetEnvironmentVariable("TABELA")!;

    // DENTRO do handler: roda a cada evento
    public async Task<string> Handler(Pedido pedido, ILambdaContext ctx)
    {
        ctx.Logger.LogInformation($"req={ctx.AwsRequestId} restam={ctx.RemainingTime}");
        await Db.PutItemAsync(Tabela, new()
        {
            ["Id"] = new AttributeValue { S = pedido.Id }
        });
        return "ok";
    }
}
```

O nome do handler em .NET é `Assembly::Namespace.Classe::Metodo`.

```
1ª chamada:  [INIT: baixa código, sobe runtime, roda o estático] → [HANDLER]   = cold start
Próximas:                                                          [HANDLER]   = warm start
```

**Cold start** é a demora da primeira execução num ambiente novo. Como reduzir:

| Técnica | Como ajuda |
|---|---|
| **Provisioned concurrency** | Deixa ambientes prontos. Acaba com o cold start, mas custa |
| **SnapStart** | Restaura uma "foto" da função já iniciada. Vale para Java, Python e **.NET 8+**. Só em **versão publicada** e **não combina** com provisioned concurrency, EFS nem `/tmp` acima de 512 MB |
| Pacote menor | Menos para carregar |
| Mais memória | Mais CPU no início |
| Clientes do SDK fora do handler | Reaproveita conexões |

> 🪤 Não guarde dados de um usuário em variável estática: o próximo evento pode cair no mesmo ambiente e enxergá-los.

## B4. Três jeitos de invocar (o coração da prova)

| | Síncrono | Assíncrono | Event source mapping |
|---|---|---|---|
| Quem chama | API Gateway, ALB, SDK (`RequestResponse`) | **S3, SNS, EventBridge**, SDK (`Event`) | A Lambda **puxa** de **SQS, Kinesis, DynamoDB Streams** |
| Resposta | Volta na hora | Só um **202** | Não se aplica |
| Quem faz retry | **O cliente** | **A Lambda** (2 vezes) | Depende da origem |
| Falhou de vez | Erro para o cliente | **Destination** ou **DLQ** | SQS: DLQ **na fila**. Streams: destination de falha |
| Permissão | Resource-based policy da função | Resource-based policy da função | **Execution role** da função |

**Analogia:** síncrono é ligação telefônica, assíncrono é carta no correio, e event source mapping é você indo buscar na caixa postal.

### Destination ou DLQ?

**DLQ** (dead-letter queue) é a "caixa dos eventos que falharam".

| | Destinations | DLQ da função |
|---|---|---|
| Sucesso | ✅ | ❌ |
| Falha | ✅ | ✅ |
| Conteúdo | Evento + **detalhes da resposta ou erro** | Só o evento |
| Destinos | SQS, SNS, Lambda, EventBridge (e S3, só em falha) | SQS ou SNS **standard** |

Na dúvida, **destinations** é a opção mais completa.

### SQS + Lambda

- Batch de até **10** em fila FIFO e até **10.000** em fila standard. Acima de 10, exige janela de pelo menos 1 s.
- **Visibility timeout da fila ≥ 6 × timeout da função.**
- Uma mensagem ruim faz o lote **inteiro** voltar. Solução: ligar **`ReportBatchItemFailures`** e devolver só as que falharam.
- A DLQ é configurada **na fila SQS**, não na função.
- Para proteger um banco, use a **maximum concurrency** do event source mapping (2 a 1.000).

```csharp
public async Task<SQSBatchResponse> Handler(SQSEvent evt, ILambdaContext ctx)
{
    var falhas = new List<SQSBatchResponse.BatchItemFailure>();
    foreach (var msg in evt.Records)
    {
        try { await Processar(msg.Body); }
        catch (Exception ex)
        {
            ctx.Logger.LogError(ex.Message);
            falhas.Add(new() { ItemIdentifier = msg.MessageId }); // só esta volta para a fila
        }
    }
    return new SQSBatchResponse(falhas);
}
```

### Kinesis e DynamoDB Streams + Lambda

Um erro **trava o shard** (a ordem precisa ser mantida), e a Lambda tenta de novo até o registro expirar. Para não travar:

| Configuração | O que faz |
|---|---|
| `BisectBatchOnFunctionError` | Divide o lote ao meio até isolar o registro ruim |
| `MaximumRetryAttempts` | Limita as tentativas |
| `MaximumRecordAgeInSeconds` | Descarta registros velhos |
| On-failure destination | Guarda informações do que falhou |
| `ParallelizationFactor` (1 a 10) | Vários lotes por shard em paralelo, mantendo a ordem por chave |

> **Idempotência:** o mesmo evento pode chegar duas vezes. A função precisa dar o mesmo resultado. Técnica: gravar o ID do evento no DynamoDB com uma condição "só se não existir".

## B5. Concorrência

**Concorrência** = quantas execuções acontecem ao mesmo tempo.

```
Concorrência = requisições por segundo × duração média em segundos
Ex.: 200 req/s × 0,5 s = 100
```

| Tipo | O que faz | Custo extra? | Palavra-chave |
|---|---|---|---|
| **Reserved** | **Garante** e também **limita** a função | Não | "proteger o banco", "outra função consome tudo" |
| **Provisioned** | Mantém ambientes **quentes** | **Sim** | "cold start", "latência previsível" |

- Passou do limite: **429**, `TooManyRequestsException`, métrica **Throttles**.
- Reserved = 0 **desliga** a função. Útil em emergência.
- Provisioned é configurada em **versão ou alias**, nunca em `$LATEST`.

## B6. Versões, aliases e layers

- **`$LATEST`**: a cópia editável. **Versão**: foto **imutável** (1, 2, 3...).
- **Alias**: apelido que aponta para uma versão (`prod` → 7). O cliente usa sempre o ARN do alias.
- **Weighted alias** (canary): divide o tráfego entre **no máximo 2 versões** publicadas, com a mesma execution role e a mesma DLQ.

```
Cliente → alias "prod" ─┬─ 90% → versão 7
                        └─ 10% → versão 8   (deu erro? volte para 100% na 7)
```

- **Layer**: pacote de dependências compartilhado entre funções. É extraído em `/opt`.
- **Extensions**: ferramentas que rodam ao lado da função (monitoramento, cache de segredos).

## B7. Permissões: duas direções

| | Pergunta | Exemplo |
|---|---|---|
| **Execution role** | O que a **função** pode acessar? | Ler do DynamoDB, escrever logs |
| **Resource-based policy** | Quem pode **chamar** a função? | S3, API Gateway, outra conta |

- Sem logs no CloudWatch? Falta a policy **`AWSLambdaBasicExecutionRole`** na role.

## B8. Lambda dentro da VPC

Por padrão, a Lambda roda fora da sua VPC e tem internet. Para acessar um **RDS privado**, conecte-a à VPC informando **subnets privadas** e um **security group**. A role precisa de **`AWSLambdaVPCAccessExecutionRole`**, para criar interfaces de rede (ENIs).

```
Lambda na VPC ─► RDS privado                           ✅
Lambda na VPC ─► internet                              ❌ precisa de NAT gateway
Lambda na VPC ─► S3 / DynamoDB sem internet            ✅ com gateway endpoint
```

> 🪤 Colocar a Lambda em subnet **pública não dá internet** a ela. É preciso subnet **privada + NAT gateway**.

**Muitas Lambdas abrindo conexões demais no RDS?** Use **RDS Proxy**, que compartilha um conjunto de conexões.

## B9. Configuração e extras

- **Variáveis de ambiente**: criptografadas em repouso com KMS. Para segredos, prefira **Secrets Manager** ou **Parameter Store**.
- **Function URL**: endereço HTTPS direto, sem API Gateway. Autenticação `AWS_IAM` ou `NONE`.
- **EFS**: para arquivos grandes ou compartilhados. A função precisa estar na VPC.
- **Response streaming**: envia a resposta aos poucos, até 200 MB.
- **Durable functions**: escrever em código fluxos de várias etapas, com pausas, que duram até 1 ano.
- **Evite recursão**: S3 chama a Lambda, que grava no **mesmo** bucket, que chama a Lambda... Use outro bucket ou filtre por prefixo.

```bash
# Invocar de forma assíncrona
aws lambda invoke --function-name pedidos --invocation-type Event \
  --cli-binary-format raw-in-base64-out --payload '{"id":"1"}' saida.json

# Publicar versão e fazer canary de 10%
aws lambda publish-version --function-name pedidos
aws lambda update-alias --function-name pedidos --name prod \
  --function-version 7 --routing-config 'AdditionalVersionWeights={"8"=0.1}'
```

## B10. Sintoma → causa → solução

| Sintoma | Causa provável | Solução |
|---|---|---|
| `Task timed out after 3.00 seconds` | Timeout padrão ou rede bloqueada | Aumentar o timeout e checar VPC e security group |
| 429 / Throttles | Concorrência esgotada | Pedir aumento, reservar, ou pôr SQS na frente |
| `AccessDeniedException` ao ler a tabela | Falta permissão na **execution role** | Ajustar a role |
| S3 não dispara a função | Falta **resource-based policy** | `aws lambda add-permission` |
| Sem logs | Role sem permissão de logs | `AWSLambdaBasicExecutionRole` |
| Perdeu internet ao entrar na VPC | Falta NAT gateway | Subnet privada + NAT |
| Mensagens SQS processadas 2 vezes | Visibility timeout curto | ≥ 6 × o timeout da função |
| Muitas conexões no RDS | Uma conexão por ambiente | RDS Proxy |
| `Runtime exited... signal: killed` | Faltou memória | Aumentar a memória |
| `IteratorAge` subindo | Consumo do stream atrasado | Mais shards, `ParallelizationFactor`, função mais rápida |

### ✍️ Minhas anotações — Lambda

-
-
-
-

---

# PARTE C — STEP FUNCTIONS

## C1. O que é, em uma frase

**Step Functions coordena várias etapas em um fluxo visual, cuidando de ordem, espera, erro e retry por você.**

**Analogia:** o maestro. Ele não toca nenhum instrumento, mas diz quem toca, quando, e o que fazer se alguém errar.

**Por que não Lambda chamando Lambda?** Você pagaria a primeira **esperando** a segunda, teria de escrever retry à mão e não veria onde parou.

## C2. 🔢 Standard vs Express

| | **Standard** | **Express** |
|---|---|---|
| Duração máxima | **1 ano** | **5 minutos** |
| Garantia | **Exactly-once** | Assíncrono: at-least-once. Síncrono: at-most-once |
| Cobrança | Por **transição de estado** | Por execuções, duração e memória |
| Histórico | No console (até 25.000 eventos) | Só no **CloudWatch Logs** |
| `.sync` e `.waitForTaskToken` | ✅ | ❌ |
| Use para | Pedidos, pagamentos, aprovação humana | Volume altíssimo e curto (IoT, streaming) |

**Payload entre estados: 256 KB.** Dado maior? Guarde no **S3** e passe só a chave.

## C3. Estados

| Estado | Faz | Equivalente em C# |
|---|---|---|
| **Task** | Executa trabalho (Lambda, DynamoDB, SQS...) | Chamar um método |
| **Choice** | Decide o caminho | `if / switch` |
| **Parallel** | Ramos **diferentes** ao mesmo tempo | `Task.WhenAll` |
| **Map** | **Mesma** etapa para cada item da lista | `foreach` paralelo |
| **Wait** | Espera | `Task.Delay` (sem pagar Lambda) |
| **Pass** | Passa ou transforma dados | Atribuição |
| **Succeed / Fail** | Termina | `return / throw` |

> Map em modo **Distributed** processa milhões de itens, como um CSV enorme no S3.

## C4. Retry e Catch

```json
{
  "StartAt": "Cobrar",
  "States": {
    "Cobrar": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": { "FunctionName": "cobrar", "Payload.$": "$" },
      "Retry": [{
        "ErrorEquals": ["Lambda.TooManyRequestsException"],
        "IntervalSeconds": 2, "MaxAttempts": 3, "BackoffRate": 2.0
      }],
      "Catch": [{
        "ErrorEquals": ["States.ALL"],
        "ResultPath": "$.erro",
        "Next": "EstornarPedido"
      }],
      "End": true
    },
    "EstornarPedido": { "Type": "Fail", "Error": "PagamentoFalhou" }
  }
}
```

- **Retry** acontece primeiro. Esgotou? Vai para o **Catch**.
- `BackoffRate: 2.0` dobra a espera: 2s, 4s, 8s.
- **`ResultPath: "$.erro"`** **acrescenta** o erro à entrada original. Sem ele, a saída **substitui** a entrada.
- `States.ALL` pega os erros em geral e deve ficar **sozinho e por último**.
- **Padrão Saga:** se a etapa 3 falha, o Catch chama etapas que **desfazem** a 1 e a 2.

**Filtros de dados, na ordem:** `InputPath` → `Parameters` → (executa) → `ResultSelector` → `ResultPath` → `OutputPath`.

## C5. Padrões de integração

| Padrão | Comportamento | Exemplo |
|---|---|---|
| **Request Response** | Chama e segue | Enviar mensagem ao SQS |
| **`.sync`** | Espera o **job terminar** | Rodar uma task ECS |
| **`.waitForTaskToken`** | **Pausa** até alguém devolver o token | **Aprovação humana**, sistema externo |

Quem recebe o token chama `SendTaskSuccess` ou `SendTaskFailure` para o fluxo continuar.

> 🪤 Step Functions chama **direto** muitos serviços AWS. Você não precisa de uma Lambda só para gravar no DynamoDB.

### ✍️ Minhas anotações — Step Functions

-
-
-

---

# 🪤 PEGADINHAS DO DIA 1

1. **Deny explícito vence sempre**, mesmo com dez Allows.
2. Quer mais **CPU** na Lambda? Aumente a **memória**. Não existe ajuste de CPU separado.
3. Mais memória pode sair **mais barato**, porque a função termina antes.
4. **Reserved** não elimina cold start. Quem elimina é **provisioned**.
5. Síncrono: a Lambda **não** faz retry. Quem repete é o cliente.
6. DLQ do SQS fica **na fila**. DLQ de invocação assíncrona fica **na função**.
7. Lambda em subnet pública **não** ganha internet.
8. Alias com peso aceita **no máximo 2 versões** e não aceita `$LATEST`.
9. Versão publicada é **imutável**, incluindo variáveis de ambiente.
10. Para SQS, quem precisa de permissão é a **execution role**, porque é a Lambda que vai buscar.
11. Express **não** suporta `.waitForTaskToken`. Aprovação humana = **Standard**.
12. `Parallel` = tarefas diferentes. `Map` = mesma tarefa para cada item.
13. Retry sem **jitter** pode piorar o throttling.
14. `--page-size` não reduz o resultado. `--max-items` reduz.
15. Credencial em variável de ambiente vem **antes** da role da EC2.

---

# 📝 MINI SIMULADO (14 questões, 28 minutos)

**1.** Uma Lambda faz cálculo pesado de CPU e demora 40 s com 512 MB. O uso de memória é baixo. Como reduzir o tempo com o MENOR esforço?

A. Dividir a função em duas
B. Aumentar a memória da função
C. Configurar reserved concurrency
D. Aumentar o `/tmp`

<details><summary>Resposta</summary>

**B.** A CPU cresce junto com a memória, mesmo que a memória não esteja cheia. **A** exige reescrever. **C** controla a quantidade de execuções, não a velocidade. **D** é disco.
</details>

**2.** Uma função acionada por SQS processa lotes de 10. Quando 1 mensagem falha, as 10 voltam para a fila. O que fazer?

A. Aumentar o timeout da função
B. Configurar uma DLQ na função
C. Ativar `ReportBatchItemFailures` e retornar os IDs que falharam
D. Trocar para uma fila FIFO

<details><summary>Resposta</summary>

**C.** Só as mensagens informadas voltam. **A** não trata erro. **B** vale para invocação assíncrona, não para SQS. **D** muda a ordem de entrega, não o tratamento do lote.
</details>

**3.** Uma API com Lambda em .NET tem latência alta na primeira chamada após períodos ociosos. O negócio exige latência previsível. Qual solução atende?

A. Provisioned concurrency em um alias
B. Reserved concurrency de 100
C. Aumentar o timeout
D. Invocar a função de forma assíncrona

<details><summary>Resposta</summary>

**A.** Mantém ambientes prontos. **B** garante capacidade, mas não aquece. **C** só evita o corte. **D** não devolve a resposta à API.
</details>

**4.** Uma Lambda foi conectada a uma VPC para acessar um RDS privado. Funcionou, mas ela parou de chamar uma API pública de pagamento. O que resolve?

A. Colocar a função em uma subnet pública
B. Criar um gateway endpoint
C. Liberar a porta 443 de entrada no security group
D. Usar subnets privadas com rota para um NAT gateway

<details><summary>Resposta</summary>

**D.** **A** não funciona, porque a Lambda não recebe IP público. **B** serve só para S3 e DynamoDB. **C** trata entrada, e o problema é saída e rota.
</details>

**5.** Um arquivo chega ao S3 e aciona uma Lambda. Os eventos que falham após todas as tentativas devem ser guardados **com os detalhes do erro**. Qual a melhor opção?

A. DLQ na função
B. Destination de falha (on-failure) apontando para uma fila SQS
C. Event source mapping com a fila
D. Reserved concurrency igual a 0

<details><summary>Resposta</summary>

**B.** O destination inclui a resposta e o erro. **A** envia só o evento. **C** é para consumir filas. **D** desliga a função.
</details>

**6.** Uma aplicação em EC2 tem uma IAM role com acesso ao S3, mas recebe `AccessDenied`. `aws sts get-caller-identity` mostra um IAM user antigo. Qual é a causa?

A. A role precisa ser recriada
B. O bucket está em outra região
C. Há credenciais em variáveis de ambiente ou no arquivo de credenciais
D. O IMDSv2 está ativo

<details><summary>Resposta</summary>

**C.** Essas fontes vêm antes da role na cadeia. **A** e **B** não explicam a identidade errada. **D** é suportado pelos SDKs atuais.
</details>

**7.** Um fluxo de reembolso precisa esperar a aprovação de um gerente, que pode levar dias. Qual a melhor solução?

A. Step Functions Standard com `.waitForTaskToken`
B. Step Functions Express com estado Wait
C. Lambda com `Task.Delay`
D. Fila SQS com visibility timeout de 5 dias

<details><summary>Resposta</summary>

**A.** Standard dura até 1 ano e pausa até receber o token. **B** dura no máximo 5 minutos. **C** estoura o timeout e paga a espera. **D** é impossível: o máximo é 12 horas.
</details>

**8.** A função A consome quase toda a concorrência da conta, e a função B, crítica, sofre throttling. Como garantir capacidade para B **sem custo adicional**?

A. Provisioned concurrency em B
B. Reserved concurrency em B
C. Aumentar a memória de B
D. Publicar uma nova versão de B

<details><summary>Resposta</summary>

**B.** Reserva uma fatia só para B, sem cobrança. **A** também separa capacidade, mas é paga. **C** e **D** não mexem na concorrência.
</details>

**9.** Uma equipe quer enviar 10% do tráfego para a nova versão de uma Lambda e voltar rápido se houver erro. **(Escolha 2)**

A. Publicar uma nova versão da função
B. Apontar o alias para `$LATEST` com peso de 10%
C. Configurar o alias com pesos entre as duas versões
D. Criar uma nova função e trocar o endereço no cliente
E. Usar reserved concurrency de 10%

<details><summary>Resposta</summary>

**A e C.** O weighted alias divide o tráfego entre duas versões **publicadas**. **B** não é permitido. **D** dá mais trabalho e exige mudar o cliente. **E** limita execuções, não divide tráfego.
</details>

**10.** Um lote com um registro corrompido do Kinesis falha sem parar e bloqueia o shard. Como isolar o registro e continuar? **(Escolha 2)**

A. Aumentar a retenção do stream
B. Ativar `BisectBatchOnFunctionError`
C. Configurar `MaximumRetryAttempts` e um destination de falha
D. Aumentar o número de consumidores
E. Configurar a DLQ da função para invocação assíncrona

<details><summary>Resposta</summary>

**B e C.** Dividem o lote e descartam o registro ruim depois de guardá-lo. **A** prolonga o bloqueio. **D** não resolve o registro ruim. **E** não se aplica a event source mapping.
</details>

**11.** Uma função recebe 400 requisições por segundo e cada uma dura 250 ms. Quantas execuções simultâneas são necessárias?

A. 25
B. 400
C. 100
D. 1.600

<details><summary>Resposta</summary>

**C.** 400 × 0,25 = 100.
</details>

**12.** Uma aplicação recebe `ThrottlingException` ao chamar uma API da AWS em picos. Qual a melhor prática?

A. Repetir imediatamente em loop
B. Trocar de região
C. Repetir a cada 1 segundo fixo
D. Repetir com exponential backoff e jitter

<details><summary>Resposta</summary>

**D.** Espalha as tentativas no tempo. **A** e **C** mantêm a pressão, e em C todos voltam juntos. **B** não trata a causa.
</details>

**13.** Em um fluxo do Step Functions, após um erro tratado por `Catch`, o estado seguinte não recebe mais os dados originais do pedido. O que corrigir?

A. Definir `ResultPath` como `$.erro` no Catch
B. Trocar para workflow Express
C. Aumentar `MaxAttempts`
D. Usar o estado Parallel

<details><summary>Resposta</summary>

**A.** O erro passa a ser anexado, em vez de substituir a entrada. As outras opções não tratam o fluxo de dados.
</details>

**14.** Uma Lambda abre uma conexão com o RDS a cada evento e o banco esgota as conexões em picos. **(Escolha 2)**

A. Criar a conexão fora do handler
B. Aumentar o `/tmp`
C. Mover a função para fora da VPC
D. Usar RDS Proxy
E. Desativar os logs

<details><summary>Resposta</summary>

**A e D.** Reaproveitam conexões dentro do ambiente e entre ambientes. **C** perderia o acesso ao banco privado. **B** e **E** não têm relação.
</details>

**Meu resultado:** ____ / 14

---

# 🧠 RESUMO DE 1 MINUTO

Cubra o lado direito e responda em voz alta.

| Pergunta | Resposta |
|---|---|
| Deny explícito x Allow? | Deny vence |
| Melhor forma de dar acesso a código? | IAM role |
| Como repetir após throttling? | Exponential backoff + jitter |
| Memória máxima da Lambda? | 10.240 MB |
| Timeout máximo? | Clássico 15 min, atual 30 min |
| 1 vCPU? | 1.769 MB |
| Payload síncrono? | 6 MB |
| Zip descompactado / imagem? | 250 MB / 10 GB |
| Quantas layers? | 5 |
| Concorrência padrão? | 1.000 por conta e região |
| Fórmula da concorrência? | req/s × duração |
| Cold start? | Provisioned concurrency ou SnapStart |
| Garantir e limitar? | Reserved concurrency |
| Retry assíncrono? | 2 novas tentativas |
| Visibility timeout com Lambda? | 6 × o timeout da função |
| S3 chama a Lambda como? | Assíncrono |
| Lambda na VPC com internet? | Subnet privada + NAT gateway |
| Muitas conexões no RDS? | RDS Proxy |
| Standard x Express? | 1 ano x 5 minutos |
| Aprovação humana? | Standard + `.waitForTaskToken` |
| Payload do Step Functions? | 256 KB (maior: S3) |

## ✍️ O que errei hoje e preciso rever amanhã

| Tema | O que pensei | O certo | Palavra que ignorei |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

---

## Links oficiais consultados

- [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) · [Timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html) · [Runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html) · [Política de runtimes](https://docs.aws.amazon.com/lambda/latest/dg/runtime-support-policy.html)
- [Concorrência](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html) · [SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html) · [Erros assíncronos](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html) · [SQS com Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html) · [Internet na VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html)
- [Standard vs Express](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html) · [Quotas do Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html)
- [Credenciais no SDK for .NET](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/creds-assign.html) · [Retry nos SDKs](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html) · [IMDS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
