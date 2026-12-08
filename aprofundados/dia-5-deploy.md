# Aprofundado do Dia 5 — CI/CD, CloudFormation, SAM e CDK (o que você PRECISA levar decorado)

> **Leia no lugar das Partes A e B do [dia-5.md](../dias/dia-5.md).** Observabilidade (Parte C) e troubleshooting (Parte D) continuam lá.
> Exemplos em C# · Limites conferidos na documentação oficial em 07/12/2026.
>
> **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª · Na 2ª, leia tabelas e pegadinhas. Na 3ª, só o resumo final.

---

## 1. O mapa, em uma figura

```
 git push ─► CodePipeline ───────────────────────────────────────────────┐
              │ Source        Build           Aprovação        Deploy     │
              │ GitHub ─────► CodeBuild ────► pessoa ────────► CodeDeploy │
              │               buildspec.yml                    appspec.yml│
              └──── artifacts viajam por um bucket S3 ────────────────────┘
 Infraestrutura: CloudFormation ◄── SAM (serverless) e CDK (C#) geram CloudFormation
```

### Analogia: o restaurante

| Serviço | Papel |
|---|---|
| **CodePipeline** | O gerente: diz a ordem e para tudo se algo der errado |
| **CodeBuild** | A cozinha: transforma ingredientes (código) em prato (artifact) |
| **CodeArtifact** | A despensa de pacotes |
| **CodeDeploy** | O garçom: serve aos poucos e recolhe se o cliente reclamar |
| **CloudFormation** | A planta do prédio |

---

## 2. 🔢 TABELA DE NÚMEROS E NOMES — decore esta seção

| Item | Valor |
|---|---|
| Arquivo do CodeBuild | **`buildspec.yml`**, na raiz (nome pode ser alterado) |
| Arquivo do CodeDeploy em EC2 | **`appspec.yml`**, na raiz do pacote, só YAML |
| Arquivo do CodeDeploy em Lambda e ECS | AppSpec em YAML ou JSON |
| Fases do build | **install → pre_build → build → post_build** |
| Timeout de script de hook (EC2) | Padrão de **3.600 s** |
| Aprovação manual | Expira em **7 dias** (vira falha) |
| Token do CodeArtifact | Padrão de **12 h** |
| CloudFormation | **500** recursos, 200 parâmetros, 200 outputs |
| Template | **51.200 bytes** direto, **1 MB** via S3 |
| Rollback triggers | Até **5** alarmes, monitorando por até **180 min** |
| Lambda inline (`ZipFile`) | Só **Node.js e Python** |

---

## 3. CodeBuild

### 3.1 O buildspec, comentado

```yaml
version: 0.2
env:
  variables: { CONFIG: Release }               # não sensível
  parameter-store: { API_URL: /loja/prod/url } # configuração
  secrets-manager: { SONAR: ci/sonar:token }   # segredo
phases:
  install:
    runtime-versions: { dotnet: 8.0 }
  pre_build:
    commands:
      - aws codeartifact login --tool dotnet --domain loja --repository nuget
      - dotnet restore
  build:
    commands:
      - dotnet test -c $CONFIG --logger trx --results-directory ./testes
      - dotnet publish src/Api -c $CONFIG -o saida
  post_build:
    commands:
      - echo "Commit $CODEBUILD_RESOLVED_SOURCE_VERSION"
reports:
  unitarios: { files: ['**/*.trx'], base-directory: testes, file-format: VISUALSTUDIOTRX }
artifacts:
  files: ['**/*']
  base-directory: saida
cache:
  paths: ['/root/.nuget/packages/**/*']
```

| Seção | Pergunta da prova |
|---|---|
| `env` | Onde colocar o segredo? → `secrets-manager` ou `parameter-store` |
| `phases` | Onde fazer login no ECR? → `pre_build`. Enviar a imagem? → `post_build` |
| `artifacts` | O que passa para a próxima etapa? |
| `cache` | Como acelerar o download de dependências? |
| `reports` | Como ver o resultado dos testes no console? |

### 3.2 O que mais cai

| Necessidade | Resposta |
|---|---|
| `docker build` falha no CodeBuild | Ativar **privileged mode** |
| Testes acessam RDS privado | Configurar o projeto **na VPC** |
| Build lento com dependências | **Cache** S3 ou local |
| Build lento com imagens Docker | Cache local de **camadas Docker** |
| Build muda conforme a branch | Vários buildspecs, ou sobrescrever o nome |
| Reproduzir o erro na máquina | **CodeBuild agent** local |
| Saber o commit | `CODEBUILD_RESOLVED_SOURCE_VERSION` |
| Erro de permissão ao enviar para o ECR | **Service role** do CodeBuild |

> 💡 No `post_build`, os comandos rodam **mesmo se o `build` falhar**. Confira `CODEBUILD_BUILD_SUCCEEDING` antes de enviar uma imagem.

