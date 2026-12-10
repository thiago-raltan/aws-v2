# DIA 6 — Simulado geral (dia leve)

**Tempo:** cerca de 2h45 · Dia leve: **nenhum conteúdo novo**

| Bloco | Tempo |
|---|---|
| Aquecimento: tabelas "O que errei" dos Dias 1 a 5 | 15 min |
| Simulado: 40 questões, sem consulta | **80 min** |
| Pausa | — |
| Correção e plano de revisão | 45 min |
| Reler só os temas errados | 25 min |

**Regras:** cronômetro em 80 minutos (o mesmo ritmo da prova, 2 min por questão), celular longe. Marque "?" quando chutar. Travou? Chute, marque e siga.

**Distribuição:** Desenvolvimento 12 · Segurança 10 · Testes e Deploy 9 · Troubleshooting e Otimização 9 (os pesos da prova).

## Folha de respostas

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

| 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

| 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

| 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

---

# QUESTÕES

**1.** Uma loja recebe pedidos por uma API que chama o serviço de faturamento diretamente. Quando o faturamento fica lento, os pedidos falham. A empresa quer que os pedidos sejam aceitos mesmo com o faturamento fora do ar. O que fazer?

A. Aumentar o timeout da API
B. Executar o faturamento em instâncias maiores
C. Colocar uma fila SQS entre a API e o faturamento
D. Ativar cache no API Gateway

**2.** Uma role anexada a uma Lambda tem permissão para `s3:GetObject` em um bucket. A bucket policy tem um Deny explícito para essa role. O que acontece quando a função lê um objeto?

A. O acesso é negado
B. O acesso é permitido, porque a role tem Allow
C. O acesso é permitido só por HTTPS
D. Vale a policy criada por último

**3.** Uma equipe usa CodeDeploy para publicar em instâncias EC2. O deploy falha em uma instância nova, sem executar nenhum hook. Qual é a causa mais provável?

A. Falta o arquivo `buildspec.yml`
B. A instância não tem um alias configurado
C. O bucket de artifacts tem versionamento
D. O CodeDeploy agent não está instalado ou em execução

**4.** Uma Lambda processa imagens. Os logs mostram `Max Memory Used: 512 MB` com memória configurada de 512 MB, e a execução termina com `signal: killed`. O que fazer?

A. Aumentar o timeout
B. Aumentar a memória
C. Configurar provisioned concurrency
D. Mover a função para uma VPC

**5.** Uma tabela DynamoDB recebe 25 leituras eventualmente consistentes por segundo de itens de 15 KB. Quantas RCUs são necessárias?

A. 25
B. 100
C. 50
D. 94

**6.** Um aplicativo web precisa de cadastro, login com Google e MFA, com o mínimo de código. Depois, as chamadas à API REST devem aceitar apenas usuários logados. Qual é a solução?

A. Cognito User Pool com Cognito authorizer no API Gateway
B. IAM users com access keys no navegador
C. API keys com usage plan
D. Cognito Identity Pool com acesso de convidado

**7.** Um sistema de jogos precisa publicar eventos de partida para 4 aplicações diferentes, que leem no seu próprio ritmo. Uma delas precisa **reprocessar** os dados das últimas 48 horas. Qual serviço?

A. SQS standard
B. SNS
C. SQS FIFO
D. Kinesis Data Streams com retenção de pelo menos 48 horas

**8.** Uma empresa quer saber quais recursos de uma stack do CloudFormation foram alterados manualmente no console. O que usar?

A. Change set
B. Drift detection
C. Stack policy
D. Nested stack

**9.** Uma Lambda usada por uma API tem picos previsíveis às 9h, e os usuários reclamam de lentidão nesse horário por causa de cold starts. Qual é a solução MAIS econômica?

A. Provisioned concurrency fixa de 1.000 o dia todo
B. Reserved concurrency alta
C. Provisioned concurrency agendada para antes das 9h
D. Migrar para EC2

**10.** Um serviço grava eventos no DynamoDB com uma Lambda acionada por SQS standard. Alguns pedidos aparecem em duplicidade. Como garantir que cada pedido seja gravado uma única vez?

A. `PutItem` com `attribute_not_exists` na chave do pedido
B. `BatchWriteItem`
C. Leitura fortemente consistente depois da gravação
D. Aumentar a retenção da fila

**11.** Uma aplicação precisa permitir que clientes sem conta AWS baixem uma fatura em PDF de um bucket privado, por no máximo 15 minutos. Qual solução exige MENOS esforço?

