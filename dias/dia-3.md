# DIA 3 — API Gateway, mensageria e containers

**Tempo:** cerca de 5h30 · **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª

| Bloco | Tempo |
|---|---|
| Revisão: pegadinhas do Dia 2 + erros do Dia 1 | 15 min |
| Parte A — API Gateway | 1h20 |
| Parte B — Mensageria (a mais importante) | 1h45 |
| Parte C — Containers | 1h10 |
| Pegadinhas + mini simulado | 45 min |
| Resumo + anotações | 15 min |

---

# PARTE A — API GATEWAY

## A1. O que é, em uma frase

**API Gateway é a porta de entrada das suas APIs: recebe, autentica, limita, transforma e encaminha para o backend.**

**Analogia:** a recepção de um prédio. Confere o crachá, controla a fila e indica a sala.

## A2. Três tipos

| | **REST API** | **HTTP API** | **WebSocket** |
|---|---|---|---|
| Resumo | Completa | Simples, **mais barata e rápida** | Conexão aberta nos dois sentidos |
| Cache | ✅ | ❌ | — |
| API keys e usage plans | ✅ | ❌ | — |
| Validação e transformação do corpo | ✅ | ❌ | — |
| Mock integration | ✅ | ❌ | — |
| Canary | ✅ | ❌ | — |
| AWS WAF, resource policy, endpoint privado | ✅ | ❌ | — |
| X-Ray | ✅ | ❌ | — |
| Deploy automático | ❌ | ✅ | — |
| Login por JWT | Cognito authorizer | **JWT authorizer** nativo | — |
| Use para | Precisa de algum recurso acima | Proxy simples para Lambda | **Chat, jogos, notificações** |

**Dica:** "menor custo" e nenhum recurso exclusivo citado → **HTTP API**. Falou em cache, API key, mock, validação ou WAF → **REST API**.

**Endpoints:** *edge-optimized* (usuários no mundo todo), *regional* (mesma região), *private* (só de dentro da VPC).

## A3. 🔢 Números para decorar

| Item | Valor | Como lembrar |
|---|---|---|
| Timeout de integração (REST) | **29 s** por padrão. Regional e privada podem pedir aumento | Passou → **504** |
| Timeout (HTTP API) | **30 s** fixo | |
| Payload | **10 MB** | Maior → presigned URL |
| Throttling da conta | **10.000 req/s**, burst **5.000**, por região | Passou → **429** |
| TTL do cache | Padrão **300 s**, máximo **3.600 s** | 0 desliga |
| Cache do authorizer | Padrão **300 s**, máximo **3.600 s** | |
| Tamanho do cache | 0,5 GB a 237 GB | |

> 🪤 A Lambda pode rodar por vários minutos, mas o **API Gateway desiste em 29 s**. Para tarefa longa: receba, coloque no **SQS ou Step Functions**, responda **202** e deixe o cliente consultar o status.

## A4. Integrações

| Tipo | O que acontece |
|---|---|
| **Lambda proxy** (`AWS_PROXY`) | Manda a requisição **inteira** e a Lambda devolve a resposta pronta. O mais usado |
| **Lambda não-proxy** (`AWS`) | Você transforma com **mapping templates** (linguagem VTL) |
| **HTTP / HTTP_PROXY** | Chama outro endereço HTTP |
| **AWS service** | Chama SQS, DynamoDB, Step Functions **sem Lambda** |
| **MOCK** | Responde sozinho, **sem backend**. Ótimo para testes |

Na proxy, a resposta precisa ter **este** formato, senão dá **502**:

```csharp
return new APIGatewayProxyResponse
{
    StatusCode = 200,
    Body = JsonSerializer.Serialize(pedido),   // sempre string
    Headers = new Dictionary<string, string>
    {
        ["Content-Type"] = "application/json",
        ["Access-Control-Allow-Origin"] = "https://meuapp.com"
    }
};
```

**Transformar XML antigo em JSON sem tocar no backend?** Integração não-proxy com **mapping template**.

**Request validation** (REST): rejeita com **400** antes de chegar à Lambda. Confere parâmetros obrigatórios e o corpo contra um **model** (JSON Schema). Economiza execução.

## A5. Stages e deploy

