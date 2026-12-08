# Respostas 04 — Amazon API Gateway

Abra só depois de responder o [04-api-gateway.md](04-api-gateway.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | A | B | C | A | D | B | D | C | D e E | A e B |

### 1. Resposta: A

- ✅ **A.** A recusa nasce no API Gateway, antes da Lambda. Os headers precisam ser colocados ali.
- ❌ **B.** A Lambda da rota nem chega a rodar.
- ❌ **C.** O preflight não leva credenciais. Exigir autenticação o quebraria.
- ❌ **D.** O navegador avalia a resposta da API.

> 🪤 **Onde o povo erra:** Corrigir sempre na Lambda. Pergunte **quem gerou a resposta**: a função ou o próprio gateway?

### 2. Resposta: B

- ❌ **A.** O alias não aponta para lá, e a falha é de permissão.
- ✅ **B.** Cada alias tem a própria resource-based policy.
- ❌ **C.** A chave controla uso, não a invocação da função.
- ❌ **D.** Essa role diz o que a função acessa, não quem a chama.

> 🪤 **Onde o povo erra:** No console, a permissão da integração comum é criada sozinha. Com **stage variable**, você precisa criá-la à mão.

### 3. Resposta: C

- ❌ **A.** O token pode ser reutilizado até expirar.
- ❌ **B.** O mesmo authorizer atende várias rotas.
- ✅ **C.** O cache é por token. Devolva uma policy que cubra todas as rotas permitidas, ou desligue o cache.
- ❌ **D.** Excesso de uso daria 429.

> 🪤 **Onde o povo erra:** O erro só aparece na **segunda** rota, então parece aleatório. Em authorizer com cache, desconfie do `methodArn`.

### 4. Resposta: A

- ✅ **A.** Cada usuário passa a ter a própria entrada.
- ❌ **B.** Não separa as respostas por usuário.
- ❌ **C.** Protege em repouso, mas a entrada errada ainda é entregue.
- ❌ **D.** O vazamento continua, por menos tempo.

> 🪤 **Onde o povo erra:** Tratar como problema de autenticação. O usuário está autenticado. O que falta é a identidade na **cache key**.

### 5. Resposta: D

- ❌ **A.** Cache não serve para operações de escrita.
- ❌ **B.** O limite da HTTP API é de 30 s.
- ❌ **C.** Quem desiste é o API Gateway. A função já continua rodando.
- ✅ **D.** O cliente não espera, e uma repetição não cobra de novo.

> 🪤 **Onde o povo erra:** Achar que o 504 **interrompe** a Lambda. Ela continua até o fim, e por isso o retry duplica.

### 6. Resposta: B

- ❌ **A.** Serve para comunicação nos dois sentidos, não para quotas.
- ✅ **B.** A quota por cliente só existe na REST API.
- ❌ **C.** Limita a rota para todos, sem quota mensal por cliente.
- ❌ **D.** A HTTP API não tem esses recursos.

> 🪤 **Onde o povo erra:** Ver "mais barata" e marcar HTTP API. O requisito **elimina** primeiro. O custo só desempata o que sobrou.

### 7. Resposta: D

- ❌ **A.** O retorno seria 429.
- ❌ **B.** API key e JWT são mecanismos independentes.
- ❌ **C.** O padrão é o header `x-api-key`.
- ✅ **D.** Sem essa ligação, a chave não é aceita.

> 🪤 **Onde o povo erra:** Criar a chave e parar aí. A corrente é **chave → usage plan → stage**.

### 8. Resposta: C

- ❌ **A.** Também limita os endpoints que precisam de capacidade.
- ❌ **B.** O endpoint pode continuar consumindo tudo.
- ✅ **C.** Limita só o endpoint problemático.
- ❌ **D.** Protege a concorrência da Lambda, não o limite do API Gateway.

> 🪤 **Onde o povo erra:** Confundir o throttling do **API Gateway** com o da **Lambda**. Os dois dão 429, mas são limites diferentes.

### 9. Resposta: D e E

- ❌ **A.** Usage plan se aplica a clientes da API.
- ❌ **B.** Fila não tem execution role.
- ❌ **C.** Na REST API, o proxy `AWS_PROXY` é para Lambda.
- ✅ **D.** O gateway chama o SQS em seu nome.
- ✅ **E.** Converte o JSON do cliente no formato da API do SQS.

> 🪤 **Onde o povo erra:** Esquecer que o gateway também precisa de uma **role** quando chama um serviço AWS.

### 10. Resposta: A e B

- ✅ **A.** Sem a resource policy, uma API privada recusa as chamadas.
- ✅ **B.** É a porta de entrada da API dentro da VPC.
- ❌ **C.** O VPC link leva o API Gateway **até** recursos na VPC. É o sentido contrário.
- ❌ **D.** Gateway endpoint só existe para S3 e DynamoDB.
- ❌ **E.** A HTTP API não tem endpoint privado.

> 🪤 **Onde o povo erra:** Confundir **VPC link** (saída, do gateway para a VPC) com **endpoint privado** (entrada, da VPC para o gateway).

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| 502 | 504 | Resposta malformada × demorou demais |
| 401 / 403 | 429 | Identidade ou permissão × excesso de chamadas |
| VPC link | API privada | Gateway chega na VPC × VPC chega no gateway |
| API key | Authorizer | Mede e limita × autentica |
| REST API | HTTP API | Completa × barata e simples |
| CORS na Lambda | CORS em gateway responses | Resposta da função × resposta do próprio gateway |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 10 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 8?** Releia o tema em [dia-3.md](../dias/dia-3.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html>
- <https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-use-lambda-authorizer.html>
- <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html>
- <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html>
