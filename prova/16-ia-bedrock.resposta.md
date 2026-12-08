# Respostas 16 — Bedrock, Guardrails e agentes

Abra só depois de responder o [16-ia-bedrock.md](16-ia-bedrock.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| **Resposta** | C | C | D | B | A | A | B | A e C |

### 1. Resposta: C

- ❌ **A.** Pega só aquele texto exato e é fácil de contornar.
- ❌ **B.** Registra as chamadas e não bloqueia.
- ✅ **C.** No `InvokeModel`, sem as tags, os ataques de prompt não são filtrados.
- ❌ **D.** Muda o tamanho da resposta.

> 🪤 **Onde o povo erra:** Ver o filtro no nível máximo e achar que basta. O guardrail precisa saber **qual parte** veio do usuário.

### 2. Resposta: C

- ❌ **A.** Instrução no prompt não garante o cumprimento.
- ❌ **B.** Filtra ataques web, não PII nem temas em linguagem natural.
- ✅ **C.** Avalia o texto sem invocar um modelo do Bedrock.
- ❌ **D.** Funciona em alguns casos, mas não é necessário.

> 🪤 **Onde o povo erra:** Achar que Guardrails só existe **dentro** da chamada ao modelo.

### 3. Resposta: D

- ❌ **A.** Não garante nada e pode ser contornada.
- ❌ **B.** Depende de pessoas e não impede a chamada.
- ❌ **C.** Avisa depois que aconteceu.
- ✅ **D.** A condição exige o guardrail, e a chamada sem ele é negada.

> 🪤 **Onde o povo erra:** Escolher algo que **detecta** quando a pergunta pede para **impedir**.

### 4. Resposta: B

- ❌ **A.** Bloqueia assuntos, e aqui o assunto é permitido.
- ✅ **B.** Compara a resposta com a fonte e filtra o que não tem apoio.
- ❌ **C.** Tratam PII.
- ❌ **D.** Tratam ódio, violência e categorias parecidas.

> 🪤 **Onde o povo erra:** Marcar content filter por ter o nome mais genérico. **Alucinação** = grounding.

### 5. Resposta: A

- ✅ **A.** Para ver o conteúdo, é preciso ativar o model invocation logging, que vem desligado.
- ❌ **B.** Precisa ser ativado, com um destino escolhido.
- ❌ **C.** Métricas são números agregados.
- ❌ **D.** Ele registra a chamada de API, não a conversa.

> 🪤 **Onde o povo erra:** Pedir dois dados e achar que um serviço só entrega os dois.

### 6. Resposta: A

- ✅ **A.** É ele que invoca modelos. O endpoint `bedrock` atende às operações de administração.
- ❌ **B.** O erro seria `AccessDenied`, e não timeout.
- ❌ **C.** Ele usa interface endpoints.
- ❌ **D.** Haveria uma resposta indicando a intervenção.

> 🪤 **Onde o povo erra:** O nome `bedrock` parece cobrir tudo. **Administrar** e **invocar** são endpoints diferentes.

### 7. Resposta: B

- ❌ **A.** A entrada original continua indo para o log.
- ✅ **B.** O log guarda a entrada original. A máscara precisa existir também ali, com `logs:Unmask` restrito.
- ❌ **C.** Quem tem permissão de leitura continua vendo os CPFs.
- ❌ **D.** O log registra a entrada sem alteração.

> 🪤 **Onde o povo erra:** A máscara do guardrail vale para a **conversa**, não para o **registro** dela.

### 8. Resposta: A e C

- ✅ **A.** A ação sensível só ocorre com aprovação.
- ❌ **B.** Mistura dados de pessoas diferentes.
- ✅ **C.** O AgentCore Policy avalia a chamada antes de ela acontecer.
- ❌ **D.** Aumenta o dano possível.
- ❌ **E.** Pode ser contornado pelo próprio ataque.

> 🪤 **Onde o povo erra:** Confiar no modelo para se proteger. O controle precisa ficar **fora** dele.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| CloudTrail | Invocation logging | Quem chamou × o que foi dito |
| `bedrock` | `bedrock-runtime` | Administrar × invocar |
| Mask | Block | Troca e continua × recusa |
| Denied topics | Contextual grounding | Assunto proibido × resposta sem apoio na fonte |
| Guardrail | Instrução no prompt | Controle × pedido |
| Máscara na conversa | Máscara no log | Guardrail × data protection policy |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 8 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 7?** Releia o tema em [dia-4.md](../dias/dia-4.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html>
- <https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-permissions-id.html>
- <https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html>
- <https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html>
- <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html>
