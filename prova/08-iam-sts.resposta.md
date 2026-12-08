# Respostas 08 — IAM e STS

Abra só depois de responder o [08-iam-sts.md](08-iam-sts.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | B | A | C | D | A | C | B | D | A | A e E |

### 1. Resposta: B

- ❌ **A.** As permissões não se somam.
- ✅ **B.** Use dois clientes: um com a role assumida e outro com a execution role.
- ❌ **C.** Dura pelo menos 15 minutos.
- ❌ **D.** Ela continua existindo. Só não está sendo usada nesse cliente.

> 🪤 **Onde o povo erra:** Imaginar que assumir role **acrescenta** permissões. Você **troca** de identidade.

### 2. Resposta: A

- ✅ **A.** É preciso um Allow em uma policy do próprio user ou group.
- ❌ **B.** Listar os buckets da conta exige permissão.
- ❌ **C.** Aplica-se a users e roles das contas-membro.
- ❌ **D.** A SCP só define o máximo possível.

> 🪤 **Onde o povo erra:** Ler "Allow" na SCP e parar. SCP e boundary são **teto**. Alguém ainda precisa **conceder**.

### 3. Resposta: C

- ❌ **A.** Inverte o sentido do `NotAction`.
- ❌ **B.** Não há Allow para isso.
- ✅ **C.** O Deny bloqueia tudo fora do S3, e o S3 continua com o deny implícito.
- ❌ **D.** Não negar não é o mesmo que permitir.

> 🪤 **Onde o povo erra:** Dupla negação. "Nega tudo que não é S3" **não** quer dizer "permite S3".

### 4. Resposta: D

- ❌ **A.** A trust policy precisa confiar no serviço Lambda, não na pessoa.
- ❌ **B.** Funciona, mas deixa entregar até uma role de administrador.
- ❌ **C.** Seria para o desenvolvedor usar a role, e não para entregá-la à Lambda.
- ✅ **D.** Autoriza entregar essa role, e só ela.

> 🪤 **Onde o povo erra:** Duas alternativas funcionam. A com `"*"` abre caminho para **escalar privilégios**.

### 5. Resposta: A

- ✅ **A.** A informação de MFA só existe na sessão criada com o código.
- ❌ **B.** O user já tem MFA. O que falta é usá-lo nessa chamada.
- ❌ **C.** Access keys de longa duração não levam a informação de MFA.
- ❌ **D.** A sessão do console não é usada pelas access keys da CLI.

> 🪤 **Onde o povo erra:** Confundir **ter** MFA com **autenticar com** MFA naquela sessão.

### 6. Resposta: C

- ❌ **A.** Impede novas sessões, mas as atuais continuam válidas.
- ❌ **B.** As credenciais vazadas são de uma role.
- ✅ **C.** Nega tudo o que foi emitido antes de agora. As aplicações obtêm novas credenciais e continuam.
- ❌ **D.** Só vale para sessões novas.

> 🪤 **Onde o povo erra:** Mexer no que controla sessões **futuras**. O problema é a sessão que **já existe**.

### 7. Resposta: B

- ❌ **A.** É teto, não concede, e teria de ser mantido por pessoa.
- ✅ **B.** A condição compara as duas tags. Um projeto novo só precisa das tags certas.
- ❌ **C.** Não restringe o acesso.
- ❌ **D.** Exige uma policy nova a cada projeto.

> 🪤 **Onde o povo erra:** RBAC funciona, mas não atende ao "**sem criar uma policy a cada novo projeto**".

### 8. Resposta: D

- ❌ **A.** Protege o conteúdo, mas não é o controle de origem pedido.
- ❌ **B.** Serviços não usam MFA.
- ❌ **C.** Serve para terceiros que assumem role, não para serviços AWS.
- ✅ **D.** Só o seu bucket, na sua conta, consegue acionar.

> 🪤 **Onde o povo erra:** Os dois remédios do confused deputy: **ExternalId** para empresas terceiras, **SourceArn/SourceAccount** para serviços AWS.

### 9. Resposta: A

- ✅ **A.** É a interseção entre a policy e o boundary.
- ❌ **B.** Ignora o teto do boundary no DynamoDB.
- ❌ **C.** É a união, como se o boundary concedesse.
- ❌ **D.** Trata o boundary como se fosse a permissão.

> 🪤 **Onde o povo erra:** Somar em vez de cruzar. Só vale o que aparece **nos dois**.

### 10. Resposta: A e E

- ✅ **A.** É o lado da identidade.
- ❌ **B.** Liberar uma role específica não é acesso público.
- ❌ **C.** Serve para entregar uma role a um serviço.
- ❌ **D.** Só é usada quando se assume uma role.
- ✅ **E.** É o lado do recurso.

> 🪤 **Onde o povo erra:** Misturar as duas estratégias. **Com** role: trust policy. **Sem** role: policy no recurso e na identidade.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Assumir role | Policy no recurso | Troca de identidade × mantém a sua |
| PassRole | AssumeRole | Entregar a um serviço × vestir |
| SCP / boundary | Policy IAM | Teto × concessão |
| Trust policy | Permissions policy | Quem veste × o que pode |
| ExternalId | SourceArn | Empresa terceira × serviço AWS |
| Ter MFA | Sessão com MFA | Dispositivo cadastrado × código usado agora |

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

- <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html>
- <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html>
- <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html>
- <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html>
- <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html>
