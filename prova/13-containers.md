# Simulado 13 — ECR, ECS, Fargate e EKS

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [13-containers.resposta.md](13-containers.resposta.md).

---

## Questão 1

Uma task definition injeta uma senha do Secrets Manager pela seção `secrets`. A task não inicia e cita falta de permissão para ler o segredo. A task role tem `secretsmanager:GetSecretValue`. O que corrigir?

- **A.** Dar a permissão à role da instância EC2
- **B.** Dar `kms:*` à task role
- **C.** Mover a senha para a seção `environment`
- **D.** Dar a permissão à task execution role

**Minha resposta:** 

---

## Questão 2

Uma task Fargate em subnet privada, sem NAT, não consegue baixar a imagem do ECR. A execution role está correta. O que criar? **(Escolha 2)**

- **A.** Gateway endpoint para o S3
- **B.** Um internet gateway ligado à subnet privada
- **C.** Gateway endpoint para o ECR
- **D.** Um VPC link entre o ECS e o ECR
- **E.** Interface endpoints para `ecr.api` e `ecr.dkr`

**Minha resposta:** 

---

## Questão 3

Uma aplicação leva 90 segundos para iniciar. O ECS inicia a task, e o load balancer a marca como não saudável aos 60 segundos. O ECS a encerra e recomeça, sem parar. Qual é a correção mais direta?

- **A.** Ativar o deployment circuit breaker
- **B.** Configurar o health check grace period do service
- **C.** Aumentar o número desejado de tasks
- **D.** Remover o health check do target group

**Minha resposta:** 

---

## Questão 4

Um service tem 4 tasks, `minimumHealthyPercent = 100` e `maximumPercent = 100`. Os deploys rolling nunca avançam. Por quê?

- **A.** O `maximumPercent` precisa ser menor que o `minimumHealthyPercent`
- **B.** O rolling update só funciona em tasks EC2
- **C.** O ECS não tem folga para parar nem criar tasks
- **D.** O rolling update exige um número ímpar de tasks

**Minha resposta:** 

---

## Questão 5

A task definition usa a imagem `api:latest`. A equipe enviou uma nova imagem com a mesma tag, mas as tasks em execução continuam com o código antigo. Qual é a melhor prática?

- **A.** Usar uma tag única por versão na task definition
- **B.** Esperar o ECS detectar a mudança da tag
- **C.** Reiniciar o cluster a cada push
- **D.** Forçar um novo deployment do service a cada push de `latest`

**Minha resposta:** 

---

## Questão 6

Em um cluster ECS com instâncias EC2 e rede `bridge`, a equipe quer várias cópias da mesma task web em cada instância, atrás de um ALB. Elas brigam pela porta 80. O que configurar?

- **A.** `hostPort` igual a 0, para usar portas dinâmicas
- **B.** `containerPort` diferente em cada cópia
- **C.** Um ALB para cada task
- **D.** `hostPort` igual a 80 com placement `binpack`

**Minha resposta:** 

---

## Questão 7

A conta B precisa baixar imagens de um repositório ECR da conta A. O que é necessário? **(Escolha 2)**

- **A.** Uma lifecycle policy na conta A
- **B.** Uma repository policy na conta A, permitindo a conta B
- **C.** Tag immutability na conta B
- **D.** Tornar o repositório público
- **E.** Permissões do ECR na role da conta B, incluindo `ecr:GetAuthorizationToken`

**Minha resposta:** 

---

## Questão 8

No EKS, o liveness probe de uma API consulta o banco de dados. O banco ficou lento por 2 minutos, e todos os pods reiniciaram sem parar, piorando a queda. O que mudar?

- **A.** Trocar o readiness pelo liveness em todas as checagens
- **B.** Aumentar o número de réplicas
- **C.** Remover os dois probes
- **D.** Mover a checagem do banco para o readiness

**Minha resposta:** 

---

## Questão 9

O time de segurança quer ser avisado quando surgir uma **nova** vulnerabilidade em uma biblioteca NuGet de uma imagem enviada há meses. O que usar no ECR?

- **A.** Basic scanning no push
- **B.** Tag immutability com lifecycle policy
- **C.** Enhanced scanning com varredura contínua
- **D.** Basic scanning manual toda semana

**Minha resposta:** 

---

## Questão 10

Dois containers da **mesma** task no Fargate, uma API e um coletor de logs, precisam se comunicar. Qual é a forma mais simples?

- **A.** Usar o IP público da task
- **B.** Usar `localhost` com a porta do outro container
- **C.** Criar um ALB interno entre os dois
- **D.** Usar o parâmetro `links` da task definition

**Minha resposta:** 

---

**Terminou?** Confira em [13-containers.resposta.md](13-containers.resposta.md).