### 3.3 CodeArtifact

Guarda pacotes privados (**NuGet**, npm, Maven, PyPI). Um **domínio** agrupa repositórios. Com **upstream**, busca no NuGet público e mantém cópia. Se o pacote sumir de lá, o seu build continua funcionando.

---

## 4. CodeDeploy (CAI MUITO)

### 4.1 Três plataformas

| | **EC2 / on-premises** | **Lambda** | **ECS** |
|---|---|---|---|
| In-place | ✅ | ❌ | ❌ |
| Blue/green | ✅ (só EC2) | ✅ (pelo alias) | ✅ |
| Canary e linear | ❌ | ✅ | ✅ |
| **Agent** | **Obrigatório** | Não | Não |
| Hooks são | **Scripts** | **Funções Lambda** | **Funções Lambda** |

### 4.2 Configurações

| Nome | O que faz |
|---|---|
| `AllAtOnce` | Tudo de uma vez |
| `HalfAtATime` | Metade por vez (EC2) |
| **`OneAtATime`** | Uma por vez (EC2). **Padrão** |
| `Canary10Percent5Minutes` | 10%, espera 5 min, **90% de uma vez** |
| `Linear10PercentEvery1Minute` | +10% a cada minuto |

```
Canary    10% ▁▁▁▁▁▁▁▁ 100% █████████      2 degraus
Linear    10 ▁ 20 ▂ 30 ▃ 40 ▄ 50 ▅ ... 100  escada
AllAtOnce                  100% █████████   1 degrau
```

### 4.3 AppSpec e hooks

**EC2:** com arquivos, permissões e scripts.

```yaml
version: 0.0
os: linux
files:
  - { source: /, destination: /opt/api }
hooks:
  ApplicationStop:  [{ location: scripts/parar.sh,   timeout: 60 }]
  BeforeInstall:    [{ location: scripts/limpar.sh }]
  AfterInstall:     [{ location: scripts/config.sh }]
  ApplicationStart: [{ location: scripts/iniciar.sh }]
  ValidateService:  [{ location: scripts/testar.sh,  timeout: 120 }]
```

**Ordem no EC2:**

```
(BlockTraffic) → ApplicationStop → DownloadBundle → BeforeInstall → Install
→ AfterInstall → ApplicationStart → ValidateService → (AllowTraffic)
```

- **Sem script em:** `DownloadBundle`, `Install`, `BlockTraffic`, `AllowTraffic`.
- 💥 O `ApplicationStop` usa o script da **revisão anterior**, já instalada. Por isso não roda no primeiro deploy. Se ele estiver quebrado, use a opção de **ignorar falhas do ApplicationStop**.

**Lambda:**

```yaml
version: 0.0
Resources:
  - minhaFuncao:
      Type: AWS::Lambda::Function
      Properties: { Name: pedidos, Alias: prod, CurrentVersion: "7", TargetVersion: "8" }
Hooks:
  - BeforeAllowTraffic: validar-antes
  - AfterAllowTraffic: validar-depois
```

**ECS:**

```yaml
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: arn:aws:ecs:sa-east-1:111122223333:task-definition/api:12
        LoadBalancerInfo: { ContainerName: api, ContainerPort: 8080 }
Hooks:
  - AfterAllowTestTraffic: testar-na-porta-de-teste
```

| Plataforma | Hooks disponíveis |
|---|---|
| Lambda | `BeforeAllowTraffic`, `AfterAllowTraffic` |
| ECS | `BeforeInstall`, `AfterInstall`, **`AfterAllowTestTraffic`**, `BeforeAllowTraffic`, `AfterAllowTraffic` |

O hook em Lambda **precisa avisar** o resultado. Se não avisar, o deploy falha:

```csharp
public async Task Handler(HookEvent e, ILambdaContext ctx)
{
    var ok = await TestarNovaVersaoAsync();
    await _codeDeploy.PutLifecycleEventHookExecutionStatusAsync(new()
    {
        DeploymentId = e.DeploymentId,
        LifecycleEventHookExecutionId = e.LifecycleEventHookExecutionId,
        Status = ok ? LifecycleEventStatus.Succeeded : LifecycleEventStatus.Failed   // Failed = rollback
    });
}
public record HookEvent(string DeploymentId, string LifecycleEventHookExecutionId);
```

### 4.4 Rollback

- **Automático:** quando o deploy **falha** ou um **alarme do CloudWatch** dispara.
- **Manual:** publicar de novo uma revisão antiga.
- Nos dois casos é um **novo deployment**, com novo ID.
- Os grupos de instâncias são definidos por **tags** ou **Auto Scaling group**.

### 4.5 Quando dá errado em EC2

