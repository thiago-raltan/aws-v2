# DIA 5 — Deploy, infraestrutura como código, observabilidade e otimização

**Tempo:** cerca de 5h45 · **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª

| Bloco | Tempo |
|---|---|
| Revisão: pegadinhas do Dia 4 + erros do Dia 3 | 15 min |
| Parte A — CI/CD | 1h30 |
| Parte B — CloudFormation, SAM e CDK | 1h15 |
| Parte C — Observabilidade | 1h10 |
| Parte D — Troubleshooting e otimização | 35 min |
| Pegadinhas + mini simulado | 45 min |
| Resumo + anotações | 15 min |

> É o último dia de conteúdo novo. Daqui em diante, só simulados e revisão.

---

# PARTE A — CI/CD

## A1. O mapa

**CI** (integração contínua): cada commit é compilado e testado. **CD** (entrega contínua): o que passou vai para os ambientes.

```
Código ──► CodeBuild ──► CodeDeploy ──► Produção
(GitHub)   compila e     publica
           testa
└──────────── CodePipeline (orquestra tudo) ────────────┘
```

| Serviço | Papel | Arquivo |
|---|---|---|
| **CodeCommit** | Git privado da AWS (fora da lista oficial da prova) | — |
| **CodeArtifact** | Repositório de pacotes (**NuGet**, npm, Maven) | — |
| **CodeBuild** | Compila e testa | **`buildspec.yml`** |
| **CodeDeploy** | Publica em EC2, Lambda e ECS | **`appspec.yml`** |
| **CodePipeline** | Orquestra | — |

**Analogia:** CodeBuild é a cozinha, CodeDeploy é o entregador e CodePipeline é o gerente.

## A2. CodeBuild

```yaml
version: 0.2
env:
  variables:
    CONFIG: Release
  parameter-store:
    API_URL: /loja/prod/api-url
  secrets-manager:
    TOKEN: loja/nuget:token          # nunca escreva segredo em "variables"
phases:
  install:
    runtime-versions: { dotnet: 8.0 }
  pre_build:
    commands:
      - dotnet restore
  build:
    commands:
      - dotnet build -c $CONFIG --no-restore
      - dotnet test -c $CONFIG --no-build --logger trx --results-directory ./testes
  post_build:
    commands:
      - dotnet publish src/Api -c $CONFIG -o saida
reports:
  testes:
    files: ['**/*.trx']
    base-directory: testes
    file-format: VISUALSTUDIOTRX
artifacts:
  base-directory: saida
  files: ['**/*']
cache:
  paths: ['/root/.nuget/packages/**/*']
```

- Fica na **raiz** do código. Fases: **`install` → `pre_build` → `build` → `post_build`**.
- Build lento baixando pacotes → **cache** (S3 ou local).
- Precisa acessar RDS privado → configurar o projeto **na VPC**.
- Construir imagem Docker → ativar **privileged mode**.
- Logs no CloudWatch. Dá para testar localmente com o **CodeBuild agent**.

**CodeArtifact:** login com `aws codeartifact login --tool dotnet ...`. O token dura até **12 h**. Um repositório pode ter *upstream*, buscando no NuGet público e guardando cópia.

## A3. CodeDeploy

### Estratégias

| Destino | Tipos |
|---|---|
| **EC2 / on-premises** | In-place ou blue/green. `AllAtOnce`, `HalfAtATime`, **`OneAtATime`** (padrão). Precisa do **CodeDeploy agent** instalado |
| **Lambda** | Desvia tráfego no **alias**: Canary, Linear, AllAtOnce |
| **ECS** | Blue/green com ALB: Canary, Linear, AllAtOnce |

| Nome | Significado |
|---|---|
| `Canary10Percent5Minutes` | 10% agora, espera 5 min, depois **os 90% de uma vez** |
| `Linear10PercentEvery1Minute` | **Mais 10% a cada minuto** até 100% |
| `AllAtOnce` | Tudo de uma vez |

> 🪤 **Canary = 2 passos. Linear = vários passos iguais.**

### appspec e hooks

```yaml
# EC2
version: 0.0
os: linux
files:
  - source: /
    destination: /var/www/api
hooks:
  ApplicationStop:   [{ location: scripts/parar.sh }]
  AfterInstall:      [{ location: scripts/permissoes.sh }]
  ApplicationStart:  [{ location: scripts/iniciar.sh }]
  ValidateService:   [{ location: scripts/testar.sh, timeout: 60 }]
```

**Ordem no EC2 (decore a parte em negrito):**

**ApplicationStop → DownloadBundle → BeforeInstall → Install → AfterInstall → ApplicationStart → ValidateService**

