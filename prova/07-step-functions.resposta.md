# Respostas 07 — AWS Step Functions

Abra só depois de responder o [07-step-functions.md](07-step-functions.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| **Resposta** | C | A | C | B | A | B | D | A e C |

### 1. Resposta: C

- ❌ **A.** Dura no máximo 5 minutos e não suporta `.sync`.
- ❌ **B.** Espera um tempo fixo, mesmo se a task acabar antes ou falhar.
- ✅ **C.** O Step Functions acompanha o job e só avança quando ele termina.
- ❌ **D.** É um limite máximo, não uma espera.

> 🪤 **Onde o povo erra:** O padrão é **Request Response**: "a chamada foi aceita", e não "o trabalho terminou".

### 2. Resposta: A

- ✅ **A.** O estado falha após o prazo, e o fluxo trata o erro. `HeartbeatSeconds` também serve, se o sistema enviar sinais de vida.
- ❌ **B.** O Parallel espera todos os ramos e continuaria preso.
- ❌ **C.** Não suporta `.waitForTaskToken`.
- ❌ **D.** Sem falha, o Retry nunca é acionado.

> 🪤 **Onde o povo erra:** Confiar no Retry. Ele reage a **erros**, e o silêncio não é um erro até você definir um prazo.

### 3. Resposta: C

- ❌ **A.** Trata a falha, mas os outros ramos já foram interrompidos.
- ❌ **B.** Essa opção é do Map e não evita a falha.
- ✅ **C.** O erro é tratado ali, e o ramo termina com sucesso.
- ❌ **D.** O Map repete a mesma tarefa, e aqui são tarefas diferentes.

> 🪤 **Onde o povo erra:** Pôr o Catch no lugar mais visível. O **nível** em que o erro é tratado define o que continua rodando.

### 4. Resposta: B

- ❌ **A.** Reage depois que a API já foi sobrecarregada.
- ✅ **B.** Limita as iterações em paralelo.
- ❌ **C.** Atrasa o início e não limita o paralelismo.
- ❌ **D.** Complica o fluxo e fixa a estrutura.

> 🪤 **Onde o povo erra:** Escolher o Retry porque "trata throttling". O melhor é **não causar** o throttling.

### 5. Resposta: A

- ✅ **A.** O limite de dados entre estados é de 256 KB.
- ❌ **B.** Descarta o resultado, então o próximo estado não o recebe.
- ❌ **C.** O limite de payload é o mesmo.
- ❌ **D.** O limite é do Step Functions, não da função.

> 🪤 **Onde o povo erra:** Lembrar dos 6 MB da Lambda e achar que 2 MB cabe. No Step Functions, o limite é de **256 KB**.

### 6. Resposta: B

- ❌ **A.** Podem, pelo nome da exceção.
- ✅ **B.** A lista é avaliada em ordem. O bloco genérico precisa vir sozinho e no fim.
- ❌ **C.** Pode ter vários, em lista.
- ❌ **D.** Pode ser usado em Retry e em Catch.

> 🪤 **Onde o povo erra:** É a mesma regra do `catch` em C#: do **específico** para o **genérico**.

### 7. Resposta: D

- ❌ **A.** O síncrono é para quem espera a resposta. Aqui ninguém espera.
- ❌ **B.** Cobra por transição de estado, o que fica caro nesse volume.
- ❌ **C.** Não há espera externa, e o custo por transição continua.
- ✅ **D.** Cobra por execução e duração, e foi feito para alto volume e curta duração.

> 🪤 **Onde o povo erra:** "Idempotente" no enunciado é a pista: ela libera o uso de garantia **at-least-once**, do Express assíncrono.

### 8. Resposta: A e C

- ✅ **A.** Dispensa a Lambda de gravação.
- ❌ **B.** O Pass só transforma dados e não grava nada.
- ✅ **C.** No Standard, a espera não é cobrada por duração.
- ❌ **D.** Aumenta o custo da espera.
- ❌ **E.** Continua pagando 10 minutos de espera.

> 🪤 **Onde o povo erra:** Achar que todo passo precisa de Lambda. Se o passo só **chama um serviço AWS** ou **espera**, não precisa.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Request Response | `.sync` | Aceitou e segue × espera terminar |
| `.sync` | `.waitForTaskToken` | Job da AWS × pessoa ou sistema externo |
| Parallel | Map | Tarefas diferentes × mesma tarefa por item |
| Catch no Parallel | Catch no ramo | Interrompe os outros × os outros continuam |
| Standard | Express | 1 ano, por transição × 5 min, por execução |
| `TimeoutSeconds` | Wait | Limite máximo × espera programada |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 8 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 7?** Releia o tema em [dia-1.md](../dias/dia-1.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html>
- <https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html>
- <https://docs.aws.amazon.com/step-functions/latest/dg/state-parallel.html>
- <https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html>
