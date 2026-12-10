# DIA 7 — Folha de cola e teste relâmpago (dia leve)

**Tempo:** cerca de 1h30 · Dia leve: **nada novo**

| Bloco | Tempo |
|---|---|
| Meus erros do simulado (Dia 6) | 20 min |
| Folha de cola, em voz alta | 35 min |
| Teste relâmpago | 20 min |
| Estratégia e checklist | 15 min |

**Na véspera da prova (Dia 12):** releia só a folha de cola (seções 1 a 4). Na manhã da prova, não estude.

> *c.* = valor **clássico**, comum em simulados. *a.* = valor **atual** da documentação (07/12/2026).

---

# 1. 🔢 NÚMEROS

| Serviço | Decore |
|---|---|
| **Lambda** | 128 MB a 10.240 MB · 1 vCPU em 1.769 MB · timeout *c.* 15 min, *a.* 30 min · sync 6 MB · async *c.* 256 KB, *a.* 1 MB · `/tmp` até 10 GB · zip 50/250 MB · imagem 10 GB · 5 layers · env vars 4 KB · 1.000 de concorrência · 2 retries assíncronos |
| **Step Functions** | Standard 1 ano · Express 5 min · payload 256 KB |
| **DynamoDB** | Item 400 KB · RCU 4 KB · WCU 1 KB · partição 3.000/1.000 · página 1 MB · batch get 100, write 25 · transação 100 · LSI 5, GSI 20 · Streams 24 h |
| **S3** | Objeto *c.* 5 TB, *a.* 50 TB · PUT 5 GB · multipart a partir de 100 MB · 3.500 escritas e *c.* 5.500, *a.* 11.000 leituras/s por prefixo · presigned até 7 dias · IA 30 dias, Glacier 90, Deep Archive 180 |
| **API Gateway** | 29 s · 10 MB · 10.000 req/s, burst 5.000 · cache 300 s (máx. 3.600) |
| **SQS** | Mensagem *c.* 256 KB, *a.* 1 MB · retenção 4 dias (máx. 14) · visibility 30 s (máx. 12 h) · long polling 20 s · delay 15 min · lote 10 · dedup 5 min · com Lambda: visibility ≥ 6 × timeout |
| **Kinesis** | Shard: entra 1 MB/s ou 1.000 reg/s, sai 2 MB/s · 24 h a 365 dias |
| **EventBridge** | 5 destinos por regra · retry de 24 h e 185 vezes |
| **KMS** | Encrypt 4 KB · exclusão em 7 a 30 dias |
| **STS** | AssumeRole: 1 h (máx. 12 h) · chaining 1 h |
| **Segredos** | Secrets Manager 64 KB · Parameter Store 4 KB (Advanced 8 KB) |
| **Cognito** | ID e access: 1 h por padrão (5 min a 1 dia) · refresh: 30 dias |
| **CloudFormation** | 500 recursos · template 1 MB via S3 |
| **CloudWatch** | Métrica 1 min (high-res 1 s) · 30 dimensions |
| **X-Ray** | 1 req/s + 5% · porta UDP 2000 · 50 annotations |
| **CloudTrail** | 90 dias de histórico |

**Contas:**

```
RCU  = ⌈KB ÷ 4⌉ × leituras/s   (eventual ÷ 2, transacional × 2)
WCU  = ⌈KB ÷ 1⌉ × escritas/s   (transacional × 2)
Concorrência Lambda = req/s × duração em segundos
Shards = maior entre (MB/s de entrada), (registros/s ÷ 1.000), (MB/s de saída ÷ 2)
"Por minuto"? Divida por 60 primeiro!
```

---

# 2. ⚔️ X vs Y