- Mudou a API? Ela **só vale depois do deploy** em um **stage** (`dev`, `prod`).
- URL: `https://{api-id}.execute-api.{região}.amazonaws.com/{stage}`
- **Stage variables**: "variáveis de ambiente" do stage. Uso clássico: `${stageVariables.alias}` para o stage `prod` chamar o alias `prod` da Lambda.
  - 🪤 Cada alias precisa de permissão própria (`aws lambda add-permission`).
- **Canary** no stage: manda um percentual do tráfego para o novo deploy.
- **Custom domain**: usa certificado do **ACM**. Edge-optimized: certificado em **us-east-1**. Regional: na **mesma região**.
- **OpenAPI/Swagger**: importa e exporta a definição da API.

## A6. Autorização

| Método | Quando |
|---|---|
| **IAM** (SigV4) | Quem chama já tem credenciais AWS (outro serviço, outra conta) |
| **Cognito User Pools** | Usuários do app fazem login. **Sem código** |
| **Lambda authorizer** | Token de terceiros, regra própria. Devolve uma **policy IAM** |
| **API key** | 🪤 **Não é autenticação!** Só identifica o cliente para limites de uso |

- Lambda authorizer **TOKEN**: recebe só o token. **REQUEST**: recebe headers, query strings e contexto (recomendado pela AWS).
- O resultado fica em cache. Permissão revogada continua valendo? Reduza o TTL do authorizer.

## A7. Throttling e cache

- **Usage plan + API key**: planos Básico e Premium, com **rate**, **burst** e **quota** (por dia, semana ou mês). O cliente envia `x-api-key`.
- Um cliente consome tudo? Limite **por cliente** com usage plan, ou **por método** no stage.
- **Cache** (REST): por stage, só GET por padrão. Para forçar dado novo, o cliente envia `Cache-Control: max-age=0` e precisa da permissão `execute-api:InvalidateCache`.

## A8. CORS

Com **Lambda proxy**, os headers de CORS vêm **da Lambda**. O API Gateway responde só o `OPTIONS` (*preflight*). Esquecer um dos dois é a causa número 1 de erro de CORS.

## A9. Erros

| Código | Causa comum |
|---|---|
| **400** | Validação falhou |
| **401** | Token ausente ou inválido |
| **403** | Sem permissão, WAF bloqueou, API key inválida, caminho inexistente ("Missing Authentication Token") |
| **429** | Throttling ou quota |
| **500** | Erro interno, muitas vezes de configuração ou permissão |
| **502** | **Resposta da Lambda em formato errado**, ou a Lambda quebrou |
| **503** | Backend indisponível |
| **504** | **Timeout** da integração (29 s) |

**Métricas:** `Latency` é o total. `IntegrationLatency` é só o backend. Latency alta com IntegrationLatency baixa = o problema está no API Gateway (por exemplo, no authorizer).

### ✍️ Minhas anotações — API Gateway

-
-
-

---

# PARTE B — MENSAGERIA

## B1. Por que desacoplar

```
Acoplado:     API ──► Estoque ──► E-mail ──► Nota     (um cai, todos caem)
Desacoplado:  API ──► fila ──► cada um processa no seu ritmo
```

**Analogia:** no balcão, o garçom pendura o pedido na cozinha e vai atender outra mesa. Ele não fica parado esperando o prato.

## B2. ⭐ Qual escolher? (decore esta tabela)

| | **SQS** | **SNS** | **EventBridge** | **Kinesis Data Streams** |
|---|---|---|---|---|
| Ideia | Fila | Alto-falante | Roteador de eventos | Esteira de dados |
| Modelo | Consumidor **puxa** | **Empurra** para todos | **Empurra** por regras | Consumidor **puxa** |
| Consumidores | **1 grupo** por mensagem | Muitos | Muitos | Muitos, independentes |
| Guarda? | Até **14 dias** | Não | Só com **archive** | 24 h a **365 dias** |
| Reler (replay)? | ❌ | ❌ | ✅ com archive | ✅ |
| Ordem | Só **FIFO** | Só **FIFO** | Não garantida | **Por shard** |
| Palavra-chave | "desacoplar", "absorver pico" | "fan-out", "notificar vários" | "SaaS", "regras por conteúdo", "agendar" | "tempo real", "streaming", "clickstream" |

## B3. SQS

### 🔢 Números

