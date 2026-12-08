# Respostas 10 — KMS, Secrets Manager, Parameter Store, AppConfig e ACM

Abra só depois de responder o [10-kms-segredos.md](10-kms-segredos.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | D | A | C | B | C | D | A | B | B e C | A |

### 1. Resposta: D

- ❌ **A.** Alterar a policy não desativa a chave.
- ❌ **B.** Nenhuma IAM policy bastaria sem a delegação.
- ❌ **C.** O bloco representa a conta, não aprovações do usuário root.
- ✅ **D.** É a key policy que delega o controle ao IAM.

> 🪤 **Onde o povo erra:** No KMS, Allow no IAM **não basta**. A key policy é sempre a porta principal.

### 2. Resposta: A

- ✅ **A.** Devolve só a versão cifrada.
- ❌ **B.** Devolve bytes aleatórios em texto puro.
- ❌ **C.** O serviço teria a chave em texto puro.
- ❌ **D.** Também devolve a chave em texto puro.

> 🪤 **Onde o povo erra:** Marcar `GenerateDataKey` no automático. A pista é "**sem nunca ver** a chave".

### 3. Resposta: C

- ❌ **A.** O material antigo é mantido e continua decifrando.
- ❌ **B.** O erro apareceria ao cifrar.
- ✅ **C.** Ele faz parte da verificação de integridade.
- ❌ **D.** Não é secreto, e aparece no CloudTrail.

> 🪤 **Onde o povo erra:** Tratar o contexto como um comentário opcional. Se usou para cifrar, é **obrigatório** para decifrar.

### 4. Resposta: B

- ❌ **A.** Guardaria o segredo em texto puro.
- ✅ **B.** Sem isso, o Parameter Store devolve o valor cifrado.
- ❌ **C.** O tier muda tamanho e recursos, não a decifragem.
- ❌ **D.** A leitura já funciona.

> 🪤 **Onde o povo erra:** Procurar falta de permissão no KMS. Nesse caso haveria **erro**. Aqui houve sucesso com o valor cifrado.

### 5. Resposta: C

- ❌ **A.** Aumenta o número de janelas de falha.
- ❌ **B.** Deixa de cumprir a exigência de rotação.
- ✅ **C.** Enquanto um muda, as credenciais do outro continuam válidas.
- ❌ **D.** Perde a automação e mantém a janela.

> 🪤 **Onde o povo erra:** Achar que toda rotação automática é transparente. Com **um só usuário**, existe um instante em que a senha antiga já não vale.

### 6. Resposta: D

- ❌ **A.** Chaves AWS managed são de uma única região.
- ❌ **B.** Os aliases apontariam para chaves diferentes.
- ❌ **C.** Copia as permissões, não o material da chave.
- ✅ **D.** O mesmo material de chave existe nas duas regiões.

> 🪤 **Onde o povo erra:** Confiar no **alias**. Nome igual não é chave igual.

### 7. Resposta: A

- ✅ **A.** O CloudFront só usa certificados do ACM dessa região.
- ❌ **B.** O S3 não usa certificados próprios assim.
- ❌ **C.** O ACM não replica certificados.
- ❌ **D.** Navegadores públicos não confiam em uma CA privada.

> 🪤 **Onde o povo erra:** Emitir na região da aplicação. Para o **CloudFront** (e API Gateway edge-optimized), é sempre **us-east-1**.

### 8. Resposta: B

- ❌ **A.** Gira segredos e não faz rollout de configuração.
- ✅ **B.** Tem validadores, estratégia de rollout e rollback por alarme.
- ❌ **C.** Guarda e versiona, mas não faz liberação gradual.
- ❌ **D.** Faz rollout de código e exige publicar a cada mudança.

> 🪤 **Onde o povo erra:** Canary de alias e AppConfig parecem iguais. Um libera **código**, o outro libera **configuração**.

### 9. Resposta: B e C

- ❌ **A.** O mínimo é de 7 dias.
- ✅ **B.** Mostra quem a usou e quando.
- ✅ **C.** Reativar é imediato.
- ❌ **D.** O alias é só um apelido. A chave continua.
- ❌ **E.** Uma chave nova não abre os dados da antiga.

> 🪤 **Onde o povo erra:** Achar que uma chave apagada pode ser "recriada". O que ela cifrou está **perdido**.

### 10. Resposta: A

- ✅ **A.** Reutiliza cada data key dentro de limites de tempo e quantidade.
- ❌ **B.** Mantém uma chamada por registro e limita a 4 KB.
- ❌ **C.** Só ajuda em objetos do S3 com SSE-KMS.
- ❌ **D.** A quota é compartilhada na conta e na região, não por chave.

> 🪤 **Onde o povo erra:** Duas técnicas parecidas. **Bucket Keys** para S3, **data key caching** para a sua aplicação.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Key policy | IAM policy | Sempre exigida × só vale se a key policy delegar |
| `GenerateDataKey` | `...WithoutPlaintext` | Cifrar agora × cifrar depois |
| Secrets Manager | Parameter Store | Rotação, pago × simples, barato |
| AppConfig | Alias com peso | Libera configuração × libera código |
| Desativar chave | Apagar chave | Reversível × perda definitiva |
| Bucket Keys | Data key caching | S3 × sua aplicação |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 10 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 8?** Releia o tema em [dia-4-seguranca.md](../aprofundados/dia-4-seguranca.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html>
- <https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html>
- <https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html>
- <https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html>
- <https://docs.aws.amazon.com/appconfig/latest/userguide/what-is-appconfig.html>