| Sintoma | Causa |
|---|---|
| Todos os eventos **pulados** | Agent parado, sem saída na porta 443, instance profile errado |
| Erro em `DownloadBundle` | Instância sem permissão no S3 |
| "File already exists" | Escolher **overwrite** ou **retain** |
| `AllowTraffic` falha sem log | **Health check** do load balancer |

---

## 5. CodePipeline

| Termo | O que é |
|---|---|
| **Stage** | Etapa (Source, Build, Prod) |
| **Action** | Tarefa na etapa: source, build, test, deploy, **approval**, **invoke** (Lambda) |
| **Artifact** | Arquivo que passa entre ações, por um **bucket S3** |
| **Transition** | Ligação entre etapas. Pode ser desligada para "segurar" |

| Necessidade | Resposta |
|---|---|
| Pessoa autoriza a produção | **Manual approval** + SNS. Expira em 7 dias |
| Iniciar no push | Conexão com GitHub, GitLab ou Bitbucket |
| Avisar a falha | **EventBridge → SNS** |
| Ações ao mesmo tempo | Mesma ordem de execução (`runOrder`) |
| Rodar lógica própria | Action **invoke** com Lambda |
| Voltar uma etapa que falhou | **Stage rollback** para a última execução boa |
| Publicar em outra conta | Role na conta de destino + **customer managed key** nos artifacts |

**Vários ambientes, o padrão certo:**

```
Build UMA vez ─► Dev ─► testes ─► Homologação ─► aprovação ─► Produção
      └── o MESMO artifact em todos, mudando só a configuração
```

> 💡 Recompilar para cada ambiente é errado: você publicaria em produção algo diferente do que testou.

**Branches e tags:** branch = linha de trabalho. Tag = marca de versão. **Amplify Hosting** cria um ambiente por branch para front-end.

---

## 6. Estratégias de deploy lado a lado (CAI MUITO)

| Estratégia | Queda? | Custo extra | Rollback | Risco |
|---|---|---|---|---|
| **All at once / in-place** | Sim | Nenhum | Lento | Alto |
| **Rolling** | Não, mas com menos capacidade | Nenhum | Lento | Médio |
| **Rolling + lote extra** | Não, capacidade total | Pequeno | Lento | Médio |
| **Immutable** | Não | Alto | **Rápido** | Baixo |
| **Blue/green** | Não | Alto (2 ambientes) | **Muito rápido** | Baixo |
| **Canary / traffic splitting** | Não | Médio | Rápido | **O menor**: poucos usuários afetados |

### Em qual serviço está cada uma

| | Onde |
|---|---|
| Canary por **alias** | Lambda (CodeDeploy, SAM) |
| Canary no **stage** | API Gateway REST |
| Rolling com `minimumHealthyPercent` | ECS |
| Blue/green | ECS, EC2, Beanstalk (**swap URL**) |
| Immutable, traffic splitting | Beanstalk |

---

## 7. Elastic Beanstalk

**Você entrega o código. Ele cria EC2, load balancer, Auto Scaling e monitoramento.** Não há cobrança pelo Beanstalk em si, só pelos recursos.

| Enunciado | Política |
|---|---|
| "Desenvolvimento, o mais rápido, pode cair" | **All at once** |
| "Sem custo extra, aceita menos capacidade" | **Rolling** |
| "Manter capacidade total, custo baixo" | **Rolling with additional batch** |
| "Instâncias novas, rollback rápido" | **Immutable** |
| "Testar com 10% dos usuários" | **Traffic splitting** (exige ALB) |
| "Trocar versão da plataforma, voltar na hora" | **Blue/green + swap URL** |

```
meu-app.zip
├── .ebextensions/          ← sempre na RAIZ
│   └── 01-opcoes.config    ← extensão .config, YAML ou JSON
└── (aplicação publicada)
```

```yaml
option_settings:
  aws:elasticbeanstalk:application:environment:
    ASPNETCORE_ENVIRONMENT: Production
  aws:autoscaling:asg: { MinSize: 2, MaxSize: 6 }
```

- **Worker environment**: lê de uma fila **SQS** e entrega por HTTP à sua aplicação. Tarefas periódicas em **`cron.yaml`**.
- 💥 Banco criado **dentro** do ambiente pode ser apagado com ele. Em produção, crie **fora** e passe a conexão por configuração.
- 💥 O swap troca o **DNS**. Espere o TTL antes de apagar o ambiente antigo.

---

## 8. CloudFormation (CAI MUITO)

### 8.1 Seções

**Só `Resources` é obrigatória.** As outras: `Parameters`, `Mappings`, `Conditions`, `Outputs`, `Transform`, `Metadata`, `Rules`.