Com load balancer, há *BlockTraffic* antes e *AllowTraffic* depois. Você **não** pode pôr script em `DownloadBundle`, `Install`, `BlockTraffic` e `AllowTraffic`.

| Destino | Hooks (funções Lambda de validação) |
|---|---|
| **Lambda** | `BeforeAllowTraffic`, `AfterAllowTraffic` |
| **ECS** | `BeforeInstall`, `AfterInstall`, **`AfterAllowTestTraffic`**, `BeforeAllowTraffic`, `AfterAllowTraffic` |

**Rollback:** automático quando o deploy falha ou um **alarme do CloudWatch** dispara. Ele **publica de novo** a última versão boa, como um **novo deployment**.

## A4. CodePipeline

- **Stage** (etapa) → **actions** (ações, em sequência ou em paralelo).
- Os **artifacts** passam de uma etapa a outra por um **bucket S3**.
- **Manual approval**: a ação pausa o pipeline e avisa por **SNS**.
- Liga em GitHub, GitLab e Bitbucket por **conexões** (CodeConnections). Um push inicia o pipeline.
- Falhou? Avise com **EventBridge → SNS**.
- Pipeline em outra conta: role cross-account + chave KMS **customer managed** para os artifacts.

**Versões e branches:** branch por ambiente ou por funcionalidade, e **tags** para marcar releases. **Amplify Hosting** cria um ambiente **por branch** para front-end (`main` → produção, `dev` → teste).

## A5. Elastic Beanstalk

**Você entrega o código e ele monta EC2, load balancer e Auto Scaling.** Você ainda tem acesso aos recursos criados.

| Política | Fica fora do ar? | Capacidade durante | Custo extra | Rollback |
|---|---|---|---|---|
| **All at once** | **Sim** | Zero | Não | Novo deploy |
| **Rolling** | Não | **Reduzida** | Não | Novo deploy |
| **Rolling with additional batch** | Não | **Total** | Pequeno | Novo deploy |
| **Immutable** | Não | Total | **Alto** (dobra) | **Rápido**: encerra as novas |
| **Traffic splitting** | Não | Total | Alto | Rápido (é um **canary**, exige ALB) |
| **Blue/green** | Não | Total | Alto (outro ambiente) | **Swap URL** de volta |

**Pistas:** "mais rápido, dev" → all at once. "Manter **capacidade total** com pouco custo" → additional batch. "Instâncias **novas** e rollback rápido" → immutable.

- Personalizar: pasta **`.ebextensions/`**, arquivos **`.config`** em YAML ou JSON.
- **Web tier** atende HTTP. **Worker tier** processa fila **SQS** (tarefas periódicas em `cron.yaml`).
- 🪤 RDS criado **dentro** do ambiente é apagado com ele. Em produção, crie o banco **fora**.

## A6. Testes

| Necessidade | Ferramenta |
|---|---|
| Testar Lambda na máquina | `sam local invoke -e evento.json` |
| API local | `sam local start-api` |
| Gerar evento de exemplo | `sam local generate-event s3 put` |
| Simular API de terceiros | **Mock integration** do API Gateway |
| Salvar eventos no console | Test events da Lambda (podem ser compartilhados) |
| Testar infraestrutura | CDK assertions |

Com Ports & Adapters, o teste unitário usa um fake da porta e nem precisa de AWS:

```csharp
[Fact]
public async Task Deve_rejeitar_pedido_sem_itens()
{
    var useCase = new CriarPedido(new PedidoRepositoryFake());
    await Assert.ThrowsAsync<PedidoInvalidoException>(() => useCase.ExecutarAsync(new Pedido("C1", [])));
}
```

## A7. IA no desenvolvimento

**Kiro** é o ambiente de desenvolvimento com IA da AWS (IDE, extensão e CLI).

| Recurso | O que é | Lembre |
|---|---|---|
| **Specs** | *Spec-driven*: planeja antes de codar | `requirements.md` → `design.md` → `tasks.md` |
| **Steering** | Regras permanentes do projeto | `.kiro/steering/` |
| **Hooks** | Automação por evento (salvou o arquivo → gera teste) | `.kiro/hooks/` |
| **MCP** | Liga a IA a ferramentas externas | |

**Amazon Q Developer:** os plugins de IDE têm suporte até 30/04/2027, e a AWS aponta o **Kiro** como alternativa.

**Onde a IA entra, segundo o guia:** gerar e revisar código, **gerar testes** e apontar cobertura, varrer segurança, ajudar na aprovação e validação de deploys, **explicar erros** e sugerir otimizações.

> 🪤 A IA **sugere**, e a pessoa ou o pipeline **valida**. Desconfie da alternativa que publica em produção código gerado sem teste nem revisão.

