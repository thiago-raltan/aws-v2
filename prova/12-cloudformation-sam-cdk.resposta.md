# Respostas 12 — CloudFormation, SAM e CDK

Abra só depois de responder o [12-cloudformation-sam-cdk.md](12-cloudformation-sam-cdk.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | D | C | B | C | B | A | D | B e E | A | A |

### 1. Resposta: D

- ❌ **A.** Muda a ordem, não o valor.
- ❌ **B.** Lê um Export de outra stack.
- ❌ **C.** Devolve o mesmo valor do `Ref`: a URL.
- ✅ **D.** Em fila SQS, o `Ref` devolve a URL. A policy precisa do ARN.

> 🪤 **Onde o povo erra:** Decorar que "`Ref` devolve o ARN". O retorno **depende do recurso**: URL, nome ou ID.

### 2. Resposta: C

- ❌ **A.** Funciona em qualquer stack.
- ❌ **B.** O retorno da função não é usado. Vale o envio para a URL.
- ✅ **C.** O CloudFormation espera o aviso de SUCCESS ou FAILED.
- ❌ **D.** É para macros, e a falha seria imediata.

> 🪤 **Onde o povo erra:** "Terminou sem erro" engana. Para o CloudFormation, quem **não responde** não terminou.

### 3. Resposta: B

- ❌ **A.** Pode, e sem interrupção.
- ✅ **B.** Desfaça a mudança à mão ou use o recurso novo: um drift-aware change set (`REVERT_DRIFT`), que traz o recurso de volta ao template.
- ❌ **C.** Ela impede apagar, não atualizar.
- ❌ **D.** Ela só mostra as diferenças.

> 🪤 **Onde o povo erra:** Achar que reaplicar o template "conserta" o drift. No update comum, sem diferença **entre templates**, nada acontece.

### 4. Resposta: C

- ❌ **A.** Só muda o que acontece após a falha.
- ❌ **B.** A exclusão também é bloqueada enquanto houver uso.
- ✅ **C.** Um Export em uso fica bloqueado. Depois disso, mude o Export na stack `rede`.
- ❌ **D.** StackSet distribui stacks entre contas e regiões.

> 🪤 **Onde o povo erra:** Tentar forçar pela stack que **exporta**. O bloqueio se resolve na que **importa**.

### 5. Resposta: B

- ❌ **A.** Apaga a stack indicada.
- ✅ **B.** Em testes, defina `RemovalPolicy.DESTROY`.
- ❌ **C.** Não muda a retenção.
- ❌ **D.** Podem, se a política permitir.

> 🪤 **Onde o povo erra:** No CloudFormation puro, o padrão da tabela é **Delete**. No L2 do CDK, o padrão é **reter**.

### 6. Resposta: A

- ✅ **A.** Protege recursos específicos durante updates.
- ❌ **B.** Define ordem.
- ❌ **C.** Impede apagar a stack, não atualizar recursos.
- ❌ **D.** Não impede a substituição. Apenas define o que ocorre na exclusão.

> 🪤 **Onde o povo erra:** Quatro proteções com nomes parecidos. **Stack policy** = update. **Termination protection** = apagar a stack. **DeletionPolicy** = destino do recurso.

### 7. Resposta: D

- ❌ **A.** Não detecta mudança no conteúdo do zip nem atualiza o código.
- ❌ **B.** Funciona, com indisponibilidade e risco para os dados.
- ❌ **C.** Sem mudança no template, nada acontece.
- ✅ **D.** A mudança no `S3Key` faz o CloudFormation atualizar a função.

> 🪤 **Onde o povo erra:** O CloudFormation olha o **endereço** do código, não o **conteúdo** do arquivo.

### 8. Resposta: B e E

- ❌ **A.** Guarda informações extras, não lógica.
- ✅ **B.** É uma tabela fixa, lida com `FindInMap`.
- ❌ **C.** Serve para macros, como o SAM.
- ❌ **D.** Expõe resultados da stack.
- ✅ **E.** O recurso referencia a condição.

> 🪤 **Onde o povo erra:** Usar **Parameters** para tudo. Se os valores já são conhecidos, o Mapping evita erro de digitação.

### 9. Resposta: A

- ✅ **A.** O `sync` altera recursos por fora do CloudFormation e pode gerar drift.
- ❌ **B.** O comando continua contornando o CloudFormation.
- ❌ **C.** Só compila.
- ❌ **D.** Só executa na máquina local.

> 🪤 **Onde o povo erra:** Escolher pela velocidade. Em produção, a prova prefere **mudança rastreável com rollback**.

### 10. Resposta: A

- ✅ **A.** O bootstrap vale por conta **e** por região.
- ❌ **B.** Só gera o template.
- ❌ **C.** Faltariam as roles e o repositório.
- ❌ **D.** Não cria os recursos de apoio.

> 🪤 **Onde o povo erra:** "Já fiz bootstrap nesta conta." Faltou a **região**.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| `Ref` | `GetAtt` | Valor principal, varia × atributo escolhido, como ARN |
| Drift detection | Change set | Mudança por fora × mudança que vou aplicar |
| Stack policy | Termination protection | Protege de update × protege de apagar |
| DeletionPolicy | UpdateReplacePolicy | Sai da stack × é substituído |
| `sam sync` | `sam deploy` | Dev, rápido × produção, rastreável |
| Mapping | Parameter | Valores já conhecidos × escolha de quem publica |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 10 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 8?** Releia o tema em [dia-5-deploy.md](../aprofundados/dia-5-deploy.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/drift-aware-change-sets.html>
- <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-update-behaviors.html>
- <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-sync.html>
- <https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html>