| Função | Exemplo | Devolve |
|---|---|---|
| `!Ref` | `!Ref Fila` | O ID principal (na fila SQS, a **URL**; na Lambda, o **nome**) |
| `!GetAtt` | `!GetAtt Fila.Arn` | Um atributo |
| `!Sub` | `!Sub "arn:aws:s3:::${Bucket}/*"` | Texto montado |
| `!Join` | `!Join ["-", [app, prod]]` | `app-prod` |
| `!Select` / `!Split` | `!Select [0, !Split [",", !Ref Lista]]` | Um pedaço |
| `!FindInMap` | `!FindInMap [Config, prod, Memoria]` | Valor da tabela |
| `!ImportValue` | `!ImportValue rede-vpc` | Export de outra stack |
| `!If` | `!If [EhProd, 3, 1]` | Conforme a condição |

**Pseudo parameters:** `AWS::Region`, `AWS::AccountId`, `AWS::StackName`, `AWS::NoValue` (remove a propriedade).

> 💡 **Mapping ou parameter?** Você já sabe os valores (por região ou ambiente) → **Mapping**. Quem publica escolhe → **Parameter**.

### 8.2 Exemplo que reúne o que cai

```yaml
Parameters:
  Ambiente: { Type: String, AllowedValues: [dev, prod] }
  SubnetId: { Type: AWS::SSM::Parameter::Value<AWS::EC2::Subnet::Id>, Default: /rede/subnet }  # lê do Parameter Store
Mappings:
  Config:
    dev:  { Classe: db.t4g.micro }
    prod: { Classe: db.r6g.large }
Conditions:
  EhProd: !Equals [!Ref Ambiente, prod]
Resources:
  Banco:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Snapshot          # ao apagar a stack
    UpdateReplacePolicy: Snapshot     # ao SUBSTITUIR em um update
    Properties:
      Engine: postgres
      AllocatedStorage: "20"
      DBInstanceClass: !FindInMap [Config, !Ref Ambiente, Classe]
      MultiAZ: !If [EhProd, true, false]
      MasterUsername: app
      ManageMasterUserPassword: true  # senha criada e guardada no Secrets Manager
  Alarmes:
    Type: AWS::SNS::Topic
    Condition: EhProd                 # só existe em prod
Outputs:
  Endpoint:
    Value: !GetAtt Banco.Endpoint.Address
    Export: { Name: !Sub "${Ambiente}-db" }
```

Para ler um segredo existente: `{{resolve:secretsmanager:loja/db:SecretString:senha}}`. Nunca escreva a senha no template. Parâmetro sensível: `NoEcho: true`.

### 8.3 O que acontece em um update

| Comportamento | Efeito | Exemplo |
|---|---|---|
| **No interruption** | Nada para | Mudar a memória da Lambda |
| **Some interruption** | Pausa curta | Mudar o tipo de algumas EC2 |
| **Replacement** | **Cria outro** e apaga o antigo. Novo ID físico | Mudar a chave de uma tabela |

> 💥 **Replacement de banco = perda de dados**, se você não usar `UpdateReplacePolicy` e backup. Veja antes no **change set**.

### 8.4 Ferramentas

| Necessidade | Recurso |
|---|---|
| Ver antes de aplicar | **Change set** |
| Descobrir mudança manual | **Drift detection** (detecta, **não corrige**) |
| Várias contas e regiões | **StackSets** |
| Reusar componentes | **Nested stacks** |
| Compartilhar valores entre stacks | **Export / ImportValue** |
| Impedir update de um recurso | **Stack policy** |
| Impedir apagar a stack | **Termination protection** |
| Fazer algo que o CloudFormation não faz | **Custom resource** (Lambda) |
| Voltar se um alarme disparar no deploy | **Rollback triggers** |
| Esperar a EC2 configurar tudo | **`cfn-init`** + **`cfn-signal`** + CreationPolicy |
| Ordem entre recursos | `DependsOn` (o `!Ref` e o `!GetAtt` já criam a ordem) |

### 8.5 Estados e erros

| Estado ou erro | O que fazer |
|---|---|
| `CREATE_FAILED` → `ROLLBACK_COMPLETE` | A stack não serve mais. **Apague** e crie de novo |
| `UPDATE_ROLLBACK_COMPLETE` | Voltou ao estado anterior. Corrija e tente de novo |
| `UPDATE_ROLLBACK_FAILED` | Corrija a causa e **ContinueUpdateRollback** (pode pular recursos) |
| `DELETE_FAILED` | Bucket com objetos, recurso em uso. Esvazie ou retenha |
| `InsufficientCapabilities` | Faltou `--capabilities` |
| "Export is in use" | Outra stack importa. Remova lá primeiro |
| Quero manter o que deu certo para depurar | `--disable-rollback` |

**Primeiro lugar para olhar:** os **stack events**. Procure o **primeiro** erro. Os seguintes costumam ser consequência.

| Capability | Quando |
|---|---|
| `CAPABILITY_IAM` | Cria recursos IAM |
| `CAPABILITY_NAMED_IAM` | Recursos IAM com **nome definido** |
| `CAPABILITY_AUTO_EXPAND` | Template com **macros**, como o SAM |