### ✍️ Minhas anotações — CI/CD

-
-
-

---

# PARTE B — INFRAESTRUTURA COMO CÓDIGO

## B1. CloudFormation

**Você descreve os recursos em um arquivo (template) e a AWS cria, atualiza e apaga tudo junto (stack).**

**Analogia:** a planta da casa. Com a mesma planta, você constrói casas iguais.

| Seção | Para quê |
|---|---|
| **Resources** | Os recursos. **A única obrigatória** |
| **Parameters** | Entradas (ambiente, tamanho) |
| **Mappings** | Tabela fixa (AMI por região) |
| **Conditions** | Criar só se... (ex.: só em prod) |
| **Outputs** | Saídas. Com `Export`, outra stack usa |
| **Transform** | Macros. `AWS::Serverless-2016-10-31` ativa o SAM |

| Função | Faz |
|---|---|
| **`!Ref`** | Valor do parâmetro ou ID do recurso |
| **`!GetAtt`** | Atributo do recurso (`!GetAtt Fila.Arn`) |
| **`!Sub`** | Texto com variáveis (`"${AWS::Region}-app"`) |
| **`!Join`** | Junta textos |
| **`!FindInMap`** | Lê um Mapping |
| **`!ImportValue`** | Lê o Export de outra stack |
| **`!If`** | Usa uma Condition |

```yaml
Parameters:
  Ambiente: { Type: String, AllowedValues: [dev, prod] }
Conditions:
  EhProd: !Equals [!Ref Ambiente, prod]
Resources:
  Tabela:
    Type: AWS::DynamoDB::Table
    DeletionPolicy: Retain                 # não apaga com a stack
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions: [{ AttributeName: Id, AttributeType: S }]
      KeySchema: [{ AttributeName: Id, KeyType: HASH }]
      PointInTimeRecoverySpecification:
        PointInTimeRecoveryEnabled: !If [EhProd, true, false]
Outputs:
  TabelaArn:
    Value: !GetAtt Tabela.Arn
    Export: { Name: !Sub "${Ambiente}-tabela-arn" }
```

| Recurso | Para quê |
|---|---|
| **Change set** | **Ver** o que vai mudar antes de aplicar |
| **Drift detection** | Descobrir mudanças feitas **à mão** |
| **StackSets** | Mesma stack em **várias contas e regiões** |
| **Nested stacks** | Reaproveitar partes do template |
| **Stack policy** | Proteger recursos de **updates** |
| **DeletionPolicy** | `Delete`, `Retain`, `Snapshot`, `RetainExceptOnCreate` |
| **Custom resource** | Lambda para o que o CloudFormation não faz |
| **`cfn-init` / `cfn-signal`** | Configurar a EC2 e avisar que ficou pronta |

**Limites:** **500 recursos**, 200 parâmetros e 200 outputs por template. Arquivo: 51.200 bytes direto, **1 MB via S3**.

**Erros e rollback:**

| Situação | O que acontece |
|---|---|
| Criação falhou | Apaga tudo e fica em `ROLLBACK_COMPLETE`. **Apague a stack** e crie de novo |
| Update falhou | Volta ao estado anterior |
| `UPDATE_ROLLBACK_FAILED` | Corrija a causa e use **ContinueUpdateRollback** |
| Template cria IAM | Precisa de `CAPABILITY_IAM` (ou `CAPABILITY_NAMED_IAM`, se tem nome) |
| Não consigo apagar a stack | Bucket não vazio, ou um Export ainda é usado |
| Quero depurar a falha | Ver os **stack events** e usar `--disable-rollback` |

> 🪤 Nested stack = reaproveitar um componente **dentro** de uma aplicação. Export/Import = **compartilhar** valores entre stacks independentes.

## B2. SAM

**Um CloudFormation mais curto, para serverless.** O `Transform` expande a sintaxe.

```yaml
Transform: AWS::Serverless-2016-10-31
Globals:
  Function: { Timeout: 10, MemorySize: 512, Runtime: dotnet10 }
Resources:
  CriarPedido:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: ./src/Pedidos/
      Handler: Pedidos::Pedidos.Function::Handler
      Policies:
        - DynamoDBCrudPolicy: { TableName: !Ref Tabela }   # policy template
      Environment: { Variables: { TABELA: !Ref Tabela } }
      Events:
        Api: { Type: Api, Properties: { Path: /pedidos, Method: post } }
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Canary10Percent5Minutes
        Alarms: [!Ref AlarmeErros]                         # disparou? rollback
        Hooks: { PreTraffic: !Ref TestePreTrafego }
  Tabela:
    Type: AWS::Serverless::SimpleTable
```

*(Alarme e função de teste omitidos para encurtar.)*