| Item | Valor |
|---|---|
| Tamanho da mensagem | Clássico: **256 KB**. Atual: **1 MB** |
| Retenção | Padrão **4 dias**, máximo **14 dias**, mínimo 60 s |
| Visibility timeout | Padrão **30 s**, máximo **12 h** |
| Long polling | Até **20 s** |
| Delay queue | Até **15 min** |
| Lote | **10** mensagens |
| FIFO sem high throughput | **300** operações/s, **3.000** mensagens/s com lote |
| Deduplicação FIFO | Janela de **5 min** |

### Standard x FIFO

| | Standard | FIFO |
|---|---|---|
| Vazão | Quase ilimitada | Limitada (há modo high throughput) |
| Ordem | Melhor esforço | **Garantida dentro do message group** |
| Entrega | **Pelo menos 1 vez** (pode duplicar) | Processamento exatamente uma vez |
| Nome | Livre | Termina em **`.fifo`** |

- **`MessageGroupId`**: ordem **por grupo**. Use `ClienteId` para manter a ordem de cada cliente e processar vários clientes em paralelo.
- **`MessageDeduplicationId`**: ignora repetidas por 5 minutos.

### Visibility timeout

```
Recebeu ──► mensagem INVISÍVEL por 30 s ──► processou? DELETE
                                        └─► não deletou? VOLTA para a fila
```

- Processada **duas vezes**? O visibility timeout é menor que o tempo de processamento. Aumente-o ou chame **`ChangeMessageVisibility`** no meio do trabalho.
- 🪤 Receber **não apaga**. Você precisa chamar `DeleteMessage`.

### Polling, DLQ e mensagens grandes

- **Long polling** (`WaitTimeSeconds` de 1 a 20): espera chegar mensagem. **Menos respostas vazias = menor custo.** Short polling volta na hora, mesmo vazio.
- **DLQ**: após **`maxReceiveCount`** recebimentos sem sucesso, a mensagem vai para lá. A DLQ de uma fila FIFO também é **FIFO**. Corrigiu o bug? Use **redrive** para devolver as mensagens à fila original.
- **Mensagem maior que o limite:** arquivo no **S3** e só a referência na fila. É o que a **Extended Client Library** faz (até 2 GB).
- Escalar consumidores: Auto Scaling pela métrica **`ApproximateNumberOfMessagesVisible`**.

```csharp
var resp = await sqs.ReceiveMessageAsync(new ReceiveMessageRequest
{
    QueueUrl = url,
    MaxNumberOfMessages = 10,   // lote: menos chamadas
    WaitTimeSeconds = 20        // long polling
});
foreach (var m in resp.Messages ?? [])            // na v4 do SDK pode vir null
{
    await Processar(m.Body);
    await sqs.DeleteMessageAsync(url, m.ReceiptHandle); // só depois do sucesso
}
```

## B4. SNS

Publica uma vez e **todos os assinantes** recebem: SQS, Lambda, HTTP/S, e-mail, SMS, Firehose.

**Fan-out (cai muito):**

```
               ┌──► SQS estoque ──► serviço A
Pedido ──► SNS ┼──► SQS nota    ──► serviço B
               └──► SQS e-mail  ──► serviço C
```

Por que SQS no meio? Se um serviço estiver fora do ar, a mensagem **espera na fila dele**. Os outros seguem normais.

- **Filter policy**: cada assinante recebe só o que interessa (`"tipo": ["cancelado"]`). Evita código de filtro no consumidor.
- **Raw message delivery**: entrega o texto puro, sem o envelope JSON do SNS.
- **SNS FIFO**: ordem e deduplicação, com SQS.
- Tamanho: **256 KB** por padrão. Hoje é configurável até **1 MB** no tópico (só para assinantes SQS, Lambda e Firehose).
- 🪤 A fila precisa de uma **queue policy** que permita ao SNS gravar nela.

## B5. EventBridge

Recebe eventos e, conforme **regras**, envia aos destinos.

| Peça | O que é |
|---|---|
| **Event bus** | O canal. `default` recebe eventos da AWS, *custom* os seus, *partner* os de SaaS |
| **Rule** | Padrão (*event pattern*) + até **5 destinos** |
| **Scheduler** | Agenda: uma vez ou com cron e rate, com fuso horário |
| **Pipes** | Liga **uma** origem a **um** destino, com filtro e enriquecimento |
| **Schema registry** | Catálogo do formato dos eventos. Gera classes de código |
| **Archive e replay** | Guarda e reenvia eventos antigos |

