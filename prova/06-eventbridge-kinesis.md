# Simulado 06 — EventBridge, Kinesis e Firehose

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [06-eventbridge-kinesis.resposta.md](06-eventbridge-kinesis.resposta.md).

---

## Questão 1

Uma regra do EventBridge tem o padrão `{"detail": {"total": ["1500"]}}`. O evento traz `"total": 1500`, mas a regra não dispara. Por quê?

- **A.** O padrão compara texto com número, e os tipos são diferentes
- **B.** O valor do padrão não pode ficar dentro de uma lista
- **C.** O evento precisa ser enviado ao bus `default`
- **D.** Regras não conseguem filtrar campos dentro de `detail`

**Minha resposta:** 

---

## Questão 2

Uma regra criada por CloudFormation casa com os eventos, mas a Lambda de destino não é invocada, e a métrica `FailedInvocations` sobe. A mesma regra feita no console funciona. O que falta no template?

- **A.** Uma permissão `events:PutEvents` na execution role da função
- **B.** Uma DLQ associada à regra
- **C.** Um event source mapping entre a regra e a função
- **D.** Uma permissão para o EventBridge invocar a função

**Minha resposta:** 

---

## Questão 3

Uma tarefa deve rodar todo dia às 8h no horário de Nova York, inclusive nas mudanças do horário de verão. Qual é a solução mais simples?

- **A.** Fila SQS com atraso recalculado todo dia
- **B.** Duas regras, ativadas e desativadas à mão em cada mudança
- **C.** Regra agendada do EventBridge com cron às 13h UTC
- **D.** EventBridge Scheduler com o fuso `America/New_York`

**Minha resposta:** 

---

## Questão 4

Mensagens de uma fila SQS devem ser filtradas e iniciar um Step Functions, sem escrever código de integração. O que usar?

- **A.** Uma Lambda acionada pela fila, que inicia o workflow
- **B.** Uma regra do EventBridge com a fila como origem
- **C.** EventBridge Pipes entre a fila e o workflow
- **D.** EventBridge Scheduler lendo a fila a cada minuto

**Minha resposta:** 

---

## Questão 5

Um stream com 10 shards recebe 4 MB/s no total, bem abaixo do limite, mas há `ProvisionedThroughputExceededException`. A partition key é o país do usuário. Qual é a melhor correção?

- **A.** Ativar enhanced fan-out
- **B.** Usar o ID do usuário como partition key
- **C.** Aumentar a retenção para 7 dias
- **D.** Dobrar o número de shards do stream

**Minha resposta:** 

---

## Questão 6

Um stream recebe 5 MB/s em 8.000 registros/s. Quatro aplicações leem todos os dados com enhanced fan-out. Quantos shards, no mínimo?

- **A.** 10
- **B.** 13
- **C.** 8
- **D.** 5

**Minha resposta:** 

---

## Questão 7

Duas aplicações KCL diferentes, "fraude" e "relatório", leem o mesmo stream. Cada uma recebe só parte dos registros. Qual é a causa?

- **A.** As duas usam o mesmo nome de aplicação na KCL
- **B.** A retenção de 24 h apagou parte dos registros
- **C.** O stream entrega cada registro a um único consumidor
- **D.** É obrigatório usar enhanced fan-out com duas aplicações

**Minha resposta:** 

---

## Questão 8

A métrica `IteratorAge` de uma Lambda que lê o Kinesis chegou a 20 horas, e a retenção é de 24 horas. Quais ações tomar agora? **(Escolha 2)**

- **A.** Aumentar o `ParallelizationFactor` do event source mapping
- **B.** Reduzir o número de shards com merge
- **C.** Mudar a posição inicial para `LATEST`
- **D.** Configurar uma DLQ na função para invocações assíncronas
- **E.** Aumentar a retenção do stream

**Minha resposta:** 

---

## Questão 9

Uma empresa precisa detectar fraude em menos de 1 segundo e também arquivar todos os eventos no S3, com o mínimo de código. Qual desenho atende?

- **A.** SQS standard lida pela Lambda e pelo Firehose
- **B.** Data Streams lido por uma Lambda e por um Firehose ligado ao S3
- **C.** Firehose entregando no S3, com uma Lambda acionada pelo S3
- **D.** Data Streams com a Lambda de fraude gravando um arquivo por evento

**Minha resposta:** 

---

## Questão 10

Eventos da conta A devem chegar ao event bus da conta B. O que é necessário? **(Escolha 2)**

- **A.** Um archive na conta A apontando para a conta B
- **B.** Um VPC peering entre as duas contas
- **C.** Uma regra na conta A com o bus da conta B como destino
- **D.** Um schema registry compartilhado entre as contas
- **E.** Uma resource policy no bus da conta B, permitindo a conta A

**Minha resposta:** 

---

**Terminou?** Confira em [06-eventbridge-kinesis.resposta.md](06-eventbridge-kinesis.resposta.md).