| Tipo | Cria |
|---|---|
| `AWS::Serverless::Function` | Lambda + role + gatilhos |
| `AWS::Serverless::Api` / `HttpApi` | API Gateway |
| `AWS::Serverless::SimpleTable` | DynamoDB com chave simples |
| `AWS::Serverless::LayerVersion` | Layer |
| `AWS::Serverless::StateMachine` | Step Functions |

| Comando | Faz |
|---|---|
| `sam init` | Cria o projeto |
| `sam build` | Compila e resolve dependências |
| `sam deploy --guided` | Empacota, envia ao S3 e publica |
| `sam local invoke` / `start-api` | Testa local (usa Docker) |
| `sam sync --watch` | Envia mudanças rápido ao ambiente de **desenvolvimento** |
| `sam logs --tail` | Acompanha os logs |

**`AutoPublishAlias` + `DeploymentPreference`** = publica versão, aponta o alias e usa o **CodeDeploy** para o deploy gradual. É o jeito com menos esforço.

## B3. CDK

**Infraestrutura em linguagem de verdade, inclusive C#.** Gera CloudFormation por baixo.

| Construct | Nível | Exemplo |
|---|---|---|
| **L1** | Igual ao CloudFormation | `CfnBucket` |
| **L2** | Com bons padrões e métodos prontos | `Bucket`, `Function` |
| **L3** (patterns) | Arquitetura inteira | `ApplicationLoadBalancedFargateService` |

```csharp
public class PedidosStack : Stack
{
    public PedidosStack(Construct scope, string id, IStackProps? props = null) : base(scope, id, props)
    {
        var tabela = new Table(this, "Pedidos", new TableProps
        {
            PartitionKey = new Attribute { Name = "Id", Type = AttributeType.STRING },
            BillingMode = BillingMode.PAY_PER_REQUEST
        });
        var fn = new Function(this, "Criar", new FunctionProps
        {
            Runtime = Runtime.DOTNET_10,   // exige uma versão recente do CDK
            Handler = "Pedidos::Pedidos.Function::Handler",
            Code = Code.FromAsset("publicado")
        });
        tabela.GrantReadWriteData(fn);     // cria a policy mínima sozinho
    }
}
```

| Comando | Faz |
|---|---|
| `cdk bootstrap` | Prepara a conta/região. **Uma vez, antes do primeiro deploy** |
| `cdk synth` | Gera o template CloudFormation |
| `cdk diff` | Mostra o que muda |
| `cdk deploy` / `destroy` | Publica / apaga |

**Qual escolher?** Serverless simples → SAM. Prefere C# e reuso → CDK. Qualquer recurso em YAML → CloudFormation. Só entregar o código → Beanstalk.

### ✍️ Minhas anotações — IaC

-
-
-

---

# PARTE C — OBSERVABILIDADE

## C1. Quem responde o quê

| Pergunta | Serviço |
|---|---|
| Está lento? Quantos erros? | **CloudWatch Metrics** |
| O que a aplicação escreveu? | **CloudWatch Logs** |
| Em qual serviço a requisição demorou? | **X-Ray** |
| **Quem** apagou o bucket? | **CloudTrail** |

**Analogia:** métricas são o painel do carro, logs são o diário de bordo, traces são o GPS com o trajeto, e CloudTrail é a câmera de segurança.

## C2. Métricas

| Conceito | Decore |
|---|---|
| **Namespace** | Grupo. `AWS/Lambda` ou o seu (não comece com `AWS/`) |
| **Dimension** | Rótulo (`Ambiente=prod`). Até **30** |
| Resolução padrão | **1 minuto** |
| **High resolution** | Até **1 segundo** (`StorageResolution = 1`) |
| `PutMetricData` | Até 1.000 métricas e 1 MB por chamada |
| Retenção | Até 15 meses (455 dias), com menos detalhe nos dados antigos |
| EC2 | Básico a cada **5 min**. *Detailed monitoring* a cada **1 min** |

> 🪤 **Memória e disco da EC2 não vêm prontos.** É preciso instalar o **CloudWatch agent**.

```csharp
await cw.PutMetricDataAsync(new PutMetricDataRequest
{
    Namespace = "Loja",
    MetricData = [ new MetricDatum
    {
        MetricName = "PedidosCriados", Value = 1, Unit = StandardUnit.Count,
        Dimensions = [ new Dimension { Name = "Ambiente", Value = "prod" } ]
    }]
});
```

**EMF** (Embedded Metric Format): escreva um JSON no **log** e o CloudWatch cria a métrica. Sem chamada extra de API, por isso é **ideal em Lambda**.