```json
{
  "source": ["loja.pedidos"],
  "detail-type": ["PedidoCriado"],
  "detail": { "total": [{ "numeric": [">", 1000] }] }
}
```

```csharp
var r = await eb.PutEventsAsync(new PutEventsRequest
{
    Entries = [ new PutEventsRequestEntry
    {
        EventBusName = "loja", Source = "loja.pedidos",
        DetailType = "PedidoCriado", Detail = JsonSerializer.Serialize(pedido)
    }]
});
if (r.FailedEntryCount > 0) { /* HTTP 200 não garante que todos entraram */ }
```

- Falha no destino: tenta por até **24 h e 185 vezes**. Depois disso o evento se perde, a menos que você configure uma **DLQ**.
- Tamanho: clássico **256 KB**, atual **1 MB**. Até 10 eventos por chamada.

**SNS ou EventBridge?** Muitos assinantes e simplicidade → SNS. Filtro rico, eventos de serviços AWS ou SaaS, agenda, replay → EventBridge.

## B6. Kinesis Data Streams

**Shard** é uma faixa da esteira. Mais shards = mais vazão.

| Item | Por shard |
|---|---|
| Escrita | **1 MB/s ou 1.000 registros/s** |
| Leitura compartilhada | **2 MB/s para todos** os consumidores juntos |
| **Enhanced fan-out** | **2 MB/s para cada** consumidor, cerca de 70 ms |
| Registro | Clássico: **1 MB**. Atual: até **10 MB** |
| Retenção | Padrão **24 h**, máximo **365 dias** |

- **Partition key** decide o shard. Mesma chave → mesmo shard → **ordem garantida**.
- **`ProvisionedThroughputExceededException`**: passou do limite ou há **hot shard**. Solução: chave mais variada, **split** de shards (dividir), backoff, ou modo **on-demand**.
- Shards ociosos e custo alto? **Merge** (juntar).
- **KCL** (Kinesis Client Library): divide os shards entre os workers e guarda o progresso no **DynamoDB**. Máximo útil: **1 worker por shard**. 6 shards e 8 workers = 2 parados.

**Quantos shards?** Pegue o **maior** entre: MB/s de entrada ÷ 1, registros/s ÷ 1.000, MB/s de saída ÷ 2.
Ex.: 5 MB/s e 3.000 registros/s → maior entre 5 e 3 = **5 shards**.

## B7. Amazon Data Firehose

**Entrega** dados em S3, Redshift, OpenSearch, Splunk, Snowflake ou HTTP, **sem código e sem gerenciar shards**.

| | Data Streams | Firehose |
|---|---|---|
| Objetivo | **Processar** em tempo real | **Entregar** em um destino |
| Latência | Milissegundos | Quase tempo real (junta em buffer, de 60 a 900 s) |
| Replay | ✅ | ❌ |
| Gestão | Shards ou on-demand | Nenhuma |

Firehose ainda pode **transformar com Lambda** e converter para Parquet.

## B8. Sintoma → causa → solução

| Sintoma | Causa | Solução |
|---|---|---|
| Mensagem processada em dobro | Visibility timeout curto | Aumentar + idempotência |
| Custo alto com fila vazia | Short polling | Long polling de 20 s |
| Mensagem volta para sempre | Sem DLQ | DLQ + `maxReceiveCount` |
| FIFO lenta | Um único `MessageGroupId` | Mais grupos |
| SNS não chega na SQS | Falta queue policy | Permitir `sns.amazonaws.com` |
| Kinesis com throttling em 1 shard | Partition key ruim | Chave de alta cardinalidade |
| Vários consumidores lentos no Kinesis | Dividem os 2 MB/s | Enhanced fan-out |

### ✍️ Minhas anotações — Mensageria

-
-
-
-

---

# PARTE C — CONTAINERS

## C1. O que é, em uma frase

**Container é sua aplicação empacotada com tudo de que precisa, rodando igual em qualquer lugar.** A **imagem** é a receita pronta, e o container é o prato servido.

| Serviço | Papel |
|---|---|
| **ECR** | Guarda as imagens |
| **ECS** | Orquestra containers, do jeito AWS (mais simples) |
| **EKS** | Orquestra com **Kubernetes** (padrão de mercado, mais complexo) |
| **Fargate** | Roda containers **sem servidor** para gerenciar, com ECS ou EKS |

