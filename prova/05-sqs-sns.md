# Simulado 05 — Amazon SQS e SNS

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [05-sqs-sns.resposta.md](05-sqs-sns.resposta.md).

---

## Questão 1

Uma fila FIFO usa content-based deduplication. Um cliente faz dois pedidos **legítimos** e idênticos em 2 minutos, e o segundo some. O que fazer?

- **A.** Reduzir a janela de deduplicação para 30 segundos
- **B.** Enviar um `MessageDeduplicationId` único por pedido
- **C.** Usar um `MessageGroupId` diferente para cada pedido
- **D.** Aumentar a retenção da fila

**Minha resposta:** 

---

## Questão 2

Um consumidor leva 50 s para processar, e o visibility timeout é de 30 s. No fim, ele chama `DeleteMessage` e não recebe erro, mas a mensagem é processada outra vez. Qual é a correção?

- **A.** Ativar long polling de 20 s na fila
- **B.** Chamar `DeleteMessage` duas vezes seguidas
- **C.** Apagar a mensagem logo após recebê-la, antes de começar a processar
- **D.** Aumentar o visibility timeout acima do tempo de processamento

**Minha resposta:** 

---

## Questão 3

Uma Lambda lê uma fila FIFO em lotes de 10, com `ReportBatchItemFailures`. A mensagem 4 falha, e o código segue processando da 5 à 10. O que está errado?

- **A.** Deve processar o lote todo e devolver apenas a mensagem 4 como falha
- **B.** Deve lançar exceção para o lote inteiro voltar
- **C.** Deve parar na 4 e devolver da 4 à 10 como falhas
- **D.** Deve apagar a mensagem 4 para liberar o grupo

**Minha resposta:** 

---

## Questão 4

Um tópico SNS envia para uma fila SQS. O consumidor espera o JSON do pedido, mas encontra um objeto com os campos `Type`, `MessageId`, `TopicArn` e `Message`. Qual é a correção mais simples?

- **A.** Trocar a fila standard por FIFO
- **B.** Ativar raw message delivery na fila SQS
- **C.** Ativar a filter policy na assinatura
- **D.** Ativar raw message delivery na assinatura

**Minha resposta:** 

---

## Questão 5

Uma assinatura SNS tem a filter policy `{"tipo": ["cancelado"]}`, com a configuração padrão. O publicador envia `{"tipo": "cancelado"}` no corpo, e nada é entregue. Por quê?

- **A.** Por padrão, o filtro olha só os atributos
- **B.** O valor do filtro não pode ser uma lista
- **C.** A filter policy só funciona em tópicos FIFO
- **D.** A fila precisa de uma DLQ para o filtro funcionar

**Minha resposta:** 

---

## Questão 6

Cada mensagem de uma fila standard deve ficar disponível após um tempo próprio, entre 1 e 10 minutos, definido no envio. O que usar?

- **A.** Long polling com 10 minutos de espera
- **B.** `DelaySeconds` em cada mensagem (message timer)
- **C.** Visibility timeout diferente em cada mensagem no envio
- **D.** Delay queue com 10 minutos

**Minha resposta:** 

---

## Questão 7

O contrato exige que todo pedido seja processado em até 5 minutos após entrar na fila. Qual métrica deve ter um alarme?

- **A.** `ApproximateAgeOfOldestMessage`
- **B.** `ApproximateNumberOfMessagesVisible`
- **C.** `NumberOfMessagesSent`
- **D.** `NumberOfEmptyReceives`

**Minha resposta:** 

---

## Questão 8

Um fluxo precisa de fan-out com ordem garantida por cliente, e cada assinante é uma Lambda. Qual desenho funciona?

- **A.** SNS FIFO → uma fila SQS FIFO por assinante → Lambda
- **B.** Uma única SQS FIFO lida por todas as Lambdas
- **C.** SNS FIFO → Lambda diretamente
- **D.** SNS standard → SQS FIFO → Lambda

**Minha resposta:** 

---

## Questão 9

Uma Lambda na conta B precisa enviar mensagens para uma fila na conta A, sem assumir role. O que configurar? **(Escolha 2)**

- **A.** Uma resource-based policy na Lambda da conta B
- **B.** Queue policy na conta A, permitindo a role da conta B
- **C.** Uma DLQ na conta B
- **D.** `sqs:SendMessage` na execution role da conta B
- **E.** Uma access key da conta A em variável de ambiente

**Minha resposta:** 

---

## Questão 10

Uma fila standard tem retenção de 10 dias e uma DLQ com retenção de 4 dias. Uma mensagem falha por 6 dias e vai para a DLQ, mas some logo em seguida. Qual é a explicação?

- **A.** A DLQ de fila standard deve ser FIFO
- **B.** O redrive automático devolveu a mensagem à fila de origem para nova tentativa
- **C.** A mensagem já tinha mais de 4 dias desde o envio original
- **D.** A DLQ apaga as mensagens na primeira leitura

**Minha resposta:** 

---

**Terminou?** Confira em [05-sqs-sns.resposta.md](05-sqs-sns.resposta.md).