```json
{
  "_aws": { "Timestamp": 1765200000000, "CloudWatchMetrics": [{
    "Namespace": "Loja", "Dimensions": [["Ambiente"]],
    "Metrics": [{ "Name": "TempoPagamento", "Unit": "Milliseconds" }] }] },
  "Ambiente": "prod", "TempoPagamento": 180, "pedidoId": "P-123"
}
```

> 🪤 Não use `pedidoId` como **dimension**: cada valor novo vira uma métrica cobrada. Deixe como campo do log.

## C3. Alarmes

- Estados: **OK**, **ALARM**, **INSUFFICIENT_DATA**.
- **M de N**: "3 de 5 pontos acima do limite". Evita alarme por um pico isolado.
- Dados ausentes: `missing` (padrão), `notBreaching`, `breaching`, `ignore`.
- Ações: SNS, Auto Scaling, EC2. Serve também de gatilho para **rollback do CodeDeploy**.
- **Composite alarm** combina alarmes e reduz ruído.
- Alta resolução: períodos a partir de **10 s**.
- Avisos: perto da quota → Service Quotas + alarme. Fim de deploy → **EventBridge → SNS**.

## C4. Logs

**Log group** (aplicação) → **log stream** (instância) → eventos. 🪤 A retenção padrão é **para sempre**. Configure um prazo.

| Recurso | Para quê |
|---|---|
| **Logs Insights** | **Consultar** com uma linguagem própria |
| **Metric filter** | Transformar texto do log em **métrica** (contar "ERROR") e criar alarme. Só vale para logs **novos** |
| **Subscription filter** | Enviar logs em **tempo real** para Lambda, Kinesis, Firehose ou OpenSearch |
| **Export para S3** | Arquivar (não é em tempo real) |

```
# Últimos erros
fields @timestamp, @requestId, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20

# Erros por intervalo de 5 minutos
filter @message like /Exception/
| stats count(*) as erros by bin(5m)

# Duração da Lambda
filter @type = "REPORT"
| stats avg(@duration), max(@duration), pct(@duration, 99) by bin(5m)

# Memória: estou pagando demais?
filter @type = "REPORT"
| stats max(@memorySize / 1000 / 1000) as configuradaMB, max(@maxMemoryUsed / 1000 / 1000) as usadaMB
```

**Structured logging:** registre em **JSON**, com `requestId`, `userId` e `nivel`. O Logs Insights reconhece os campos sozinho. Nunca registre senha, token ou PII.

```csharp
logger.LogInformation("Pedido {PedidoId} criado em {Ms} ms", pedido.Id, ms); // campos, não concatenação
```

**OpenSearch Service**: busca textual e painéis sobre grandes volumes de logs.

## C5. X-Ray

| Termo | O que é |
|---|---|
| **Trace** | A viagem completa de uma requisição |
| **Segment** | A parte de **um** serviço |
| **Subsegment** | Detalhe dentro dele (chamada ao DynamoDB, SQL) |
| **Service map** | Desenho dos serviços, com erros e latência |
| **Annotation** | Chave-valor **indexada**: dá para **filtrar**. Até 50 por trace |
| **Metadata** | Dados extras **não indexados** |
| **Sampling** | Amostragem: padrão **1 requisição por segundo + 5%** das demais |

> 🪤 Buscar traces por `clienteId` → **annotation**. Só guardar para consulta → **metadata**.

| Onde | Como ligar |
|---|---|
| **Lambda** | Ativar **active tracing** + permissão na role |
| **ECS/Fargate** | Coletor como **sidecar** (porta **2000/UDP** no daemon) |
| **EC2** | Instalar o daemon ou o CloudWatch agent |
| **Beanstalk** | Configuração em `.ebextensions` ou no console |
| **API Gateway REST** | Ativar no stage |

- Permissões: `xray:PutTraceSegments` e `xray:PutTelemetryRecords`.
- Header que liga tudo: **`X-Amzn-Trace-Id`**.
- **Atual:** SDKs e daemon do X-Ray estão em **modo de manutenção** desde 25/02/2026. Para código novo, a AWS recomenda **OpenTelemetry** (distribuição **ADOT**) com o CloudWatch agent ou o Collector. Os conceitos acima continuam valendo.
- Erros: **Error** = 4xx, **Fault** = 5xx, **Throttle** = 429.

## C6. CloudTrail

- Registra **chamadas de API**: quem, quando, de onde, o quê.
- *Event history*: **90 dias** de **management events**, grátis. Mais tempo → crie um **trail** para o S3.
- **Data events** (ler objeto do S3, invocar Lambda) vêm **desligados**.

## C7. Health checks