**Container ou Lambda?** Processo longo, carga constante, porta aberta ou aplicação já existente → container. Evento curto e irregular → Lambda.

## C2. Dockerfile para .NET 8 (multi-stage)

```dockerfile
# Etapa 1: compila (imagem grande, com SDK)
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore            # fica em cache se o csproj não mudar
COPY . .
RUN dotnet publish -c Release -o /app

# Etapa 2: só o necessário para rodar (imagem pequena)
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
USER $APP_UID                 # não roda como root
EXPOSE 8080
ENTRYPOINT ["dotnet", "Api.dll"]
```

**Cai na prova:** *multi-stage* reduz o tamanho. Copiar primeiro o que muda **menos** aproveita o cache. **Nunca** ponha segredo na imagem.

## C3. ECR

```bash
aws ecr get-login-password --region sa-east-1 | \
  docker login --username AWS --password-stdin 111122223333.dkr.ecr.sa-east-1.amazonaws.com
docker build -t api .
docker tag api:latest 111122223333.dkr.ecr.sa-east-1.amazonaws.com/api:1.4.2
docker push 111122223333.dkr.ecr.sa-east-1.amazonaws.com/api:1.4.2
```

| Recurso | Para quê |
|---|---|
| **Tag immutability** | Ninguém sobrescreve uma tag. Erro: `ImageTagAlreadyExistsException` |
| **Lifecycle policy** | Apaga imagens antigas ("manter as últimas 10"). Reduz custo |
| **Basic scanning** | Vulnerabilidades do sistema operacional, manual ou no push |
| **Enhanced scanning** | Com Amazon Inspector: sistema **e bibliotecas**, de forma **contínua** |

> 🪤 Evite `latest` em produção: você não sabe qual código está rodando. Use versão ou hash do commit.

## C4. ECS

```
Cluster
 └── Service  (mantém N cópias, liga ao ALB, faz deploy)
      └── Task  (1 ou mais containers rodando juntos)
           └── criada a partir da Task definition  (a "receita": imagem, CPU, memória, portas, roles)
```

### ⭐ Task role x execution role (questão quase certa)

| | **Task execution role** | **Task role** |
|---|---|---|
| Quem usa | O **agente do ECS** | O **seu código** |
| Para quê | Baixar imagem do ECR, enviar logs, buscar segredos na inicialização | Acessar DynamoDB, S3, SQS... |
| Erro típico | `CannotPullContainerError`, container não inicia | `AccessDenied` dentro da aplicação |

**Analogia:** a execution role é a equipe que **monta o palco**. A task role é o **artista**.

```json
{
  "family": "api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256", "memory": "512",
  "executionRoleArn": "arn:aws:iam::111122223333:role/ecsExec",
  "taskRoleArn": "arn:aws:iam::111122223333:role/apiTask",
  "containerDefinitions": [{
    "name": "api",
    "image": "111122223333.dkr.ecr.sa-east-1.amazonaws.com/api:1.4.2",
    "portMappings": [{ "containerPort": 8080 }],
    "secrets": [{ "name": "DB_SENHA", "valueFrom": "arn:aws:secretsmanager:sa-east-1:111122223333:secret:db" }],
    "healthCheck": { "command": ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"] },
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": { "awslogs-group": "/ecs/api", "awslogs-region": "sa-east-1", "awslogs-stream-prefix": "api" }
    }
  }]
}
```

> O `curl` do health check precisa existir dentro da imagem.

### Fargate x EC2

| | **Fargate** | **EC2** |
|---|---|---|
| Servidores | AWS cuida | Você cuida |
| Palavra-chave | "menor esforço operacional" | "GPU", "controle da instância", "instâncias reservadas" |
| Rede | Sempre `awsvpc` (cada task tem IP próprio) | Vários modos |

### Deploy no ECS

| Estratégia | Como | Detalhe |
|---|---|---|
| **Rolling** | Troca aos poucos | Controlado por `minimumHealthyPercent` e `maximumPercent` |
| **Blue/green** | Sobe o novo ao lado, testa e vira o tráfego | Nativo do ECS, ou com **CodeDeploy** |
| **Canary** | Uma parte do tráfego primeiro, depois o resto | |

