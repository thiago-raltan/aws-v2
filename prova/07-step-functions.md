# Simulado 07 — AWS Step Functions

**Nível:** médio a difícil · **Questões:** 8 · **Tempo:** 16 minutos · **Meta:** 7 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [07-step-functions.resposta.md](07-step-functions.resposta.md).

---

## Questão 1

Um estado Task inicia uma task do ECS que dura 20 minutos, mas o workflow passa para o próximo estado imediatamente. Como fazê-lo esperar o término?

- **A.** Trocar o workflow para Express
- **B.** Adicionar um estado Wait de 20 minutos
- **C.** Usar a integração com o sufixo `.sync`
- **D.** Aumentar o `TimeoutSeconds` do estado

**Minha resposta:** 

---

## Questão 2

Um workflow envia um token para um sistema externo com `.waitForTaskToken`. Às vezes o sistema cai sem responder, e a execução fica presa por meses. O que configurar?

- **A.** `TimeoutSeconds` no estado, com um Catch
- **B.** Um estado Parallel com um Wait ao lado
- **C.** Workflow Express, que encerra em 5 minutos
- **D.** `MaxAttempts` maior no Retry do estado

**Minha resposta:** 

---

## Questão 3

Um estado Parallel tem três ramos: e-mail, SMS e nota fiscal. Quando o SMS falha, o estado inteiro falha e os outros ramos são interrompidos. O SMS é opcional. O que fazer?

- **A.** Colocar um Catch no estado Parallel
- **B.** Aumentar o `MaxConcurrency` do Parallel
- **C.** Colocar um Catch dentro do ramo do SMS
- **D.** Trocar o Parallel por um Map

**Minha resposta:** 

---

## Questão 4

Um estado Map processa 5.000 itens chamando uma API de parceiro que aceita só 10 chamadas simultâneas. Como respeitar o limite?

- **A.** Usar Retry com `BackoffRate` de 10
- **B.** Definir `MaxConcurrency` como 10 no Map
- **C.** Colocar um estado Wait de 10 s antes do Map
- **D.** Dividir a lista em 10 estados Parallel

**Minha resposta:** 

---

## Questão 5

Uma Lambda devolve um relatório de 2 MB para o próximo estado, e a execução falha com `States.DataLimitExceeded`. Qual é a correção?

- **A.** Gravar o relatório no S3 e passar só a chave entre os estados
- **B.** Usar `ResultPath: null` e ler o resultado no próximo estado
- **C.** Trocar o workflow para Express
- **D.** Aumentar a memória da Lambda para 10 GB

**Minha resposta:** 

---

## Questão 6

Um estado tem dois blocos Retry: o primeiro com `States.ALL` e o segundo com `PagamentoIndisponivel`, com mais tentativas. O que está errado?

- **A.** Erros próprios não podem ser citados em Retry
- **B.** `States.ALL` precisa ficar no último bloco
- **C.** Um estado só pode ter um bloco Retry
- **D.** `States.ALL` só pode ser usado em Catch

**Minha resposta:** 

---

## Questão 7

Um sistema de IoT processa 50.000 eventos por segundo, cada um com um fluxo de 20 segundos, em etapas idempotentes. Qual opção é a mais econômica?

- **A.** Workflow Express síncrono para cada evento
- **B.** Workflow Standard com Retry
- **C.** Workflow Standard com `.waitForTaskToken`
- **D.** Workflow Express assíncrono

**Minha resposta:** 

---

## Questão 8

Um workflow usa uma Lambda só para gravar um item no DynamoDB e outra só para dormir 10 minutos. Como reduzir custo e código? **(Escolha 2)**

- **A.** Usar a integração direta do Step Functions com o DynamoDB
- **B.** Trocar o estado Task por um estado Pass na gravação
- **C.** Substituir a Lambda que dorme por um estado Wait
- **D.** Aumentar a memória das duas funções
- **E.** Juntar as duas tarefas em uma única Lambda

**Minha resposta:** 

---

**Terminou?** Confira em [07-step-functions.resposta.md](07-step-functions.resposta.md).
