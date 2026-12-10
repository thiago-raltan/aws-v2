# Placar dos simulados por serviço

São **16 simulados** e **156 questões** de nível médio a difícil, só com o que mais derruba na prova. As questões são inéditas, escritas para este guia. Não são questões reais da AWS.

## Quando fazer

- Faça os simulados de um dia **na manhã seguinte**, antes do conteúdo novo. Lembrar depois de dormir fixa mais.
- Sem tempo para todos? Faça os marcados com ⭐ e deixe os outros para os dias de revisão (Dias 8 e 10), se sobrar fôlego.
- Não substituem o simulado geral do [Dia 6](../dias/dia-6.md), que treina ritmo e mistura de temas.

## Meus resultados

| | Simulado | Conteúdo do dia | Tempo | Meta | 1ª vez | 2ª vez |
|---|---|---|---|---|---|---|
| ⭐ | [AWS Lambda](01-lambda.md) | 1 | 24 min | 10/12 | | |
| ⭐ | [Amazon DynamoDB](02-dynamodb.md) | 2 | 24 min | 10/12 | | |
|  | [Amazon S3 e CloudFront](03-s3-cloudfront.md) | 2 | 20 min | 8/10 | | |
| ⭐ | [Amazon API Gateway](04-api-gateway.md) | 3 | 20 min | 8/10 | | |
| ⭐ | [Amazon SQS e SNS](05-sqs-sns.md) | 3 | 20 min | 8/10 | | |
|  | [EventBridge, Kinesis e Firehose](06-eventbridge-kinesis.md) | 3 | 20 min | 8/10 | | |
|  | [AWS Step Functions](07-step-functions.md) | 1 | 16 min | 7/8 | | |
| ⭐ | [IAM e STS](08-iam-sts.md) | 4 | 20 min | 8/10 | | |
|  | [Amazon Cognito](09-cognito.md) | 4 | 16 min | 7/8 | | |
| ⭐ | [KMS, Secrets Manager, Parameter Store, AppConfig e ACM](10-kms-segredos.md) | 4 | 20 min | 8/10 | | |
| ⭐ | [CodeBuild, CodeDeploy, CodePipeline e Beanstalk](11-cicd.md) | 5 | 20 min | 8/10 | | |
|  | [CloudFormation, SAM e CDK](12-cloudformation-sam-cdk.md) | 5 | 20 min | 8/10 | | |
|  | [ECR, ECS, Fargate e EKS](13-containers.md) | 3 | 20 min | 8/10 | | |
| ⭐ | [CloudWatch, X-Ray e CloudTrail](14-cloudwatch-xray-cloudtrail.md) | 5 | 20 min | 8/10 | | |
|  | [ElastiCache, RDS e Aurora](15-elasticache-rds.md) | 2 | 16 min | 7/8 | | |
|  | [Bedrock, Guardrails e agentes](16-ia-bedrock.md) | 4 | 16 min | 7/8 | | |

## Como ler o resultado

| Resultado | O que fazer |
|---|---|
| Bateu a meta | Siga em frente. Releia só a tabela "O que mais confunde" |
| Errou 3 ou 4 | Releia as seções desses temas e refaça as erradas no dia seguinte |
| Errou 5 ou mais | Releia o tema inteiro antes de avançar |

A meta de cerca de 80% é uma margem de segurança minha, não um critério da AWS.

## Os 8 reflexos que mais salvam pontos

1. **Timeout** é rede. **AccessDenied** é permissão.
2. Entre contas: permissão no **recurso** e na **identidade**, ou assumir uma role.
3. Quem tem o **timeout menor** na corrente manda: API Gateway 29 s, trigger do Cognito 5 s.
4. "Funciona no console, falha no template": uma **permissão** que o console criou sozinho.
5. Processado em dobro: **visibility timeout** e **idempotência**.
6. Capacidade sobrando e throttling: **chave ruim** (hot partition ou hot shard).
7. Duas alternativas funcionam: decida pela **restrição** (custo, esforço, segurança).
8. Detectar não é impedir: alarme e log **avisam**, policy **bloqueia**.