> 💥 Subiu um zip novo no S3 com o **mesmo nome**? O CloudFormation **não percebe**. Mude o `S3Key` ou o `S3ObjectVersion`. O `sam deploy` resolve isso sozinho.

---

## 9. SAM (CAI MUITO)

### 9.1 Template completo e enxuto

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31      # sem isto, não é SAM
Globals:
  Function: { Runtime: dotnet10, Timeout: 15, MemorySize: 512, Tracing: Active }
Resources:
  Pedidos:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/Pedidos/
      Handler: Pedidos::Pedidos.Function::Handler
      Environment: { Variables: { TABELA: !Ref Tabela } }
      Policies:
        - DynamoDBCrudPolicy: { TableName: !Ref Tabela }
      Events:
        Post: { Type: HttpApi, Properties: { Path: /pedidos, Method: post } }
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Canary10Percent5Minutes
        Alarms: [!Ref Erros]
  Tabela: { Type: AWS::Serverless::SimpleTable }
  Erros:
    Type: AWS::CloudWatch::Alarm
    Properties:
      Namespace: AWS/Lambda
      MetricName: Errors
      Dimensions: [{ Name: FunctionName, Value: !Ref Pedidos }, { Name: Resource, Value: !Sub "${Pedidos}:live" }]
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 1
      Threshold: 1
      ComparisonOperator: GreaterThanOrEqualToThreshold
      TreatMissingData: notBreaching
