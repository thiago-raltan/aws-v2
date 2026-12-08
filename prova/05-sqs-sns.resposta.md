# Respostas 05 — Amazon SQS e SNS

Abra só depois de responder o [05-sqs-sns.md](05-sqs-sns.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | B | D | C | D | A | B | A | A | B e D | C |

### 1. Resposta: B

- ❌ **A.** A janela é fixa, de 5 minutos.
- ✅ **B.** Os pedidos passam a ser distintos, mesmo com o corpo igual.
- ❌ **C.** O grupo controla a ordem. A deduplicação ainda pode descartar o segundo.
- ❌ **D.** A mensagem foi descartada no envio, não expirou.

> 🪤 **Onde o povo erra:** Trocar os dois IDs. **Group** = ordem. **Deduplication** = repetição.

### 2. Resposta: D

- ❌ **A.** Reduz respostas vazias e não muda a visibilidade.
- ❌ **B.** A cópia já está com outro consumidor.
- ❌ **C.** Evita a repetição, mas perde a mensagem se houver falha.
- ✅ **D.** A mensagem reapareceu aos 30 s e outro consumidor a pegou. Também dá para estender durante o processamento, com `ChangeMessageVisibility`.

> 🪤 **Onde o povo erra:** Marcar "apagar antes" porque parece resolver. Trocar duplicidade por **perda de dados** quase nunca é a resposta.

### 3. Resposta: C

- ❌ **A.** As mensagens 5 a 10 do mesmo grupo já teriam passado na frente.
- ❌ **B.** As 3 primeiras, que tiveram sucesso, seriam reprocessadas.
- ✅ **C.** Processar as posteriores quebra a ordem do grupo.
- ❌ **D.** Perde a mensagem.

> 🪤 **Onde o povo erra:** Usar em FIFO o mesmo código da fila standard. Em standard, devolver só a 4 está certo. Em FIFO, **não**.

### 4. Resposta: D

- ❌ **A.** O envelope não depende do tipo de fila.
- ❌ **B.** A opção fica na assinatura do SNS, não na fila.
- ❌ **C.** Escolhe quais mensagens chegam e não muda o formato.
- ✅ **D.** Entrega o corpo original, sem o envelope do SNS.

> 🪤 **Onde o povo erra:** Saber o nome do recurso, mas não **onde** ele fica.

### 5. Resposta: A

- ✅ **A.** O `tipo` está no corpo. Envie-o como message attribute ou mude o escopo do filtro para o corpo.
- ❌ **B.** A lista é o formato correto.
- ❌ **C.** Funciona em standard e FIFO.
- ❌ **D.** Não há relação.

> 🪤 **Onde o povo erra:** Ler a policy, ver o corpo combinando e achar que está certo. O detalhe é **onde** o campo está.

### 6. Resposta: B

- ❌ **A.** O máximo é 20 segundos, e ele não atrasa mensagens.
- ✅ **B.** Define o atraso individual, de até 15 minutos.
- ❌ **C.** O visibility timeout só conta depois que alguém recebe.
- ❌ **D.** Atrasa por igual as mensagens sem timer próprio.

> 🪤 **Onde o povo erra:** Misturar **delay** (antes do primeiro recebimento) com **visibility** (depois do recebimento).

### 7. Resposta: A

- ✅ **A.** Mede há quanto tempo a mensagem mais antiga espera.
- ❌ **B.** Mostra quantidade. Mil mensagens podem ser processadas em segundos.
- ❌ **C.** Mostra a entrada, não o atraso.
- ❌ **D.** Indica consultas vazias, um tema de custo.

> 🪤 **Onde o povo erra:** Escolher a métrica mais famosa. Requisito de **tempo** pede métrica de **idade**. Requisito de **volume** pede contagem.

### 8. Resposta: A

- ✅ **A.** Mantém a ordem até cada função.
- ❌ **B.** As mensagens seriam divididas entre elas.
- ❌ **C.** O tópico FIFO entrega em filas SQS, não em Lambda.
- ❌ **D.** O tópico standard não garante a ordem, então ela se perde antes da fila.

> 🪤 **Onde o povo erra:** Garantir a ordem só em um trecho. Ela precisa existir em **todo** o caminho.

### 9. Resposta: B e D

- ❌ **A.** Define quem pode chamar a Lambda, e aqui é ela quem chama.
- ✅ **B.** É o lado do recurso.
- ❌ **C.** Não concede acesso.
- ✅ **D.** É o lado da identidade.
- ❌ **E.** Credencial fixa, insegura e desnecessária.

> 🪤 **Onde o povo erra:** Configurar só um lado. Entre contas, são **os dois**.

### 10. Resposta: C

- ❌ **A.** Deve ser do mesmo tipo: standard.
- ❌ **B.** O redrive precisa ser iniciado por alguém.
- ✅ **C.** Dê à DLQ uma retenção maior que a da fila.
- ❌ **D.** Só `DeleteMessage` ou a expiração apagam.

> 🪤 **Onde o povo erra:** Achar que o relógio zera ao mudar de fila. Em fila **standard**, ele não zera.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| MessageGroupId | MessageDeduplicationId | Ordem × repetição |
| Delay | Visibility timeout | Antes de receber × depois de receber |
| Delay queue | Message timer | Fila inteira × por mensagem (só standard) |
| DLQ do SNS | DLQ do SQS | Não entregou × não processou |
| Idade da mensagem | Número de mensagens | Atraso × volume |
| Falha parcial em standard | Falha parcial em FIFO | Só a que falhou × ela e todas as seguintes |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 10 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 8?** Releia o tema em [dia-3-mensageria.md](../aprofundados/dia-3-mensageria.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html>
- <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html>
- <https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html>
- <https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html>
- <https://docs.aws.amazon.com/sns/latest/dg/fifo-message-delivery.html>
