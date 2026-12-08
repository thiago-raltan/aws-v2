# Respostas 09 — Amazon Cognito

Abra só depois de responder o [09-cognito.md](09-cognito.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| **Resposta** | B | A | D | B | C | C e E | C | A |

### 1. Resposta: B

- ❌ **A.** O Identity Pool entrega credenciais AWS e não valida scopes.
- ✅ **B.** Com scopes configurados no método, o authorizer valida o access token.
- ❌ **C.** Atributos vão para o ID token e não viram scopes.
- ❌ **D.** Ele só serve para obter novos tokens.

> 🪤 **Onde o povo erra:** Sem scopes, o ID token funciona, e todo mundo se acostuma. **Com scopes**, só o access token serve.

### 2. Resposta: A

- ✅ **A.** A validação local não consulta o Cognito. Use tokens de vida curta.
- ❌ **B.** Não há relação.
- ❌ **C.** Ao renovar, o novo token já vem sem o grupo.
- ❌ **D.** A mudança vale nos próximos tokens emitidos.

> 🪤 **Onde o povo erra:** Tratar JWT como sessão de servidor. Ele é uma **foto** do momento da emissão.

### 3. Resposta: D

- ❌ **A.** Aceita, e elas são recomendadas.
- ❌ **B.** Não precisa, nem deve ser.
- ❌ **C.** Aceitam, e esse é o uso clássico.
- ✅ **D.** As pastas precisam usar o mesmo identificador da policy.

> 🪤 **Onde o povo erra:** Dois `sub` com nomes iguais. Um é do **User Pool** (quem logou), e o outro é do **Identity Pool** (a identidade AWS).

### 4. Resposta: B

- ❌ **A.** Os tokens ficam expostos na URL. É um fluxo legado.
- ✅ **B.** A SPA não consegue guardar segredo, e o PKCE protege a troca do código.
- ❌ **C.** Qualquer pessoa pode ler o secret no navegador.
- ❌ **D.** É para máquinas, sem usuário, e exige secret.

> 🪤 **Onde o povo erra:** Achar que "ter client secret" é sempre mais seguro. Em **cliente público**, o segredo deixa de ser segredo.

### 5. Resposta: C

- ❌ **A.** O limite de 5 segundos é o mesmo.
- ❌ **B.** O limite de 5 segundos é do Cognito e não pode ser alterado.
- ✅ **C.** O Cognito espera no máximo 5 segundos pelo trigger.
- ❌ **D.** Elimina o cold start, mas o CRM continua levando 8 segundos.

> 🪤 **Onde o povo erra:** Olhar o timeout da Lambda e esquecer o de **quem chama**. É a mesma armadilha do API Gateway com 29 s.

### 6. Resposta: C e E

- ❌ **A.** O S3 não aceita JWT como credencial.
- ❌ **B.** O S3 não usa API keys.
- ✅ **C.** Troca o token por credenciais temporárias.
- ❌ **D.** Não escala e distribui credenciais fixas.
- ✅ **E.** Autentica e emite os JWTs.

> 🪤 **Onde o povo erra:** Escolher um pool só. **Login e API** pedem User Pool. **AWS direto** pede Identity Pool. Aqui são os dois.

### 7. Resposta: C

- ❌ **A.** Roda no login, quando a conta já existe.
- ❌ **B.** Roda na emissão de tokens.
- ✅ **C.** Roda antes do cadastro e pode recusar.
- ❌ **D.** Roda depois da confirmação.

> 🪤 **Onde o povo erra:** Confundir **sign-up** (cadastro) com **authentication** (login).

### 8. Resposta: A

- ✅ **A.** Client credentials não pode ser combinado com os fluxos de usuário no mesmo app client.
- ❌ **B.** Também é um fluxo de usuário.
- ❌ **C.** Amarra o job a uma pessoa.
- ❌ **D.** Funciona, mas é mais complexo do que o necessário.

> 🪤 **Onde o povo erra:** Ir para a solução grande (outro pool) quando basta **outro app client**.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| User Pool | Identity Pool | JWT × credenciais AWS |
| ID token | Access token | Quem é × o que pode (scopes) |
| `sub` do User Pool | `sub` do Identity Pool | Usuário × identidade AWS |
| Pre sign-up | Pre authentication | Cadastro × login |
| PKCE | Client secret | App público × servidor |
| Timeout da Lambda | Timeout do trigger | Configurável × 5 s fixos |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 8 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 7?** Releia o tema em [dia-4-seguranca.md](../aprofundados/dia-4-seguranca.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html>
- <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools-working-with-aws-lambda-triggers.html>
- <https://docs.aws.amazon.com/cognito/latest/developerguide/federation-endpoints-oauth-grants.html>
- <https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_CreateUserPoolClient.html>
