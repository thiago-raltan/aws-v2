# Respostas 06 — EventBridge, Kinesis e Firehose

Abra só depois de responder o [06-eventbridge-kinesis.md](06-eventbridge-kinesis.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | A | D | D | C | B | C | A | A e E | B | C e E |

### 1. Resposta: A

- ✅ **A.** Use `[1500]` ou um filtro `numeric`.
- ❌ **B.** A lista é obrigatória.
- ❌ **C.** Regras funcionam em qualquer bus. Só precisam estar no mesmo bus do evento.
- ❌ **D.** É o uso mais comum.

> 🪤 **Onde o povo erra:** Não enxergar as **aspas**. Padrões do EventBridge respeitam o tipo do JSON.

### 2. Resposta: D

- ❌ **A.** Ela serve para a função **enviar** eventos.
- ❌ **B.** Guardaria as falhas, sem corrigir a causa.
- ❌ **C.** Serve para SQS, Kinesis e DynamoDB Streams.
- ✅ **D.** O console cria a `AWS::Lambda::Permission` sozinho. No template, você precisa declará-la.

> 🪤 **Onde o povo erra:** "No console funciona, no template não" quase sempre é uma **permissão criada em silêncio** pelo console.

### 3. Resposta: D

- ❌ **A.** O atraso máximo é de 15 minutos.
- ❌ **B.** Funciona, com mais trabalho e risco de esquecimento.
- ❌ **C.** A regra usa UTC e erraria por 1 hora durante parte do ano.
- ✅ **D.** O Scheduler ajusta o horário de verão sozinho.

> 🪤 **Onde o povo erra:** Saber converter para UTC e parar aí. O horário de verão **muda** a conversão.

### 4. Resposta: C

- ❌ **A.** Funciona, mas exige código.
- ❌ **B.** Regras recebem eventos de um bus e não leem filas.
- ✅ **C.** Ponto a ponto, com filtro embutido.
- ❌ **D.** O Scheduler dispara por horário e não consome mensagens.

> 🪤 **Onde o povo erra:** Confundir **Pipes** (uma origem, um destino) com **event bus** (muitos para muitos).

### 5. Resposta: B

- ❌ **A.** Melhora a leitura, e a falha é na escrita.
- ✅ **B.** Espalha os registros entre os shards.
- ❌ **C.** Não muda a vazão.
- ❌ **D.** O mesmo país continuaria caindo em um único shard.

> 🪤 **Onde o povo erra:** Somar a capacidade total. O limite é **por shard**. Com uma chave ruim, 9 shards ficam ociosos.

### 6. Resposta: C

- ❌ **A.** Divide os 20 MB/s de saída por 2, como se não houvesse enhanced fan-out.
- ❌ **B.** Soma os dois valores em vez de usar o maior.
- ✅ **C.** Com EFO, a leitura não limita. Maior entre 5 (MB/s) e 8 (registros ÷ 1.000).
- ❌ **D.** Olha só os MB/s e esquece os registros por segundo.

> 🪤 **Onde o povo erra:** Duas armadilhas na mesma conta: o limite de **registros** e o fato de o EFO tirar a **leitura** do cálculo.

### 7. Resposta: A

- ✅ **A.** Elas dividem a mesma tabela de controle no DynamoDB e, portanto, os shards.
- ❌ **B.** A divisão constante aponta para os shards repartidos.
- ❌ **C.** Isso é comportamento de fila. No Kinesis, todos podem ler tudo.
- ❌ **D.** Ele melhora a vazão, mas não é obrigatório.

> 🪤 **Onde o povo erra:** Aplicar a lógica do SQS ao Kinesis. No Kinesis, só se divide o trabalho **dentro** da mesma aplicação.

### 8. Resposta: A e E

- ✅ **A.** Processa mais lotes por shard ao mesmo tempo.
- ❌ **B.** Diminui o paralelismo.
- ❌ **C.** Pula tudo o que está atrasado e perde os dados.
- ❌ **D.** Não se aplica à leitura de streams.
- ✅ **E.** Evita perder dados enquanto o atraso é resolvido.

> 🪤 **Onde o povo erra:** Cuidar só da velocidade. Com o atraso perto da retenção, a **perda de dados** é o risco mais urgente.

### 9. Resposta: B

- ❌ **A.** Cada mensagem vai para um só consumidor.
- ✅ **B.** Tempo real de um lado, entrega gerenciada do outro.
- ❌ **C.** O buffer do Firehose atrasa a detecção.
- ❌ **D.** Mistura responsabilidades, gera muitos arquivos e mais código.

> 🪤 **Onde o povo erra:** Querer resolver tudo com um serviço só. **Streams processa, Firehose entrega**, e os dois juntos são comuns.

### 10. Resposta: C e E

- ❌ **A.** O replay só volta para o bus de origem.
- ❌ **B.** Os event buses não dependem da sua rede.
- ✅ **C.** Encaminha os eventos, usando uma role com permissão de envio.
- ❌ **D.** Documenta o formato e não transporta eventos.
- ✅ **E.** Autoriza a entrada de eventos.

> 🪤 **Onde o povo erra:** Pensar em rede. Entre contas, em serviços gerenciados, a resposta quase sempre é **policy dos dois lados**.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Pipes | Event bus | Um para um, lê filas e streams × muitos para muitos |
| Scheduler | Regra agendada | Com fuso horário × em UTC |
| Data Streams | Firehose | Processa e relê × entrega com buffer |
| Enhanced fan-out | Mais shards | Melhora a leitura × melhora leitura e escrita |
| Hot shard | Falta de shards | Muda a chave × aumenta os shards |
| Worker da mesma aplicação | Outra aplicação | Divide os shards × lê tudo |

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

- <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-targets.html>
- <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes.html>
- <https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html>
- <https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html>
- <https://docs.aws.amazon.com/streams/latest/dev/enhanced-consumers.html>