| Dúvida | Decisão |
|---|---|
| Reserved x Provisioned concurrency | Garantir e limitar x eliminar cold start |
| Destination x DLQ da Lambda | Com detalhes, sucesso e falha x só o evento que falhou |
| Execution role x resource policy (Lambda) | O que a função acessa x quem a chama |
| Standard x Express | Longo, exactly-once, aprovação x curto, alto volume |
| Parallel x Map | Tarefas diferentes x mesma tarefa por item |
| Query x Scan | Por chave x tabela inteira |
| LSI x GSI | Mesma PK, na criação, leitura forte x outra PK, a qualquer hora, eventual |
| Batch x transação | Parcial x tudo ou nada |
| DAX x ElastiCache | Só DynamoDB, sem mudar código x qualquer fonte, com código |
| Lazy loading x write-through | Pode ficar velho x sempre atual |
| Redis/Valkey x Memcached | Réplica, sorted sets x simples, multi-thread |
| Multi-AZ x read replica | Disponibilidade x leitura |
| Presigned x signed URL x signed cookies | S3 x CloudFront, 1 arquivo x CloudFront, vários |
| SSE-S3 x SSE-KMS x client-side | Simples x auditoria e controle x cifrar antes de enviar |
| REST x HTTP API | Cache, API key, mock, validação, WAF x barata e simples |
| Usage plan x authorizer | Limitar x autenticar |
| SQS x SNS x EventBridge x Kinesis | Fila x fan-out x regras e SaaS x stream com replay |
| Standard x FIFO | Vazão x ordem por grupo |
| Data Streams x Firehose | Processar, com replay x entregar no destino |
| Task role x execution role (ECS) | Seu código x agente (imagem, logs, segredos) |
| Fargate x EC2 | Sem servidor x controle |
| Liveness x readiness | Reinicia x tira do tráfego |
| Trust x permissions policy | Quem assume x o que pode |
| Boundary/SCP x policy | Teto x permissão |
| User Pool x Identity Pool | Login (JWT) x credenciais AWS |
| Secrets Manager x Parameter Store x AppConfig | Rotação x barato x feature flag com rollback |
| ACM x Private CA | Público x interno |
| Guardrail Block x Mask | Recusa x troca por `{EMAIL}` |
| buildspec x appspec | CodeBuild x CodeDeploy |
| Canary x linear | 2 passos x passos iguais |
| Immutable x additional batch | Instâncias novas, rollback rápido x só um lote extra, barato |
| Change set x drift | O que vai mudar x o que mudaram à mão |
| Nested stacks x StackSets | Reuso x várias contas e regiões |
| SAM x CDK | YAML serverless x código (C#) |
| CloudWatch x X-Ray x CloudTrail | Como está x onde demorou x quem fez |
| Annotation x metadata | Filtrável x só informação |
| Metric filter x subscription filter | Log vira métrica x log vai para outro serviço |

---

# 3. 🎯 PALAVRA → RESPOSTA

| Leu isto | Pense nisto |
|---|---|
| Menor esforço operacional | Serverless, recurso nativo |
| Mais seguro | Role, credencial temporária, least privilege |
| Throttling, 429 | Exponential backoff + jitter |
| Lambda lenta por CPU | Mais memória |
| Lambda + muitas conexões no RDS | RDS Proxy |
| Lambda na VPC sem internet | Subnet privada + NAT |
| S3 ou DynamoDB privado na VPC | Gateway endpoint |
| Outros serviços, privado na VPC | Interface endpoint (PrivateLink) |
| Arquivo grande pela API | Presigned URL |
| Processado em dobro | Visibility timeout + idempotência |
| Fila vazia custando caro | Long polling |
| Uma mensagem ruim derruba o lote | `ReportBatchItemFailures` |
| Shard travado | `BisectBatchOnFunctionError` |
| Tarefa longa atrás da API | 202 + fila ou Step Functions |
| Aprovação humana | `.waitForTaskToken` |
| Dois usuários sobrescrevendo | Optimistic locking |
| Hot partition | PK de alta cardinalidade |
| Outra conta | AssumeRole, Allow dos dois lados |
| Dado maior que 4 KB no KMS | Envelope encryption |
| Métrica sem latência na Lambda | EMF |
| Memória da EC2 | CloudWatch agent |
| Instrumentação nova | OpenTelemetry |
| SQL em arquivos no S3 | Athena |
| Prompt injection, PII na IA | Bedrock Guardrails |
| Controlar ferramentas do agente | AgentCore Policy no Gateway |
| Spec-driven, IDE com IA | Kiro |

---

# 4. 🪤 AS 20 PEGADINHAS QUE MAIS DERRUBAM

1. Deny explícito vence tudo.
2. API key não é autenticação.
3. `FilterExpression` não economiza RCU.
4. GSI não tem leitura forte.
5. GSI sem WCU trava a tabela.
6. TTL do DynamoDB não é imediato.
7. Presigned URL morre com a credencial que a assinou.
8. CORS não é permissão.
9. SSE-KMS exige permissão no KMS também.
10. Certificado do CloudFront: us-east-1.
11. DLQ do SQS fica na fila, não na Lambda.
12. Lambda em subnet pública não tem internet.
13. Alias com peso: só 2 versões publicadas.
14. Express não suporta `.waitForTaskToken`.
15. Mudou a API REST? Precisa de deploy no stage.
16. 502 = formato. 504 = timeout.
17. Mais workers que shards não ajuda.
18. Metric filter não lê log antigo.
19. O invocation log do Bedrock guarda a entrada **original**, sem máscara.
20. Instrução no prompt não é controle de segurança.

### ✍️ As minhas pegadinhas

-
-
-
-
-

---

# 5. ⚡ TESTE RELÂMPAGO

Responda em voz alta, em até 15 segundos cada. Depois abra o gabarito.

1. 40 leituras fortes/s de 5 KB. Quantas RCUs?
2. 300 escritas por minuto de 3,2 KB. Quantas WCUs?
3. 500 req/s de 200 ms. Qual a concorrência?
4. 3 MB/s e 7.000 registros/s no Kinesis. Quantos shards?
5. Container não baixa a imagem. Qual role?
6. Container baixou, mas o código não lê o S3. Qual role?
7. Qual serviço dá credenciais AWS a um visitante sem login?
8. Qual hook do CodeDeploy valida o ECS com tráfego de teste?
9. Como obrigar HTTPS em um bucket?
10. Função assíncrona falhou 3 vezes. Para onde mandar, com os detalhes?
11. Ver o que muda na stack antes de aplicar?
12. Primeiro comando do CDK em uma conta nova?
13. Trocar a senha do RDS sozinho a cada 30 dias?
14. Guardar prompts do Bedrock: ligado ou desligado por padrão?
15. Beanstalk: rollback mais rápido sem criar outro ambiente?
16. Ordem por cliente com paralelismo?
17. Quem apagou a tabela?
18. Mostrar só 10% do tráfego novo e depois o resto de uma vez?
19. Resposta de GET repetida numa API REST?
20. Agente quer transferir dinheiro. Qual proteção?

<details><summary>Gabarito</summary>

1. 5→8 KB = 2 × 40 = **80**
2. 5/s × 4 = **20**
3. **100**
4. Maior entre 3 e 7 = **7**
5. **Task execution role**
6. **Task role**
7. **Cognito Identity Pool**
8. **AfterAllowTestTraffic**
9. Bucket policy com **Deny** quando `aws:SecureTransport` é `false`
10. **Destination** de falha
11. **Change set**
12. **`cdk bootstrap`**
13. **Secrets Manager** com rotação
14. **Desligado**
15. **Immutable** (ou traffic splitting, que também encerra as instâncias novas)
16. **SQS FIFO com MessageGroupId = cliente**
17. **CloudTrail**
18. **Canary**
19. **Cache do API Gateway**
20. **Human-in-the-loop** e autorização de ferramentas

</details>

**Acertei:** ____ / 20. Errou alguma? Releia só aquela linha nas seções 1 a 4.

---

# 6. NA HORA DA PROVA

1. **Última frase primeiro**: o que está sendo pedido?
2. Sublinhe a restrição: *LEAST, MOST, cost, secure, without code changes*.
3. Elimine 2. Entre as que sobram, a **restrição** decide.
4. Mais de 2 minutos? **Chute, marque e siga.**
5. "Choose TWO": só pontua com **todas** certas.
6. **Nenhuma em branco**: chute não desconta.
7. Ritmo: questão **20 aos 32 min**, **40 aos 64 min**, **65 aos 104 min**. O resto é para revisar.
8. Só troque a resposta com um motivo concreto.

# 7. CHECKLIST DA VÉSPERA

- [ ] Horário e local (ou link) conferidos, com o **fuso** certo
- [ ] Dois documentos separados
- [ ] Online: teste do sistema feito, mesa vazia, internet estável
- [ ] Presencial: trajeto planejado, chegar com folga
- [ ] Parar de estudar à noite e dormir

**Boa prova!**