A. Criar um IAM user por cliente
B. Gerar uma presigned URL com expiração de 15 minutos
C. Tornar o objeto público e apagá-lo depois de 15 minutos
D. Copiar o arquivo para um bucket público

**12.** Um time quer que o build no CodeBuild seja mais rápido. Os logs mostram que a maior parte do tempo é gasta baixando pacotes NuGet. O que fazer?

A. Trocar a ordem das fases
B. Desativar os testes
C. Salvar os artifacts em outra região
D. Configurar a seção `cache` no buildspec

**13.** Um desenvolvedor precisa saber qual dos 6 microsserviços causa a lentidão em uma requisição. Qual serviço é o mais indicado?

A. CloudTrail
B. AWS Config
C. X-Ray
D. CloudWatch Dashboards

**14.** Um fluxo de pedidos executa pagamento, reserva de estoque e envio. Se o envio falhar, o pagamento e a reserva devem ser desfeitos. Qual solução exige MENOS código de controle?

A. Step Functions com `Catch` apontando para etapas de compensação
B. Uma Lambda que chama as outras e guarda o estado em memória
C. Três filas SQS com DLQ
D. Um cron que procura pedidos com erro

**15.** Uma aplicação no Bedrock deve recusar perguntas sobre aconselhamento jurídico. O que configurar no guardrail?

A. Sensitive information filter
B. Contextual grounding
C. Word filter com a palavra "lei"
D. Denied topics

**16.** Uma API REST devolve `403 Missing Authentication Token` para um recurso recém-criado. Os outros recursos funcionam. Qual é a causa mais provável?

A. O timeout da integração
B. A API não foi publicada no stage depois da mudança
C. A Lambda ficou sem memória
D. O throttling da conta

**17.** Uma equipe deseja executar containers sem gerenciar servidores, com balanceamento de carga e o MENOR esforço operacional. Qual é a escolha?

A. ECS com Fargate
B. ECS com instâncias EC2
C. EKS com nós autogerenciados
D. Docker em uma única EC2

**18.** Uma aplicação em EC2 precisa enviar a métrica de uso de **memória** ao CloudWatch. O que é necessário?

A. Ativar detailed monitoring
B. Nada, a métrica já existe
C. Instalar e configurar o CloudWatch agent
D. Ativar o CloudTrail

**19.** Uma empresa usa uma customer managed key no KMS. Uma role consegue listar objetos, mas falha ao **enviar** arquivos com SSE-KMS. Qual permissão provavelmente falta?

A. `kms:CreateKey`
B. `kms:GenerateDataKey`
C. `kms:ScheduleKeyDeletion`
D. `s3:GetBucketLocation`

**20.** Um tópico SNS envia todos os eventos para 5 filas. Cada serviço descarta 90% das mensagens no código. Como reduzir custo e processamento?

A. Aumentar o visibility timeout
B. Criar um tópico por mensagem
C. Trocar as filas por FIFO
D. Aplicar filter policies nas assinaturas

**21.** Uma empresa quer publicar a nova versão de um serviço ECS com a possibilidade de testá-la **antes** de receber tráfego de produção e voltar rapidamente. Qual estratégia?

A. Blue/green com tráfego de teste
B. Rolling update com `minimumHealthyPercent` 0
C. Parar o serviço e iniciar de novo
D. Sobrescrever a tag `latest`

**22.** Uma Lambda na VPC grava em uma tabela DynamoDB e recebe timeout. A função não precisa de internet. Qual solução é a mais econômica?

A. NAT gateway
B. Mover a função para uma subnet pública
C. Gateway VPC endpoint para o DynamoDB
D. Aumentar o timeout da função

**23.** Um desenvolvedor precisa chamar a CLI com credenciais temporárias protegidas por MFA, usando seu IAM user. Qual API do STS?

A. `AssumeRoleWithSAML`
B. `GetSessionToken`
C. `GetCallerIdentity`
D. `DecodeAuthorizationMessage`

**24.** Uma equipe quer que os traces do X-Ray possam ser filtrados pelo plano do cliente (gratuito ou pago). O que adicionar ao código?

A. Metadata
B. Um log group por plano
C. Uma regra de sampling
D. Annotation

**25.** Uma API recebe documentos JSON grandes e inválidos, que custam execuções de Lambda. Como rejeitar esses pedidos antes da função, com o MENOR esforço?

A. Ativar request validation com um model na REST API
B. Criar um Lambda authorizer que valide o corpo
C. Aumentar a memória da Lambda
D. Colocar um ALB na frente

