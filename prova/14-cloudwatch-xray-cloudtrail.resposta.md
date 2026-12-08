# Respostas 14 — CloudWatch, X-Ray e CloudTrail

Abra só depois de responder o [14-cloudwatch-xray-cloudtrail.md](14-cloudwatch-xray-cloudtrail.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | C | A | A | C | D | B | A e B | B | D | A |

### 1. Resposta: C

- ❌ **A.** As dimensions seriam as mesmas, e o custo também.
- ❌ **B.** Não reduz a quantidade.
- ✅ **C.** Cada valor único de dimension cria uma métrica nova. Deixe o `requestId` como campo comum do log.
- ❌ **D.** Reduz o armazenamento de logs, não o número de métricas.

> 🪤 **Onde o povo erra:** Querer "filtrar por request" nas métricas. Métrica é para **agregar**. O detalhe por requisição fica no log ou no trace.

### 2. Resposta: A

- ✅ **A.** O alarme fica em OK quando não há dados.
- ❌ **B.** Mantém o estado atual e poderia ficar preso em ALARM.
- ❌ **C.** Atrasa a detecção e não define o tratamento.
- ❌ **D.** O alarme dispararia sempre que não houvesse erros.

> 🪤 **Onde o povo erra:** `ignore` parece sinônimo de "não ligue". Na verdade, ele **congela** o último estado.

### 3. Resposta: A

- ✅ **A.** Ele consulta os logs já armazenados.
- ❌ **B.** É um recurso de métricas da EC2.
- ❌ **C.** Isso não acontece.
- ❌ **D.** Metric filters não são retroativos.

> 🪤 **Onde o povo erra:** **Metric filter** olha para a frente. **Logs Insights** olha para trás.

### 4. Resposta: C

- ❌ **A.** Mostra o melhor caso.
- ❌ **B.** A média continua escondendo os extremos e geraria alarmes falsos.
- ✅ **C.** Mostra a experiência dos casos mais lentos, escondida pela média.
- ❌ **D.** Cresce com o tráfego, não só com a lentidão.

> 🪤 **Onde o povo erra:** Ajustar o **limite** quando o errado é a **estatística**.

### 5. Resposta: D

- ❌ **A.** Exige os 5 minutos altos.
- ❌ **B.** Avalia um valor agregado, não 3 de 5.
- ❌ **C.** Exige 3 minutos seguidos.
- ✅ **D.** É o alarme M de N.

> 🪤 **Onde o povo erra:** Inverter M e N. **N** é a janela observada, e **M** é quantos pontos precisam estar ruins.

### 6. Resposta: B

- ❌ **A.** Só guarda informação.
- ✅ **B.** Use taxa de 100% e prioridade à frente da regra padrão, que continua valendo para as demais.
- ❌ **C.** Agrupa traces existentes e não aumenta a coleta.
- ❌ **D.** Facilita a busca do que já foi registrado.

> 🪤 **Onde o povo erra:** Confundir **coletar** (sampling) com **encontrar** (annotation, filtro, grupo).

### 7. Resposta: A e B

- ✅ **A.** Sem permissão, os dados são recusados.
- ✅ **B.** No Fargate, ele precisa rodar junto da aplicação.
- ❌ **C.** É auditoria de API, sem relação com traces.
- ❌ **D.** Se não permitisse, a task nem iniciaria.
- ❌ **E.** É para métricas.

> 🪤 **Onde o povo erra:** Lembrar da Lambda, em que basta ligar o active tracing. No **ECS**, o coletor é por sua conta.

### 8. Resposta: B

- ❌ **A.** O event history guarda 90 dias de management events.
- ✅ **B.** Ler um objeto é data event. É preciso ativá-los em um trail para o bucket.
- ❌ **C.** Métricas não dizem quem baixou o arquivo.
- ❌ **D.** Registra a gestão dos buckets e, se ativado, os objetos.

> 🪤 **Onde o povo erra:** **Criar o bucket** é management event. **Ler o objeto** é data event. Só o primeiro vem ligado.

### 9. Resposta: D

- ❌ **A.** Extrai números e não envia o log.
- ❌ **B.** É uma tarefa em lote, com atraso.
- ❌ **C.** Consulta de tempos em tempos e não faz streaming.
- ✅ **D.** Envia os eventos de log conforme chegam.

> 🪤 **Onde o povo erra:** Dois filtros com nomes irmãos. **Metric** = vira número. **Subscription** = vai para outro serviço.

### 10. Resposta: A

- ✅ **A.** `StorageResolution = 1` na métrica e período de 10 s no alarme.
- ❌ **B.** O alarme levaria pelo menos 1 minuto.
- ❌ **C.** A métrica padrão tem granularidade de 1 minuto.
- ❌ **D.** Dá métricas da EC2 a cada 1 minuto.

> 🪤 **Onde o povo erra:** Configurar só uma das pontas. A **métrica** e o **alarme** precisam ser de alta resolução.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Metric filter | Logs Insights | Daqui para a frente × consulta o passado |
| Metric filter | Subscription filter | Vira número × vai para outro serviço |
| Annotation | Sampling rule | Encontrar traces × decidir quais gravar |
| Management event | Data event | Ligado por padrão × desligado |
| `notBreaching` | `ignore` | Considera normal × mantém o estado |
| Média | p99 | Esconde extremos × mostra os mais lentos |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 10 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 8?** Releia o tema em [dia-5.md](../dias/dia-5.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html>
- <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html>
- <https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html>
- <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-concepts.html>
