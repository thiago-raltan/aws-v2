# Simulado 08 — IAM e STS

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [08-iam-sts.resposta.md](08-iam-sts.resposta.md).

---

## Questão 1

Uma Lambda na conta A assume uma role da conta B, lê dados de lá e, **com as mesmas credenciais**, tenta gravar em uma tabela da conta A. A gravação falha com `AccessDenied`. Por quê?

- **A.** As permissões das duas roles são somadas, mas o DynamoDB exige MFA
- **B.** Ao assumir a role, ela passou a ter só as permissões da role da conta B
- **C.** A sessão da role assumida expira após a primeira chamada
- **D.** A execution role é apagada quando outra role é assumida

**Minha resposta:** 

---

## Questão 2

Uma SCP da organização permite `s3:*`. Um IAM user da conta, sem nenhuma policy, tenta listar buckets. O que acontece?

- **A.** O acesso é negado, porque a SCP não concede permissão
- **B.** O acesso é permitido só em buckets públicos
- **C.** O acesso é negado, porque SCP não se aplica a IAM users
- **D.** O acesso é permitido, porque a SCP vale para toda a conta

**Minha resposta:** 

---

## Questão 3

A única policy de uma role é `{"Effect": "Deny", "NotAction": "s3:*", "Resource": "*"}`. O que a role pode fazer?

- **A.** Tudo, exceto operações do S3
- **B.** Apenas listar os buckets
- **C.** Nada, pois não existe nenhum Allow
- **D.** Tudo no S3 e nada nos demais serviços

**Minha resposta:** 

---

## Questão 4

Um desenvolvedor tem `lambda:*`, mas recebe erro ao criar uma função com a role `app-exec`: "not authorized to perform iam:PassRole". Qual é a correção com least privilege?

- **A.** Incluir o desenvolvedor na trust policy da role
- **B.** Permitir `iam:PassRole` com `"Resource": "*"`
- **C.** Permitir `sts:AssumeRole` na role `app-exec`
- **D.** Permitir `iam:PassRole` apenas no ARN da role `app-exec`

**Minha resposta:** 

---

## Questão 5

Uma policy permite `ec2:TerminateInstances` só com `aws:MultiFactorAuthPresent` igual a `true`. Um IAM user com MFA ativo usa a CLI com suas access keys e é negado. O que ele deve fazer?

- **A.** Usar credenciais de `GetSessionToken` com o código MFA
- **B.** Ativar um segundo dispositivo MFA no user
- **C.** Gerar novas access keys depois de ativar o MFA
- **D.** Fazer login no console com MFA antes de usar as access keys na CLI

**Minha resposta:** 

---

## Questão 6

Credenciais temporárias de uma role usada por várias aplicações vazaram. É preciso invalidá-las já, sem apagar a role. Qual ação?

- **A.** Retirar a aplicação da trust policy da role
- **B.** Trocar a access key do IAM user administrador
- **C.** Revogar as sessões ativas da role
- **D.** Reduzir a duração máxima da sessão para 1 hora

**Minha resposta:** 

---

## Questão 7

Uma empresa tem dezenas de projetos e quer que cada desenvolvedor acesse apenas recursos do próprio projeto, sem criar uma policy a cada novo projeto. O que usar?

- **A.** Um permissions boundary por desenvolvedor
- **B.** ABAC, com tags no principal e no recurso
- **C.** Uma policy com `"Resource": "*"` e revisão mensal
- **D.** RBAC: uma role e uma policy por projeto

**Minha resposta:** 

---

## Questão 8

Um tópico SNS permite publicação pelo serviço `s3.amazonaws.com`, sem condição. Um auditor alerta que buckets de outras contas poderiam publicar nele. O que adicionar?

- **A.** Criptografia KMS no tópico
- **B.** Uma condição `aws:MultiFactorAuthPresent`
- **C.** Uma condição `sts:ExternalId` na policy do tópico
- **D.** Condições `aws:SourceAccount` e `aws:SourceArn`

**Minha resposta:** 

---

## Questão 9

Uma role tem a policy `dynamodb:*` e `s3:GetObject`. O permissions boundary permite `dynamodb:GetItem`, `s3:*` e `sqs:*`. O que ela pode fazer, na prática?

- **A.** `dynamodb:GetItem` e `s3:GetObject`
- **B.** `dynamodb:*` e `s3:GetObject`
- **C.** `dynamodb:*`, `s3:*` e `sqs:*`
- **D.** `dynamodb:GetItem`, `s3:*` e `sqs:*`

**Minha resposta:** 

---

## Questão 10

Uma aplicação na conta A precisa ler objetos de um bucket da conta B **sem assumir role**. O que é necessário? **(Escolha 2)**

- **A.** `s3:GetObject` para esse bucket na role da conta A
- **B.** O bucket com Block Public Access desativado
- **C.** `iam:PassRole` na conta A
- **D.** Uma trust policy na conta B, confiando na conta A
- **E.** Bucket policy na conta B, permitindo a role da conta A

**Minha resposta:** 

---

**Terminou?** Confira em [08-iam-sts.resposta.md](08-iam-sts.resposta.md).