**26.** Uma aplicação .NET lê um segredo do Secrets Manager a cada invocação da Lambda. O custo e a latência estão altos. O que fazer?

A. Gravar o segredo no código
B. Guardar o segredo em cache entre invocações, com expiração
C. Copiar o segredo para um bucket público
D. Desativar a rotação

**27.** Um time precisa implantar o mesmo conjunto de recursos em 12 contas e 3 regiões. Qual recurso do CloudFormation?

A. Nested stacks
B. Change sets
C. StackSets
D. Custom resources

**28.** Uma tabela DynamoDB provisionada tem um GSI. As escritas na **tabela** sofrem throttling, embora ela tenha WCU sobrando. Qual é a causa?

A. O GSI não tem capacidade de escrita suficiente
B. O TTL está ativo
C. As leituras são eventualmente consistentes
D. O item tem menos de 1 KB

**29.** Um agente de IA atende vários clientes ao mesmo tempo. A empresa exige que os dados de uma conversa nunca apareçam em outra. Qual característica atende?

A. Aumentar o número de tokens
B. Usar um prompt pedindo sigilo
C. Compartilhar a mesma memória entre as sessões
D. Isolamento de sessão no AgentCore Runtime, com ambiente dedicado por sessão

**30.** Uma equipe quer testar localmente uma Lambda acionada por S3, sem publicar nada. **(Escolha 2)**

A. `sam deploy --guided`
B. `sam local generate-event s3 put`
C. `cdk bootstrap`
D. `sam local invoke` com o arquivo de evento
E. `aws s3 sync`

**31.** Um site global serve imagens de um bucket S3 em São Paulo, e usuários da Europa reclamam de lentidão. O bucket deve continuar privado. **(Escolha 2)**

A. Criar uma distribuição CloudFront
B. Tornar o bucket público
C. Configurar OAC e liberar só a distribuição na bucket policy
D. Ativar S3 Object Lock
E. Aumentar o tamanho das imagens

**32.** Uma função usa `Scan` com `FilterExpression` para buscar pedidos de um cliente. A tabela tem PK `OrderId`. O custo está alto. Qual mudança reduz mais o consumo de RCU?

A. Adicionar `ProjectionExpression`
B. Criar um GSI com `CustomerId` e usar `Query`
C. Usar parallel scan
D. Usar leitura fortemente consistente

**33.** Uma aplicação deve alterar o limite de desconto em produção sem novo deploy. A mudança precisa ser **validada**, aplicada aos poucos e revertida se os erros subirem. Qual serviço?

A. Parameter Store
B. Secrets Manager
C. AppConfig
D. S3 com versionamento

**34.** Uma empresa armazena CPFs nos logs sem querer. É preciso mascará-los automaticamente nos novos logs, sem mudar o código. O que usar?

A. Data protection policy no CloudWatch Logs
B. Metric filter
C. Subscription filter para o S3
D. Criptografia com KMS

**35.** Após um deploy, os erros da aplicação aumentaram. A equipe quer que os próximos deploys da Lambda **voltem sozinhos** nessa situação. **(Escolha 2)**

A. Criar um alarme do CloudWatch para os erros
B. Aumentar a retenção dos logs
C. Publicar sempre em `$LATEST`
D. Associar o alarme ao deployment do CodeDeploy, com rollback automático
E. Ativar o CloudTrail

**36.** Uma fila SQS recebe picos de mensagens. Os consumidores em EC2 devem aumentar e diminuir conforme o acúmulo. Qual métrica é a melhor base para o Auto Scaling?

A. `CPUUtilization` do banco
B. `NetworkIn`
C. `ApproximateNumberOfMessagesVisible` em relação ao número de instâncias
D. `BucketSizeBytes`

**37.** Um desenvolvedor criou uma layer com bibliotecas para a função. O upload falha com erro de tamanho: o total descompactado é de 400 MB. Qual é a solução?

A. Dividir em 5 layers
B. Empacotar a função como imagem de container
C. Aumentar o `/tmp`
D. Aumentar a memória para 10 GB

**38.** Uma API tem `Latency` de 3.000 ms e `IntegrationLatency` de 150 ms. Onde investigar primeiro?

A. Na consulta ao banco feita pelo backend
B. Na memória da Lambda do backend
C. No tamanho da tabela
D. No que roda antes do backend, como o Lambda authorizer

**39.** Um ranking de jogadores precisa ser atualizado e consultado em tempo real, com latência abaixo de 1 ms. Qual é a melhor opção?