```

O que esse texto curto cria: Lambda, role, API, permissão de invocação, tabela, versão, alias, aplicação e grupo do CodeDeploy.

### 9.2 Comandos

| Comando | Faz |
|---|---|
| `sam init` | Projeto inicial |
| `sam build` | Compila em `.aws-sam/` |
| `sam validate` | Confere o template |
| `sam local invoke Pedidos -e evento.json` | Executa uma vez, no Docker |
| `sam local start-api` | API local |
| `sam local generate-event sqs receive-message` | Evento de exemplo |
| `sam deploy --guided` | Publica e salva as respostas em **`samconfig.toml`** |
| `sam sync --watch` | Atualiza rápido. **Só desenvolvimento**, porque gera drift |
| `sam logs --tail` | Logs ao vivo |
| `sam delete` | Apaga a stack |

### 9.3 Policy templates

| Template | Para |
|---|---|
| `DynamoDBReadPolicy` / `DynamoDBCrudPolicy` | Tabela |
| `S3ReadPolicy` / `S3CrudPolicy` | Bucket |
| `SQSPollerPolicy` / `SQSSendMessagePolicy` | Ler / enviar na fila |
| `LambdaInvokePolicy` | Chamar outra função |
| `SSMParameterReadPolicy`, `KMSDecryptPolicy` | Configuração e chaves |

"Least privilege com menos código no SAM" → **policy templates**.

> 💡 O deploy gradual depende do **`AutoPublishAlias`**. Na primeira vez, publique só com o alias. No deploy seguinte, acrescente o `DeploymentPreference`.

---

## 10. CDK

```
C# ──cdk synth──► template CloudFormation ──cdk deploy──► stack
```

| Nível | O que é | Exemplo |
|---|---|---|
| **L1** (`Cfn...`) | Espelho do CloudFormation | `CfnBucket` |
| **L2** | Bons padrões + métodos como `GrantRead` | `Bucket` |
| **L3** | Solução pronta | `ApplicationLoadBalancedFargateService` |

| Comando | Quando |
|---|---|
| **`cdk bootstrap`** | **Uma vez** por conta **e** região. Cria bucket, repositório ECR e roles |
| `cdk synth` | Ver o template |
| `cdk diff` | Ver a mudança |
| `cdk deploy` | Publicar |

**Testar infraestrutura com xUnit:**

```csharp
[Fact]
public void Tabela_deve_ser_on_demand()
{
    var stack = new PedidosStack(new App(), "Teste");
    var template = Template.FromStack(stack);
    template.HasResourceProperties("AWS::DynamoDB::Table", new Dictionary<string, object>
    {
        ["BillingMode"] = "PAY_PER_REQUEST"
    });
}
```

**Fine-grained assertions** conferem propriedades. **Snapshot tests** comparam o template inteiro com o anterior.

### Qual ferramenta?

| Enunciado | Resposta |
|---|---|
| "Linguagem de programação conhecida", "reuso", "loops" | **CDK** |
| "Serverless", "testar localmente", "template simples" | **SAM** |
| "Só entregar o código web" | **Beanstalk** |
| "YAML/JSON, qualquer serviço" | **CloudFormation** |

---

## 11. Testes e ambientes

| Tipo | Como |
|---|---|
| **Unitário** | xUnit + fakes das portas. Sem AWS |
| **Integração** | Ambiente de teste real, criado pelo mesmo template |
| **API de terceiros** | **Mock integration** do API Gateway |
| **Evento de exemplo** | `sam local generate-event`, test events do console |
| **Ponta a ponta** | Depois do deploy em homologação, antes da aprovação |
| **Validação em produção** | Hooks do CodeDeploy + alarmes |

| Separar ambientes com... | Exemplo |
|---|---|
| Stacks ou contas | `loja-dev`, `loja-prod` |
| Alias da Lambda | `dev`, `prod` |
| Stage do API Gateway | `/dev`, `/prod` + stage variables |
| Tag da imagem | `api:1.4.2` |
| Branch do Amplify | `main`, `dev` |
| Caminho no Parameter Store | `/loja/dev/...` |

---

## 12. IA no ciclo de entrega (novo na C03)

| Etapa | Uso da IA | Controle que continua |
|---|---|---|
| Planejar | **Kiro specs**: `requirements.md` → `design.md` → `tasks.md` | Pessoa revisa |
| Codar | Sugestões, refatoração, regras em **steering** | Code review |
| Testar | Gerar testes e apontar cobertura. **Hooks** do Kiro ao salvar | Testes rodam no **pipeline** |
| Publicar | Resumir mudanças, apoiar a aprovação, validar após o deploy | Aprovação, alarmes, rollback |
| Corrigir | Explicar o erro do log e propor a correção | Pessoa confirma a causa |

> 💡 Na alternativa certa, a IA **acelera** e o pipeline **garante**. Desconfie de "publicar direto" ou "dar acesso de administrador à ferramenta".

---

## 13. Sintoma → causa → solução

| Sintoma | Causa | Solução |
|---|---|---|
| CodeBuild: `Cannot connect to the Docker daemon` | Sem privileged mode | Ativar |
| CodeBuild não acha o buildspec | Fora da raiz ou outro nome | Corrigir o caminho |
| CodeDeploy pula todos os eventos | Agent ou rede | Instalar, liberar 443, conferir a role |
| Hook em Lambda fica parado e falha | Não devolveu o status | `PutLifecycleEventHookExecutionStatus` |
| Pipeline: `AccessDenied` no artifact em outra conta | Chave ou bucket sem permissão | Customer managed key + policies |
| Aprovação virou falha | Passou de 7 dias | Executar de novo |
| `InsufficientCapabilities` | Cria IAM | `--capabilities CAPABILITY_IAM` |
| Lambda não muda após o deploy | Mesmo `S3Key` | Nome ou versão novos |
| Stack presa em `UPDATE_ROLLBACK_FAILED` | Recurso mudado por fora | ContinueUpdateRollback |
| `cdk deploy` pede recursos inexistentes | Sem bootstrap | `cdk bootstrap` |
| Beanstalk ignora a configuração | `.ebextensions` fora da raiz, ou sem `.config` | Corrigir |

---

## 14. 🪤 PEGADINHAS DE PROVA

1. **buildspec** = CodeBuild. **appspec** = CodeDeploy.
2. Agent do CodeDeploy só em **EC2 e on-premises**.
3. Lambda e ECS **não** têm in-place.
4. **Canary** = 2 degraus. **Linear** = escada.
5. `ApplicationStop` roda o script da versão **anterior**.
6. Não dá para pôr script em `Install` nem em `DownloadBundle`.
7. Testar antes do tráfego real no ECS → **`AfterAllowTestTraffic`**.
8. Rollback = **novo deployment**.
9. Aprovação manual expira em **7 dias**.
10. Compile **uma vez** e promova o mesmo artifact.
11. Artifacts ficam no **S3**.
12. Docker no CodeBuild → **privileged mode**.
13. Só **Resources** é obrigatória (no SAM, `Transform` também).
14. **`DeletionPolicy`** = apagar a stack. **`UpdateReplacePolicy`** = substituir o recurso.
15. Drift **detecta**, não corrige.
16. `ROLLBACK_COMPLETE` na criação → apague a stack.
17. IAM com nome → `CAPABILITY_NAMED_IAM`.
18. `Ref` de fila = URL. `GetAtt Arn` = ARN.
19. Export em uso não pode mudar.
20. `sam sync` é só para desenvolvimento.
21. `cdk bootstrap` é por **conta e região**.
22. Blue/green no Beanstalk = **swap URL** (DNS).

---

## 15. 📝 Mini simulado (tente antes de abrir a resposta)

**1.** Um serviço ECS usa blue/green com CodeDeploy. A equipe quer rodar testes automáticos na versão nova **antes** de qualquer usuário real. Onde colocar?

A. `AfterAllowTraffic`
B. `ValidateService`
C. `AfterAllowTestTraffic`
D. `ApplicationStart`

<details><summary>Resposta</summary>

**C.** Roda com o tráfego de teste já ligado. **A** é tarde demais. **B** e **D** são de EC2.
</details>

**2.** Um deploy de Lambda deve aumentar o tráfego em 10% **a cada** minuto. Qual configuração?

A. `LambdaLinear10PercentEvery1Minute`
B. `LambdaCanary10Percent5Minutes`
C. `LambdaAllAtOnce`
D. `OneAtATime`

<details><summary>Resposta</summary>

**A.** **B** vai de 10% a 100% em dois passos. **C** é imediato. **D** é de EC2.
</details>

**3.** Um build no CodeBuild executa `docker build` e falha ao conectar no Docker daemon. O que fazer?

A. Trocar para `sam build`
B. Mover o comando para `install`
C. Aumentar o timeout
D. Ativar o privileged mode no projeto

<details><summary>Resposta</summary>

**D.** Necessário para construir imagens. **B** e **C** não dão acesso ao Docker. **A** não resolve a causa.
</details>

**4.** Uma empresa compila o projeto separadamente para homologação e produção. Um bug apareceu só em produção, porque uma dependência mudou entre os builds. Qual é a melhor prática?

A. Compilar três vezes e comparar
B. Compilar uma vez e promover o mesmo artifact entre os ambientes
C. Compilar direto na instância de produção
D. Desligar o cache

<details><summary>Resposta</summary>

**B.** O que foi testado é o que vai para produção. **A** e **C** mantêm o risco. **D** não garante builds iguais.
</details>

**5.** Um update do CloudFormation vai alterar uma propriedade que exige **replacement** do RDS. Como garantir uma cópia dos dados do banco antigo?

A. `DeletionPolicy: Retain` apenas
B. `DependsOn`
C. `UpdateReplacePolicy: Snapshot`
D. Drift detection

<details><summary>Resposta</summary>

**C.** Vale para a substituição durante o update. **A** vale quando a stack é apagada ou o recurso sai do template. **B** define ordem. **D** detecta mudanças manuais.
</details>

**6.** Uma stack nova falhou e está em `ROLLBACK_COMPLETE`. A equipe corrigiu o template. Qual é o próximo passo?

A. Apagar a stack e criá-la de novo
B. Executar um update
C. ContinueUpdateRollback
D. Criar um change set de update

<details><summary>Resposta</summary>

**A.** Nesse estado, a stack não aceita update (**B** e **D**). **C** é para `UPDATE_ROLLBACK_FAILED`.
</details>

**7.** Um template cria uma role com `RoleName: app-role`. O deploy falha com `InsufficientCapabilities`, mesmo com `CAPABILITY_IAM`. O que usar?

A. `CAPABILITY_AUTO_EXPAND`
B. `AdministratorAccess`
C. `NoEcho`
D. `CAPABILITY_NAMED_IAM`

<details><summary>Resposta</summary>

**D.** Exigida quando o recurso IAM tem nome próprio. **A** é para macros. **B** não é capability. **C** esconde parâmetros.
</details>

**8.** Uma equipe de C# quer definir infraestrutura com classes reutilizáveis e testes xUnit. Qual ferramenta?

A. SAM
B. AWS CDK
C. Beanstalk
D. CodeArtifact

<details><summary>Resposta</summary>

**B.** Código e testes em C#. **A** usa YAML. **C** abstrai a infraestrutura. **D** guarda pacotes.
</details>

**9.** Um recurso do SAM deve só **ler** de uma fila SQS, com least privilege e o mínimo de YAML. O que usar em `Policies`?

A. `AmazonSQSFullAccess`
B. Uma policy com `sqs:*`
C. O policy template `SQSPollerPolicy`
D. Access key em variável de ambiente

<details><summary>Resposta</summary>

**C.** Permissões limitadas àquela fila. **A** e **B** são amplas. **D** é inseguro.
</details>

**10.** Após um deploy ruim em EC2, o CodeDeploy fez rollback. Como isso aparece?

A. Como um novo deployment com a última revisão boa
B. Como o mesmo deployment com status anterior
C. Como um snapshot restaurado
D. Como uma nova instância EC2

<details><summary>Resposta</summary>

**A.** Novo ID de deployment. **C** e **D** não fazem parte do rollback do CodeDeploy.
</details>

**11.** Uma aplicação no Beanstalk precisa atualizar para uma **versão de plataforma incompatível**, sem queda e podendo voltar em minutos. O que fazer?

A. All at once
B. Rolling
C. Editar a EC2 por SSH
D. Novo ambiente, testes e swap de URL

<details><summary>Resposta</summary>

**D.** Blue/green. **A** derruba. **B** mistura versões. **C** é perdido quando a instância é trocada.
</details>

**12.** Desenvolvedores querem ver mudanças de código da Lambda em segundos no ambiente de **dev**. Qual comando?

A. `sam deploy --guided`
B. `sam sync --watch`
C. `cdk bootstrap`
D. `sam package`

<details><summary>Resposta</summary>

**B.** Envia direto pelas APIs dos serviços. **A** faz um deploy completo. **C** prepara a conta. **D** só empacota.
</details>

**13.** Uma função de validação no hook `BeforeAllowTraffic` roda sem erro, mas o deploy falha depois de esperar. **(Escolha 2 causas possíveis)**

A. A função não chamou `PutLifecycleEventHookExecutionStatus`
B. O agent do CodeDeploy está parado
C. Faltou o `buildspec.yml`
D. A role da função não tem permissão para informar o status ao CodeDeploy
E. O bucket não tem versionamento

<details><summary>Resposta</summary>

**A e D.** Sem receber o resultado, o CodeDeploy considera falha. **B** é de EC2. **C** é do CodeBuild. **E** não tem relação.
</details>

**14.** Um pipeline na conta de ferramentas publica na conta de produção e falha ao ler o artifact. **(Escolha 2 itens necessários)**

A. Cifrar os artifacts com uma customer managed key que permita a conta de produção
B. Tornar o bucket público
C. Permitir o acesso da role de produção na bucket policy dos artifacts
D. Compartilhar a chave `aws/s3`
E. Copiar os artifacts por e-mail

<details><summary>Resposta</summary>

**A e C.** Chave e bucket liberados. **B** é inseguro. **D** não é possível. **E** não faz sentido.
</details>

**15.** A senha do banco aparece em texto puro em um template. Qual é a correção mais segura?

A. Passar a senha como `Default` de um parâmetro
B. Colocar a senha em um Mapping
C. Usar uma referência dinâmica ao Secrets Manager (`{{resolve:secretsmanager:...}}`)
D. Guardar a senha em um Output

<details><summary>Resposta</summary>

**C.** O valor é buscado na hora e não fica no template. **A**, **B** e **D** continuam expondo.
</details>

**Meu resultado:** ____ / 15

---

## 16. 🧠 Resumo de 1 minuto (flashcards)

- **CodeBuild** `buildspec.yml` · install, pre_build, build, post_build
- **CodeDeploy** `appspec` · EC2 com agent e scripts · Lambda e ECS com funções
- **Ordem EC2** Stop, Download, BeforeInstall, Install, AfterInstall, Start, Validate
- **ECS com tráfego de teste** `AfterAllowTestTraffic`
- **Canary** 2 degraus · **linear** escada
- **Rollback** automático por falha ou alarme, novo deployment
- **CodePipeline** artifacts no S3 · aprovação de 7 dias · build uma vez
- **Beanstalk** rápido = all at once · barato e cheio = additional batch · seguro = immutable · swap URL = blue/green
- **`.ebextensions/*.config`** na raiz
- **CloudFormation** só Resources · 500 recursos
- **Ver antes** change set · **mudança manual** drift · **várias contas** StackSets
- **Apagar** DeletionPolicy · **substituir** UpdateReplacePolicy
- **IAM com nome** `CAPABILITY_NAMED_IAM`
- **SAM** Transform · policy templates · `AutoPublishAlias` + `DeploymentPreference`
- **Testar local** `sam local invoke` · **dev rápido** `sam sync`
- **CDK** L1, L2, L3 · bootstrap por conta e região
- **Kiro** requirements, design, tasks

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

- CodeDeploy: [Configurações](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html) · [AppSpec](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file.html) · [Hooks](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html) · [Rollback](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html) · [Problemas comuns](https://docs.aws.amazon.com/codedeploy/latest/userguide/troubleshooting-deployments.html)
- [Buildspec](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html) · [Cache](https://docs.aws.amazon.com/codebuild/latest/userguide/build-caching.html) · [CodeArtifact](https://docs.aws.amazon.com/codeartifact/latest/ug/tokens-authentication.html) · [Aprovações](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html) · [Stage rollback](https://docs.aws.amazon.com/codepipeline/latest/userguide/stage-rollback.html)
- Beanstalk: [Políticas](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.deploy-existing-version.html) · [.ebextensions](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ebextensions.html) · [Swap URL](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.CNAMESwap.html)
- CloudFormation: [Limites](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html) · [Updates](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-update-behaviors.html) · [Falhas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stack-failure-options.html) · [Capabilities](https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/API_CreateStack.html) · [Rollback triggers](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-rollback-triggers.html) · [UpdateReplacePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-updatereplacepolicy.html)
- SAM: [Deploy gradual](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/automating-updates-to-serverless-apps.html) · [Policy templates](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-policy-templates.html) · [sam sync](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-sync.html) · CDK: [Bootstrap](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html) · [Testes](https://docs.aws.amazon.com/cdk/v2/guide/testing.html) · [Kiro specs](https://kiro.dev/docs/specs/)