| Onde | Verifica |
|---|---|
| **ALB** | Se o alvo responde. Se não, para de enviar tráfego |
| **ECS** | Container saudável. Se não, substitui a task |
| **Kubernetes** | Liveness (reinicia) e readiness (tira do tráfego) |
| **Route 53** | Endpoint público, para failover de DNS |

### ✍️ Minhas anotações — Observabilidade

-
-
-

---

# PARTE D — TROUBLESHOOTING E OTIMIZAÇÃO

## D1. Método

1. **O que mudou?** (deploy, configuração, tráfego)
2. **Métrica** mostra *quando*. **Trace** mostra *onde*. **Log** mostra *por quê*.
3. Corrija a **causa**. Em produção, primeiro faça **rollback**, depois investigue.

**Com IA:** o Kiro e o assistente da AWS explicam erros, analisam logs e sugerem correções. Revise antes de aplicar.

## D2. Tabela de erros

| Erro | Serviço | Faça |
|---|---|---|
| `ThrottlingException`, 429 | Todos | Backoff + jitter, cache, aumentar quota |
| `AccessDenied`, 403 | Todos | `get-caller-identity`, ver policies e KMS |
| `ExpiredToken` | STS | Renovar credenciais |
| `TooManyRequestsException` | Lambda | Concorrência |
| `ProvisionedThroughputExceededException` | DynamoDB, Kinesis | Hot key, capacidade |
| `ConditionalCheckFailedException` | DynamoDB | **Não** repita às cegas: releia o item |
| `TransactionCanceledException` | DynamoDB | Ver os motivos: condição ou conflito |
| 503 Slow Down | S3 | Backoff, espalhar prefixos |
| 502 / 504 | API Gateway | Formato da resposta / timeout |
| 502 / 503 / 504 | ALB | Alvo respondeu mal / sem alvo saudável / alvo lento |
| `CannotPullContainerError` | ECS | Execution role, rede |
| Exit code 137 | Containers | Memória |
| `ROLLBACK_COMPLETE` | CloudFormation | Ver events, apagar e recriar |
| Instância pulada no deploy | CodeDeploy | Agent parado, role da instância |

**Timeout x recusa:** "deu **timeout**" costuma ser **rede** (security group, rota, NAT). "**AccessDenied**" é **IAM**.

## D3. Métricas que apontam a causa

| Métrica | O que diz |
|---|---|
| Lambda `Duration`, `Errors`, `Throttles` | Lenta, quebrada, sem concorrência |
| Lambda **`IteratorAge`** | Consumo de stream **atrasado** |
| Lambda `ConcurrentExecutions` | Perto do limite? |
| SQS **`ApproximateAgeOfOldestMessage`** | Fila atrasada |
| SQS `ApproximateNumberOfMessagesVisible` | Escalar consumidores |
| API Gateway `Latency` x `IntegrationLatency` | Gateway ou backend? |
| API Gateway `CacheHitCount` | O cache ajuda? |
| DynamoDB `ThrottledRequests` | Capacidade ou hot key |

## D4. Otimização

| Objetivo | Ação |
|---|---|
| Lambda mais rápida | Ajustar memória (**Lambda Power Tuning** testa vários valores), clientes fora do handler |
| Lambda mais barata | Arquitetura **arm64** (Graviton), memória certa, filtrar eventos no event source mapping |
| Menos invocações com SQS | Aumentar batch size e batch window |
| Filtrar mensagens | **SNS filter policy** ou filtro do event source mapping, não no código |
| Menos leituras no DynamoDB | Query em vez de Scan, cache, leitura eventual |
| Menos latência global | CloudFront |
| Menos custo no S3 | Lifecycle, Intelligent-Tiering |
| Conexões esgotadas | **Connection pooling**, RDS Proxy |

**Concorrência em .NET:**

- Reaproveite **um** `HttpClient` e **um** cliente do SDK. Criar um por requisição esgota portas (*socket exhaustion*).
- Use `async/await`. `.Result` e `.Wait()` prendem threads e causam **thread pool starvation**: CPU baixa, requisições na fila.
- Chamadas independentes em paralelo: `await Task.WhenAll(...)`.
- Limite o paralelismo com `SemaphoreSlim` para não causar throttling.

### ✍️ Minhas anotações — Troubleshooting

-
-
-

---

# 🪤 PEGADINHAS DO DIA 5