A. ElastiCache for Valkey ou Redis OSS com sorted sets
B. ElastiCache for Memcached
C. Amazon Athena
D. RDS com read replica

**40.** Uma empresa vai chamar modelos do Bedrock a partir de uma VPC. O tráfego não pode passar pela internet, e o acesso deve ser restrito a um modelo. **(Escolha 2)**

A. Criar um gateway endpoint
B. Criar um interface endpoint para `bedrock-runtime`
C. Usar `"Resource": "*"` na policy
D. Permitir `bedrock:InvokeModel` apenas no ARN do modelo
E. Salvar access keys no container

---

# ✋ PARE. Só continue depois de responder tudo.

---

# GABARITO COMENTADO

Domínios: **D1** Desenvolvimento · **D2** Segurança · **D3** Testes e Deploy · **D4** Troubleshooting e Otimização

| # | Resp. | Dom. | Tema | Por quê | Onde rever |
|---|---|---|---|---|---|
| 1 | **C** | D1 | Desacoplar | A fila guarda os pedidos. A e B continuam acoplados. D não serve para gravação | Dia 3, B |
| 2 | **A** | D2 | IAM | Deny explícito vence sempre. Não importam ordem (D) nem protocolo (C) | Dia 4, A1 |
| 3 | **D** | D3 | CodeDeploy | EC2 precisa do agent. A é do CodeBuild. B é da Lambda. C não atrapalha | Dia 5, A3 |
| 4 | **B** | D4 | Lambda | O processo morreu por falta de memória. A, C e D não dão memória | Dia 1, B10 |
| 5 | **C** | D1 | RCU | 15→16 KB = 4 unidades × 25 = 100, ÷ 2 = 50. B é a leitura forte. D não arredonda | Dia 2, A4 |
| 6 | **A** | D2 | Cognito | Login, federação e MFA prontos. B é inseguro. C não autentica. D dá credenciais AWS | Dia 4, A3 |
| 7 | **D** | D1 | Streaming | Vários leitores e replay. A, B e C não permitem reler | Dia 3, B2 |
| 8 | **B** | D3 | CloudFormation | Drift compara o real com o template. A mostra mudanças futuras. C protege. D reaproveita | Dia 5, B1 |
| 9 | **C** | D4 | Cold start | Paga só no horário do pico. A é caro. B não aquece. D é mais esforço | Dia 1, B5 |
| 10 | **A** | D1 | Idempotência | Só grava se não existir. B não aceita condição. C e D não impedem duplicidade | Dia 2, A8 |
| 11 | **B** | D2 | Presigned URL | Acesso temporário sem conta. A não escala. C e D expõem o arquivo | Dia 2, B6 |
| 12 | **D** | D3 | CodeBuild | Reaproveita os pacotes. B perde qualidade. A e C não evitam o download | Dia 5, A2 |
| 13 | **C** | D4 | Tracing | Mostra o tempo de cada serviço. A é auditoria. B é conformidade. D mostra médias, não o caminho | Dia 5, C5 |
| 14 | **A** | D1 | Saga | Catch + compensação. B perde estado se falhar. C e D exigem muito código | Dia 1, C4 |
| 15 | **D** | D2 | Guardrails | Descreve o assunto proibido. A é PII. B é fidelidade à fonte. C é exato demais e bloqueia usos legítimos | Dia 4, C4 |
| 16 | **B** | D3 | API Gateway | O recurso não existe no stage até o deploy. A seria 504, C 502 e D 429 | Dia 3, A5 |
| 17 | **A** | D3 | Containers | Fargate elimina os servidores. B, C e D exigem cuidar de máquinas | Dia 3, C4 |
| 18 | **C** | D4 | CloudWatch | Memória exige o agent. A só muda o intervalo. B é falso. D é auditoria | Dia 5, C2 |
| 19 | **B** | D2 | KMS | O S3 gera uma data key em nome de quem envia. As outras não participam do upload | Dia 2, B7 |
| 20 | **D** | D4 | SNS | Filtra antes de entregar. A e C não reduzem mensagens. B é inviável | Dia 3, B4 |
| 21 | **A** | D3 | Blue/green | Testa o novo ambiente ao lado. B e C causam queda. D não permite teste nem volta segura | Dia 3, C4 |
| 22 | **C** | D1 | VPC | O gateway endpoint não tem custo adicional. A funciona, mas é paga. B não dá internet. D esconde o problema | Dia 1, B8 |
| 23 | **B** | D2 | STS | IAM user + MFA. A é federação. C diz quem sou. D decodifica erros | Dia 4, A2 |
| 24 | **D** | D4 | X-Ray | Annotation é indexada. A não é. B não é trace. C decide quantas requisições gravar | Dia 5, C5 |
| 25 | **A** | D1 | Validação | Rejeita com 400 no gateway. B ainda executa uma Lambda, e o authorizer não recebe o corpo. C e D não validam | Dia 3, A4 |
| 26 | **B** | D2 | Segredos | Menos chamadas, e a expiração acompanha a rotação. A, C e D reduzem a segurança | Dia 4, B2 |
| 27 | **C** | D3 | StackSets | Várias contas e regiões. A é reuso. B é prévia. D é extensão | Dia 5, B1 |
| 28 | **A** | D1 | GSI | O índice atrasado freia a tabela. B, C e D não causam isso | Dia 2, A7 |
| 29 | **D** | D2 | Agentes | Uma microVM por sessão. B não é controle de segurança. C é o problema. A não tem relação | Dia 4, C5 |
| 30 | **B, D** | D3 | SAM | Gera o evento e executa localmente. A publica. C e E não testam | Dia 5, A6 |
| 31 | **A, C** | D4 | CloudFront | Cache global com bucket privado. B viola o requisito. D é retenção. E piora | Dia 2, B9 |
| 32 | **B** | D1 | Query | Lê só os itens do cliente. A e C não reduzem RCU. D aumenta | Dia 2, A6 |
| 33 | **C** | D1 | AppConfig | Validação, rollout e rollback. A, B e D só guardam valores | Dia 4, B2 |
| 34 | **A** | D2 | Logs | Mascara sem mudar código. B conta. C envia. D cifra, mas quem lê vê tudo | Dia 4, B5 |
| 35 | **A, D** | D3 | Rollback | O alarme dispara e o CodeDeploy volta. B, C e E não fazem rollback | Dia 5, A3 |
| 36 | **C** | D4 | Escala | Mede o acúmulo por instância. As outras não refletem a fila | Dia 3, B3 |
| 37 | **B** | D1 | Pacote | Imagem vai até 10 GB. A: o limite de 250 MB inclui as layers. C e D não mudam o pacote | Dia 1, B2 |
| 38 | **D** | D4 | Latência | O backend é rápido (150 ms). O atraso está no gateway ou no authorizer. A, B e C apareceriam em IntegrationLatency | Dia 3, A9 |
| 39 | **A** | D1 | Cache | Sorted sets mantêm a ordem. B não tem essa estrutura. C e D são lentos para isso | Dia 2, C2 |
| 40 | **B, D** | D2 | Bedrock | Rede privada e least privilege. A só existe para S3 e DynamoDB. C e E são inseguros | Dia 4, C3 |

