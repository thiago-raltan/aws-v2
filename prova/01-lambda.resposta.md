# Respostas 01 — AWS Lambda

Abra só depois de responder o [01-lambda.md](01-lambda.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | C | B | C | A | D | A | A | B e D | B e C | D | B | B |

### 1. Resposta: C

- ❌ **A.** A DLQ só guarda. Ela não reprocessa nada sozinha.
- ❌ **B.** O S3 entrega o evento à Lambda e recebe 202. Quem cuida das tentativas depois disso é a Lambda.
- ✅ **C.** Em invocação assíncrona, o throttling devolve o evento à fila interna, com espera crescente, até a idade máxima (6 h por padrão).
- ❌ **D.** O limite de 2 retentativas vale para erro da função, não para throttling.

> 🪤 **Onde o povo erra:** Aplicar a regra das "2 retentativas" a tudo. Ela vale para **erro do código**. Para **throttling** no assíncrono, o que manda é a idade máxima do evento.

### 2. Resposta: B

- ❌ **A.** Os ambientes prontos não estão sendo usados. Ter mais deles não muda nada.
- ✅ **B.** O ARN sem sufixo usa `$LATEST`, que não tem provisioned concurrency.
- ❌ **C.** Reserva capacidade, mas não aquece e não muda o destino da chamada.
- ❌ **D.** Não é permitido. Só em versão publicada ou alias.

> 🪤 **Onde o povo erra:** O recurso está certo, mas a chamada não passa por ele. Sempre confira **qual ARN** está sendo chamado.

### 3. Resposta: C

- ❌ **A.** Novos ambientes da versão 5 também nascem com o valor antigo.
- ❌ **B.** Versões publicadas não podem ser editadas.
- ✅ **C.** A versão 5 é imutável, com código e configuração. A mudança foi só em `$LATEST`.
- ❌ **D.** Isso derruba a função e não muda a configuração da versão.

> 🪤 **Onde o povo erra:** Achar que "imutável" vale só para o código. Memória, timeout e **variáveis de ambiente** também ficam congelados.

### 4. Resposta: A

- ✅ **A.** O event source mapping para de buscar mensagens além do que a função aguenta, sem gerar throttling.
- ❌ **B.** A DLQ da função não se aplica a SQS e não evita o throttling.
- ❌ **C.** Aquece ambientes, mas não limita a função a 40.
- ❌ **D.** Só adia o problema. As mensagens continuam sendo recebidas e recusadas.

> 🪤 **Onde o povo erra:** Os dois limitam, mas em lugares diferentes. Com **reserved**, a mensagem é recebida, sofre throttling e gasta uma tentativa. Com **maximum concurrency**, ela nem é retirada da fila.

### 5. Resposta: D

- ❌ **A.** No modelo padrão, cada ambiente atende uma invocação por vez.
- ❌ **B.** O `/tmp` é de cada ambiente, e a lista está na memória.
- ❌ **C.** Um retry repetiria o mesmo relatório, não misturaria outros.
- ✅ **D.** Tudo que fica fora do handler sobrevive entre invocações do mesmo ambiente.

> 🪤 **Onde o povo erra:** A dica "inicialize fora do handler" vale para **clientes e conexões**, nunca para **dados da requisição**.

### 6. Resposta: A

- ✅ **A.** 1 × 10 = 10 GB-s contra 2 × 4 = 8 GB-s.
- ❌ **B.** Ignora que o tempo caiu mais que pela metade.
- ❌ **C.** A duração também entra na conta.
- ❌ **D.** O preço depende de memória × tempo, não do trabalho feito.

> 🪤 **Onde o povo erra:** Olhar só a memória. Custo = **memória × duração**. Mais memória pode ser mais rápido **e** mais barato.

### 7. Resposta: A

- ✅ **A.** O status 200 diz que a invocação ocorreu. O erro do código vem em `FunctionError`, com os detalhes no payload.
- ❌ **B.** Destinations são para invocação assíncrona.
- ❌ **C.** No assíncrono, o chamador só recebe 202 e nunca vê o resultado.
- ❌ **D.** Esse erro é de throttling, não de exceção no código.

> 🪤 **Onde o povo erra:** Confundir **erro de invocação** (4xx/5xx da API) com **erro da função** (200 com `FunctionError`).

### 8. Resposta: B e D

- ❌ **A.** A função não recebe IP público, então continuaria sem saída.
- ✅ **B.** Sem essa regra, a conexão continua bloqueada.
- ❌ **C.** O enunciado diz que a role está correta, e o sintoma é timeout, não `AccessDenied`.
- ✅ **D.** Dá um caminho privado até o serviço.
- ❌ **E.** Gateway endpoint só existe para S3 e DynamoDB.

> 🪤 **Onde o povo erra:** **Timeout = rede. AccessDenied = permissão.** Mexer no IAM para resolver timeout é erro clássico.

### 9. Resposta: B e C

- ❌ **A.** Guarda mais versões e não interrompe o ciclo.
- ✅ **B.** A gravação do resultado deixa de gerar evento.
- ✅ **C.** O bucket de saída não aciona a função.
- ❌ **D.** As execuções têm sucesso. Não são retries.
- ❌ **E.** O ciclo continua, só que mais rápido.

> 🪤 **Onde o povo erra:** Procurar erro onde não há. A função funciona, e é justamente o **sucesso** que gera o próximo evento.

### 10. Resposta: D

- ❌ **A.** Acima de 512 MB ele deixa de ser suportado.
- ❌ **B.** É o contrário: os dois não funcionam juntos.
- ❌ **C.** Também suporta Python e .NET.
- ✅ **D.** O snapshot é criado na publicação. Vale também para aliases que apontam para a versão.

> 🪤 **Onde o povo erra:** Decorar que SnapStart é "coisa de Java". Isso era verdade no lançamento e ainda aparece em material antigo.

### 11. Resposta: B

- ❌ **A.** Não existe esse limite por função.
- ✅ **B.** Com 1.000 no total, dá para reservar no máximo 900.
- ❌ **C.** A VPC não tem relação com a reserva.
- ❌ **D.** São recursos independentes.

> 🪤 **Onde o povo erra:** Tratar os 1.000 como totalmente reserváveis. Decore o par **1.000 no total, 900 reserváveis**.

### 12. Resposta: B

- ❌ **A.** Evita duplicidade, mas uma falha só seria tentada de novo muitas horas depois.
- ✅ **B.** A recomendação é de 6 vezes o timeout da função: 6 × 2 = 12.
- ❌ **C.** O dobro não dá margem para as tentativas em caso de throttling.
- ❌ **D.** É a configuração atual, que causa o problema.

> 🪤 **Onde o povo erra:** Saber que precisa ser "maior" e escolher qualquer valor maior. A prova quer o **6×**.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Reserved concurrency | Provisioned concurrency | Garante e **limita**, grátis × **aquece**, pago |
| Reserved concurrency | Maximum concurrency do SQS | Recusa a mensagem × nem retira da fila |
| Erro da função | Throttling (assíncrono) | 2 retentativas × até 6 h |
| DLQ da função | DLQ da fila | Invocação assíncrona × SQS |
| Timeout | AccessDenied | Rede × IAM |
| `$LATEST` | Versão / alias | Editável, sem SnapStart nem provisioned × imutável / ponteiro |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 12 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 10?** Releia o tema em [dia-1-lambda.md](../aprofundados/dia-1-lambda.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html>
- <https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html>
- <https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html>
- <https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html>
- <https://docs.aws.amazon.com/lambda/latest/api/API_Invoke.html>