1. `buildspec.yml` = CodeBuild. `appspec.yml` = CodeDeploy.
2. Canary = 2 passos. Linear = passos iguais.
3. CodeDeploy em EC2 precisa do **agent**. Lambda e ECS não.
4. Rollback do CodeDeploy é um **novo deployment**.
5. Beanstalk sem perder capacidade e barato: **rolling with additional batch**.
6. Blue/green no Beanstalk = outro ambiente + **swap URL**.
7. Só **Resources** é obrigatório no template.
8. Export em uso **não pode** ser alterado nem apagado.
9. Antes do primeiro `cdk deploy`: **`cdk bootstrap`**.
10. Change set mostra **antes**. Drift mostra o que mudaram **por fora**.
11. Memória da EC2 exige **CloudWatch agent**.
12. Filtrar traces = **annotation**.
13. Metric filter **não** olha logs antigos.
14. Quem fez = CloudTrail. Como está = CloudWatch.
15. Data events do CloudTrail vêm **desligados**.
16. Logs nunca expiram se você não definir a retenção.

---

# 📝 MINI SIMULADO (15 questões, 30 minutos)

**1.** Uma Lambda deve receber 10% do tráfego novo por 5 minutos e depois 100%, com rollback automático se houver erros. Qual é o MENOR esforço com SAM?

A. `AutoPublishAlias` com `DeploymentPreference` Canary10Percent5Minutes e alarme
B. Linear10PercentEvery1Minute
C. Script que muda pesos do alias
D. Duas APIs com Route 53

<details><summary>Resposta</summary>

**A.** **B** é gradual em vários passos. **C** e **D** dão mais trabalho.
</details>

**2.** Em qual hook do CodeDeploy para EC2 validar se a aplicação está funcionando após iniciar?

A. BeforeInstall
B. AfterInstall
C. ApplicationStop
D. ValidateService

<details><summary>Resposta</summary>

**D.** É o último passo antes de liberar o tráfego. As outras ocorrem antes de a aplicação nova iniciar.
</details>

**3.** Uma aplicação no Beanstalk precisa de deploy sem reduzir a capacidade, com o menor custo adicional. Qual política?

A. All at once
B. Rolling
C. Rolling with additional batch
D. Immutable

<details><summary>Resposta</summary>

**C.** Cria só um lote extra. **A** derruba tudo. **B** reduz a capacidade. **D** dobra as instâncias.
</details>

**4.** Um build no CodeBuild precisa de um token secreto. Qual é a forma mais segura?

A. Escrever em `env/variables`
B. Referenciar em `env/secrets-manager`
C. Commitar em arquivo `.env`
D. Imprimir no log e copiar

<details><summary>Resposta</summary>

**B.** O valor não fica no código. As outras o expõem.
</details>

**5.** Antes de atualizar uma stack de produção, a equipe quer saber se o banco será **substituído**. O que usar?

A. Drift detection
B. Stack policy
C. StackSets
D. Change set

<details><summary>Resposta</summary>

**D.** Mostra as mudanças e se haverá *replacement*. **A** detecta alterações manuais. **B** protege, mas não mostra. **C** distribui entre contas.
</details>

**6.** Uma stack com tabela DynamoDB será apagada, mas os dados precisam continuar. O que definir?

A. `DeletionPolicy: Retain`
B. `DependsOn`
C. `CAPABILITY_IAM`
D. Export da tabela

<details><summary>Resposta</summary>

**A.** Mantém o recurso. As outras não preservam os dados.
</details>

**7.** Um desenvolvedor roda `cdk deploy` pela primeira vez em uma conta e recebe erro sobre recursos de apoio inexistentes. O que falta?

A. `cdk synth`
B. `cdk bootstrap`
C. `cdk destroy`
D. `sam build`

<details><summary>Resposta</summary>

**B.** Cria o bucket e as roles usados pelo CDK. **A** só gera o template.
</details>

**8.** É preciso encontrar no X-Ray todos os traces de um `customerId`. Como registrar?

A. Como metadata
B. Como nome do segmento
C. Como annotation
D. Como variável de ambiente

<details><summary>Resposta</summary>

**C.** É indexada. **A** não permite filtrar. **B** e **D** não servem para isso.
</details>

**9.** Uma Lambda de alto volume precisa emitir métricas de negócio sem aumentar a latência com chamadas de API. Qual é a melhor opção?

A. Embedded Metric Format nos logs
B. `PutMetricData` síncrono a cada evento
C. Gravar no RDS
D. CloudTrail

<details><summary>Resposta</summary>

**A.** A métrica é extraída do log. **B** adiciona latência. **C** e **D** não criam métricas.
</details>

**10.** Alguém alterou um security group ontem. Como descobrir quem foi?

A. CloudWatch Metrics
B. X-Ray
C. VPC Flow Logs
D. CloudTrail

<details><summary>Resposta</summary>

**D.** Registra quem chamou a API. **C** mostra tráfego, não quem configurou.
</details>

**11.** A equipe quer ser avisada quando a palavra "PagamentoRecusado" aparecer mais de 20 vezes em 5 minutos. **(Escolha 2)**