- **Deployment circuit breaker**: detecta tasks que não sobem e faz **rollback automático** (no rolling update).
- Para publicar versão nova: registre **nova revisão** da task definition e atualize o service.
- **Placement** (só EC2): `binpack` (economiza máquinas), `spread` (espalha nas AZs), `random`.
- Volume compartilhado entre tasks: **EFS**.

## C5. EKS, o básico

| Termo | O que é |
|---|---|
| **Pod** | Menor unidade: um ou mais containers |
| **Deployment** | Mantém N pods e faz rolling update |
| **Service** | Endereço estável para os pods |
| **Manifest** | Arquivo YAML aplicado com `kubectl apply -f` |

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: api }
spec:
  replicas: 3
  selector: { matchLabels: { app: api } }
  template:
    metadata: { labels: { app: api } }
    spec:
      containers:
        - name: api
          image: 111122223333.dkr.ecr.sa-east-1.amazonaws.com/api:1.4.2
          livenessProbe:  { httpGet: { path: /health/live,  port: 8080 } }
          readinessProbe: { httpGet: { path: /health/ready, port: 8080 } }
```

| Probe | Pergunta | Se falhar |
|---|---|---|
| **Liveness** | Está vivo? | **Reinicia** o container |
| **Readiness** | Pode receber tráfego? | **Tira do balanceamento**, sem reiniciar |

> 🪤 Banco fora do ar? Isso deve falhar o **readiness**, não o liveness. Senão, todos os pods reiniciam sem parar.

Permissão AWS por pod: **EKS Pod Identity** ou **IRSA** (IAM roles for service accounts). Não dê permissão demais à role do nó.

## C6. Situação de outras ferramentas

- **App Runner**: não aceita clientes novos. A AWS indica o **ECS Express Mode**, que configura o serviço com bons padrões.
- **AWS Copilot CLI**: o suporte terminou em 12/06/2026, mas o guia da prova ainda cita "Copilot environments". Saiba apenas que era uma CLI para publicar no ECS com **ambientes separados** (test, prod).

## C7. Sintoma → causa → solução

| Sintoma | Causa | Solução |
|---|---|---|
| `CannotPullContainerError` | Execution role sem ECR, ou sem rota de rede | Corrigir a role. Subnet privada: NAT ou VPC endpoints |
| App recebe `AccessDenied` | **Task role** | Ajustar a task role |
| Exit code **137** | Memória estourou (OOM) | Aumentar a memória |
| Task reinicia em loop | Health check falha ou app quebra | Ver logs e dar mais tempo com `startPeriod` |
| Sem logs | Falta `awslogs` ou permissão na execution role | Configurar |

### ✍️ Minhas anotações — Containers

-
-
-

---

# 🪤 PEGADINHAS DO DIA 3

1. API key **não autentica** ninguém.
2. **502** = resposta da Lambda malformada. **504** = timeout.
3. Mudou a API REST e nada mudou? Faltou **deploy no stage**.
4. CORS com Lambda proxy: os headers vêm **do código**.
5. HTTP API **não** tem cache, API keys nem mock.
6. SQS: receber não apaga a mensagem.
7. FIFO garante ordem **por message group**, não pela fila toda em paralelo.
8. Long polling reduz **custo** e respostas vazias.
9. SNS não guarda mensagem. Precisa de durabilidade? **SNS + SQS**.
10. Regra do EventBridge: **5** destinos.
11. `PutEvents` com HTTP 200 pode ter falhas em `FailedEntryCount`.
12. KCL: mais workers que shards **não ajuda**.
13. Firehose não tem replay.
14. Código sem permissão → **task role**. Imagem não baixa → **execution role**.
15. Liveness reinicia. Readiness só tira do tráfego.

---

# 📝 MINI SIMULADO (15 questões, 30 minutos)

**1.** Uma API REST com Lambda proxy devolve 502, mas o log mostra que a função terminou sem erro. Qual é a causa provável?

A. Throttling
B. A resposta não tem o formato esperado (statusCode, body)
C. O timeout de 29 s foi excedido
D. API key inválida

<details><summary>Resposta</summary>

**B.** **A** seria 429, **C** seria 504 e **D** seria 403.
</details>

**2.** Um relatório leva 4 minutos. O cliente chama a API e recebe 504. Qual é a melhor solução?

A. Aumentar a memória da Lambda
B. Ativar cache na API
C. Trocar para HTTP API
D. Enfileirar o pedido, responder 202 e oferecer um endpoint de status

<details><summary>Resposta</summary>

**D.** O padrão assíncrono foge do limite de integração. **A** pode não bastar. **B** não ajuda na primeira chamada. **C** tem limite de 30 s.
</details>

**3.** O front-end precisa começar antes do backend existir. Como oferecer respostas fixas com o MENOR esforço?

A. Mock integration em uma REST API
B. Lambda com respostas fixas
C. Um EC2 com servidor fake
D. Mock integration em uma HTTP API

<details><summary>Resposta</summary>

**A.** Sem backend nenhum. **B** e **C** exigem código. **D** não existe em HTTP API.
</details>

**4.** Uma empresa vende acesso à API em planos com limites mensais diferentes. O que usar?

A. Cognito User Pools
B. Stage variables
C. Usage plans com API keys
D. Lambda authorizer sem cache

<details><summary>Resposta</summary>

**C.** Quota e throttling por cliente. **A** e **D** autenticam, mas não controlam quota. **B** é configuração.
</details>

**5.** Consumidores em EC2 processam mensagens SQS em até 2 minutos, e algumas são processadas duas vezes. O visibility timeout é 30 s. O que fazer?

A. Ativar long polling
B. Aumentar o visibility timeout para mais de 2 minutos
C. Reduzir a retenção
D. Criar uma DLQ

<details><summary>Resposta</summary>

**B.** A mensagem reaparece antes do fim do processamento. **A** reduz custo. **C** e **D** não evitam a duplicidade.
</details>

**6.** Um evento de pedido deve ser processado por 3 sistemas independentes, e nenhum pode perder mensagens se ficar fora do ar. Qual arquitetura?

A. Uma fila SQS lida pelos 3
B. SNS com 3 endpoints HTTP
C. Lambda chamando os 3 em sequência
D. SNS com 3 filas SQS assinantes

<details><summary>Resposta</summary>

**D.** Fan-out com durabilidade. **A** entrega cada mensagem a um só. **B** pode perder após os retries. **C** é acoplado.
</details>

**7.** Transações bancárias devem ser processadas em ordem **por conta**, com o máximo de paralelismo. Como?

A. FIFO com `MessageGroupId` igual ao número da conta
B. FIFO com um único `MessageGroupId`
C. Fila standard com timestamp
D. FIFO com um `MessageGroupId` aleatório por mensagem

<details><summary>Resposta</summary>

**A.** Ordem dentro da conta, e contas em paralelo. **B** serializa tudo. **C** não garante ordem. **D** perde a ordem da conta.
</details>

**8.** Um stream do Kinesis tem 4 shards e 3 aplicações leitoras, todas lentas por disputarem a leitura. O que resolve com menor latência?

A. Aumentar a retenção
B. Trocar por Firehose
C. Enhanced fan-out
D. Diminuir os shards

<details><summary>Resposta</summary>

**C.** 2 MB/s dedicados por consumidor em cada shard. **A** não muda a vazão. **B** perde o tempo real. **D** piora.
</details>

**9.** Cliques de um site chegam a 8 MB/s com 5.000 registros/s. Quantos shards no mínimo, só pela escrita?

A. 4
B. 5
C. 13
D. 8

<details><summary>Resposta</summary>

**D.** Maior entre 8 ÷ 1 = 8 e 5.000 ÷ 1.000 = 5.
</details>

**10.** Uma equipe quer gravar logs de streaming no S3, com pequenas transformações, sem gerenciar infraestrutura. Atraso de alguns minutos é aceitável. O que usar?

A. Kinesis Data Streams com KCL em EC2
B. Amazon Data Firehose com transformação em Lambda
C. SQS FIFO
D. EventBridge Scheduler

<details><summary>Resposta</summary>

**B.** Entrega gerenciada. **A** tem servidor. **C** exige escrever o consumidor. **D** é agenda.
</details>

**11.** Uma task no Fargate inicia, mas a aplicação recebe `AccessDenied` ao gravar no DynamoDB. O que ajustar?

A. A task role
B. A task execution role
C. O security group
D. A policy do ECR

<details><summary>Resposta</summary>

**A.** É a identidade do código. **B** é do agente, e a task já iniciou. **C** daria timeout. **D** trata imagens.
</details>

**12.** Uma tag de imagem foi sobrescrita e a produção passou a rodar código errado. Como impedir isso?

A. Lifecycle policy
B. Enhanced scanning
C. Tag immutability no repositório ECR
D. Usar sempre `latest`

<details><summary>Resposta</summary>

**C.** **A** apaga imagens antigas. **B** busca vulnerabilidades. **D** piora.
</details>

**13.** Uma aplicação faz polling constante em uma fila quase sempre vazia, e o custo está alto. Qual é a ação mais simples?

A. Configurar `ReceiveMessageWaitTimeSeconds` para 20
B. Trocar para fila FIFO
C. Reduzir o visibility timeout
D. Aumentar a retenção

<details><summary>Resposta</summary>

**A.** É o long polling. As outras não reduzem chamadas vazias.
</details>

**14.** Pods no EKS recebem tráfego antes de carregar o cache inicial e devolvem erros. Além disso, pods travados nunca reiniciam. **(Escolha 2)**

A. Configurar readiness probe
B. Aumentar o número de réplicas
C. Configurar liveness probe
D. Usar `latest` na imagem
E. Remover os health checks

<details><summary>Resposta</summary>

**A e C.** Readiness segura o tráfego até estar pronto, e liveness reinicia o que travou. **B** só multiplica o problema. **D** e **E** pioram.
</details>

**15.** Um sistema precisa reagir a eventos de um parceiro SaaS, filtrar pelo conteúdo e poder reprocessar eventos antigos. **(Escolha 2)**

A. SQS standard
B. EventBridge com partner event bus e rules
C. SNS com e-mail
D. Archive e replay do EventBridge
E. Delay queue

<details><summary>Resposta</summary>

**B e D.** São os recursos próprios para SaaS e reprocessamento. **A**, **C** e **E** não integram SaaS nem fazem replay.
</details>

**Meu resultado:** ____ / 15

---

# 🧠 RESUMO DE 1 MINUTO

| Pergunta | Resposta |
|---|---|
| Timeout do API Gateway? | 29 s (HTTP API: 30 s) |
| Payload? | 10 MB |
| Throttling da conta? | 10.000/s, burst 5.000 |
| 502 x 504? | Resposta malformada x timeout |
| Mais barata e simples? | HTTP API |
| Cache, mock, API key, WAF? | REST API |
| Chat em tempo real? | WebSocket |
| Token de terceiros? | Lambda authorizer |
| SQS: retenção? | 4 dias, máximo 14 |
| SQS: visibility? | 30 s, máximo 12 h |
| SQS: long polling? | 20 s |
| SQS: tamanho? | Clássico 256 KB, atual 1 MB |
| Ordem por cliente? | FIFO + MessageGroupId |
| Fan-out durável? | SNS + SQS |
| Agendar? | EventBridge Scheduler |
| 1 shard? | 1 MB/s ou 1.000 reg/s na entrada, 2 MB/s na saída |
| Leitura dedicada? | Enhanced fan-out |
| Entregar no S3 sem gestão? | Firehose |
| Código acessa AWS no ECS? | Task role |
| Baixar imagem e logs? | Execution role |
| Container sem servidor? | Fargate |
| Rollback automático no ECS rolling? | Circuit breaker |

## ✍️ O que errei hoje e preciso rever amanhã

| Tema | O que pensei | O certo | Palavra que ignorei |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

---

## Links oficiais consultados

- API Gateway: [Limites REST](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html) · [Limites HTTP](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-quotas.html) · [REST vs HTTP](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html) · [Cache](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html) · [Lambda authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-use-lambda-authorizer.html)
- SQS: [Mensagens](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html) · [Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) · [SNS: mensagens grandes](https://docs.aws.amazon.com/sns/latest/dg/large-message-payloads.html)
- [EventBridge quotas](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-quota.html) · [PutEvents](https://docs.aws.amazon.com/eventbridge/latest/APIReference/API_PutEvents.html) · [Kinesis](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html) · [Firehose](https://docs.aws.amazon.com/firehose/latest/dev/limits.html)
- Containers: [Execution role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html) · [Circuit breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html) · [Blue/green](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-blue-green.html) · [ECR scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html) · [App Runner](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html) · [Copilot](https://aws.github.io/copilot-cli/)