---

# COMO CORRIGIR

## 1. Conte por domínio

| Domínio | Questões | Acertos | % |
|---|---|---|---|
| **D1** Desenvolvimento | 1, 5, 7, 10, 14, 22, 25, 28, 32, 33, 37, 39 | ___ / 12 | |
| **D2** Segurança | 2, 6, 11, 15, 19, 23, 26, 29, 34, 40 | ___ / 10 | |
| **D3** Testes e Deploy | 3, 8, 12, 16, 17, 21, 27, 30, 35 | ___ / 9 | |
| **D4** Troubleshooting | 4, 9, 13, 18, 20, 24, 31, 36, 38 | ___ / 9 | |
| **Total** | | ___ / 40 | |

## 2. Classifique cada erro (e cada "?")

| Tipo | Remédio |
|---|---|
| **Não sabia** | Reler a seção indicada |
| **Confundi dois serviços** | Escrever a diferença em uma linha |
| **Li errado** | Anotar a palavra ignorada |
| **Chutei e acertei** | Tratar como erro |

## 3. Decida

| Acertos | Próximo passo |
|---|---|
| **32 ou mais** (80%) | Bom sinal. Amanhã, só o Dia 7 |
| **26 a 31** | Reler hoje as pegadinhas dos 2 domínios mais fracos |
| **Menos de 26** | Usar o tempo do Dia 7 nos temas errados e considerar remarcar (até 24 h antes) |

> Essas faixas são uma margem de segurança minha. A AWS não publica quantos acertos equivalem a 720.

## 4. ✍️ Meu plano de revisão

| Questão | Tema | Tipo de erro | A diferença que preciso lembrar |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

---

*Os fatos e os links oficiais de cada tema estão nos arquivos dos Dias 1 a 5.*