A. Criar um metric filter no log group
B. Exportar logs para o S3 todo dia
C. Criar um alarme sobre a métrica, com SNS
D. Ativar detailed monitoring
E. Ativar data events no CloudTrail

<details><summary>Resposta</summary>

**A e C.** O filtro conta e o alarme avisa. **B** é atrasado. **D** é da EC2. **E** é auditoria.
</details>

**12.** Uma API no ASP.NET Core fica lenta sob carga, com CPU baixa. O código usa `.Result` em chamadas HTTP e cria um `HttpClient` por requisição. **(Escolha 2)**

A. Trocar `.Result` por `await`
B. Aumentar o disco
C. Adicionar `Thread.Sleep` entre as chamadas
D. Reutilizar o `HttpClient` (IHttpClientFactory)
E. Desativar os logs

<details><summary>Resposta</summary>

**A e D.** Resolvem thread pool starvation e socket exhaustion. **B** e **E** não são a causa. **C** piora.
</details>

**13.** A métrica `IteratorAge` de uma Lambda que lê do Kinesis cresce sem parar. O que significa?

A. A função tem erro de permissão no S3
B. O processamento está mais lento que a chegada dos dados
C. Os logs estão desativados
D. O stream está vazio

<details><summary>Resposta</summary>

**B.** Aumente shards ou `ParallelizationFactor`, ou deixe a função mais rápida.
</details>

**14.** Uma equipe adota IA para acelerar testes. Qual prática é a mais adequada?

A. Publicar direto em produção o código gerado
B. Remover os testes existentes
C. Gerar testes com a ferramenta de IA, revisar e executar no pipeline
D. Dar à ferramenta credenciais de administrador da produção

<details><summary>Resposta</summary>

**C.** IA acelera, e a revisão e o pipeline garantem. As outras removem controles.
</details>

**15.** Um pipeline deve parar até um gerente autorizar a publicação em produção. Como fazer?

A. Ação de manual approval no CodePipeline com notificação SNS
B. Fase extra no buildspec com `sleep`
C. Hook BeforeInstall
D. Stack policy

<details><summary>Resposta</summary>

**A.** Recurso nativo. **B** paga build esperando. **C** e **D** não são aprovações.
</details>

**Meu resultado:** ____ / 15

---

# 🧠 RESUMO DE 1 MINUTO

| Pergunta | Resposta |
|---|---|
| Fases do buildspec? | install, pre_build, build, post_build |
| Ordem no EC2? | Stop, Download, BeforeInstall, Install, AfterInstall, Start, Validate |
| Hooks da Lambda? | BeforeAllowTraffic, AfterAllowTraffic |
| Canary x linear? | 2 passos x passos iguais |
| Beanstalk mais rápido, com queda? | All at once |
| Instâncias novas e rollback rápido? | Immutable |
| Personalizar Beanstalk? | `.ebextensions/*.config` |
| Seção obrigatória? | Resources |
| Ver antes de aplicar? | Change set |
| Mudaram à mão? | Drift detection |
| Várias contas? | StackSets |
| Não apagar recurso? | DeletionPolicy: Retain |
| Limite de recursos? | 500 |
| Testar Lambda local? | `sam local invoke` |
| Preparar a conta para o CDK? | `cdk bootstrap` |
| Métrica padrão / high-res? | 1 min / 1 s |
| Memória da EC2? | CloudWatch agent |
| Métrica pelo log? | EMF ou metric filter |
| Consultar logs? | Logs Insights |
| Logs em tempo real para outro serviço? | Subscription filter |
| Filtrar traces? | Annotation |
| Amostragem padrão do X-Ray? | 1/s + 5% |
| Instrumentar código novo? | OpenTelemetry (ADOT) |
| Quem fez? | CloudTrail (90 dias) |
| Specs do Kiro? | requirements, design, tasks |

## ✍️ O que errei hoje e preciso rever amanhã

| Tema | O que pensei | O certo | Palavra que ignorei |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

---

## Links oficiais consultados

- CodeDeploy: [Configurações](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html) · [Hooks](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html) · [Buildspec](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html) · [Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.deploy-existing-version.html)
- [SAM: deploy gradual](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/automating-updates-to-serverless-apps.html) · [CloudFormation: limites](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html) · [DeletionPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)
- CloudWatch: [Conceitos](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html) · [PutMetricData](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_PutMetricData.html) · [Alarmes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html) · [Dados ausentes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html) · [EMF](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html) · [Consultas](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html)
- [X-Ray: conceitos](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html) · [X-Ray: manutenção](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html) · [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-concepts.html) · [Métricas da Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)
- [Kiro](https://kiro.dev/docs/) · [Specs](https://kiro.dev/docs/specs/) · [Amazon Q Developer](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/what-is.html)
