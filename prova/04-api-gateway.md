# Simulado 04 — Amazon API Gateway

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [04-api-gateway.resposta.md](04-api-gateway.resposta.md).

---

## Questão 1

Uma REST API com Lambda proxy tem CORS funcionando nas respostas 200. Quando o authorizer recusa o token, o navegador mostra erro de CORS em vez do 401. Onde corrigir?

- **A.** Nos headers de CORS das gateway responses da API
- **B.** Nos headers devolvidos pela Lambda da rota
- **C.** No método OPTIONS, que precisa exigir autenticação
- **D.** Na configuração de CORS do bucket do site

**Minha resposta:** 

---

## Questão 2

Um stage usa `${stageVariables.alias}` para escolher o alias da Lambda. Em `dev` funciona. No novo stage `prod`, a API devolve 500 e o log cita "Invalid permissions on Lambda function". O que falta?

- **A.** Publicar a função novamente em `$LATEST`
- **B.** Permitir que o API Gateway invoque o alias `prod`
- **C.** Criar uma API key para o stage `prod`
- **D.** Dar `lambda:InvokeFunction` à execution role da função

**Minha resposta:** 

---

## Questão 3

Um Lambda authorizer do tipo TOKEN devolve uma policy que permite apenas o `methodArn` recebido. Com cache ligado, o usuário acessa `GET /pedidos`, mas recebe 403 em `GET /clientes` logo depois. Por quê?

- **A.** O token só pode ser usado uma vez por TTL
- **B.** É preciso criar um authorizer separado para cada rota protegida da API
- **C.** A policy da primeira rota estava em cache e foi reutilizada
- **D.** O usage plan bloqueou a segunda chamada

**Minha resposta:** 

---

## Questão 4

Após ativar o cache em `GET /meus-dados`, um usuário viu os dados de outro. A identidade vem do header `Authorization`. Qual é a correção que mantém o cache?

- **A.** Incluir o header `Authorization` na chave do cache
- **B.** Exigir API key em cada chamada
- **C.** Criptografar os dados do cache
- **D.** Reduzir o TTL do cache para 60 segundos

**Minha resposta:** 

---

## Questão 5

Um pagamento demora 35 s. O cliente recebe 504 aos 29 s e tenta de novo, gerando cobranças duplicadas. O que resolve a causa com a melhor arquitetura?

- **A.** Ativar o cache da API para o POST
- **B.** Migrar para HTTP API, que espera 60 s
- **C.** Aumentar o timeout da Lambda para 60 s, acima do tempo do pagamento
- **D.** Enfileirar, responder 202 e usar chave de idempotência

**Minha resposta:** 

---

## Questão 6

Uma startup quer a API mais barata possível, mas precisa vender planos com quota mensal por cliente, usando recursos nativos do API Gateway. Qual escolher?

- **A.** WebSocket API, com rotas por plano
- **B.** REST API, com usage plans e API keys
- **C.** HTTP API, com JWT authorizer e throttling por rota
- **D.** HTTP API, com usage plans e API keys

**Minha resposta:** 

---

## Questão 7

Um cliente novo recebeu uma API key, mas toda chamada com `x-api-key` volta 403. O método exige API key e a API foi publicada. Qual é a causa mais provável?

- **A.** O cliente passou do limite de requisições do plano
- **B.** A chave precisa ser trocada por um token JWT
- **C.** A chave precisa ser enviada no corpo da requisição
- **D.** A chave não está em um usage plan desse stage

**Minha resposta:** 

---

## Questão 8

O endpoint `/relatorios` consome quase todo o limite de requisições da conta e derruba os outros endpoints da mesma API. Qual é a ação mais direta?

- **A.** Configurar throttling igual para todo o stage
- **B.** Pedir aumento do limite da conta
- **C.** Configurar throttling no método `/relatorios` do stage
- **D.** Ativar reserved concurrency na Lambda dos outros endpoints

**Minha resposta:** 

---

## Questão 9

Uma REST API deve receber JSON e gravar direto em uma fila SQS, sem Lambda. O que é necessário? **(Escolha 2)**

- **A.** Um usage plan associado à fila
- **B.** Uma execution role anexada à fila SQS
- **C.** Uma integração do tipo `AWS_PROXY` com a fila
- **D.** Uma role que o API Gateway assuma, com `sqs:SendMessage`
- **E.** Uma mapping template que monte a requisição esperada pelo SQS

**Minha resposta:** 

---

## Questão 10

Uma API interna deve ser acessível somente de dentro de uma VPC, sem passar pela internet. O que configurar? **(Escolha 2)**

- **A.** Endpoint privado na REST API, com resource policy liberando o VPC endpoint
- **B.** Um interface VPC endpoint para `execute-api`
- **C.** Um VPC link apontando para a API
- **D.** Um gateway VPC endpoint para o API Gateway
- **E.** Uma HTTP API com JWT authorizer

**Minha resposta:** 

---

**Terminou?** Confira em [04-api-gateway.resposta.md](04-api-gateway.resposta.md).
