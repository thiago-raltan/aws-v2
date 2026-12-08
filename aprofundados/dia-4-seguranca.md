# Aprofundado do Dia 4 — IAM, STS, Cognito e KMS (o que você PRECISA levar decorado)

> **Leia no lugar da Parte A e da seção B1 (KMS) do [dia-4.md](../dias/dia-4.md).** Segredos, certificados, WAF e IA continuam lá.
> Exemplos em C# · Limites conferidos na documentação oficial em 07/12/2026.
>
> **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª · Na 2ª, leia tabelas e pegadinhas. Na 3ª, só o resumo final.

---

## 1. O mapa da segurança, em quatro perguntas

| Pergunta | Serviço | Analogia |
|---|---|---|
| **O que** cada identidade pode fazer na AWS? | **IAM** | As regras do prédio |
| Como ganhar acesso **por um tempo**? | **STS** | O crachá de visitante, com validade |
| Quem é o **usuário do meu app**? | **Cognito** | A recepção que cadastra e identifica clientes |
| Como deixar o dado **ilegível** para os outros? | **KMS** | O cofre que guarda as chaves |

**Regra que resolve muita questão:** entre credencial fixa e temporária, escolha a **temporária**. Entre permissão ampla e mínima, a **mínima**.

---

## 2. 🔢 TABELA DE NÚMEROS — decore esta seção

| Item | Valor | Como lembrar |
|---|---|---|
| `AssumeRole` | **15 min a 12 h**, padrão **1 h** | Limitado também pela configuração da role |
| **Role chaining** | Máximo de **1 h** | "corrente curta" |
| `GetSessionToken` (IAM user) | **15 min a 36 h**, padrão **12 h** | |
| Trigger Lambda do Cognito | Responde em até **5 s** | |
| ID e access token | **5 min a 1 dia**, padrão 1 h | |
| Refresh token | **60 min a 10 anos**, padrão **30 dias** | |
| KMS `Encrypt` | Até **4 KB** (4.096 bytes) | "bilhete, não livro" |
| Exclusão de chave KMS | Espera de **7 a 30 dias**, padrão 30 | Não existe "apagar agora" |
| Rotação automática | Padrão **365 dias**, de **90 a 2.560** | |
| Quota do KMS (simétrica) | **10.000 a 100.000 req/s**, conforme a região | Compartilhada entre as operações |

---

## 3. IAM: como a decisão é tomada (CAI MUITO)

### 3.1 O fluxo

```
Pedido
  │
  ├─ Existe DENY explícito em alguma policy? ───────────► NEGADO
  ├─ SCP / RCP (organização) deixa? ──────── não ───────► NEGADO
  ├─ Existe ALLOW (identidade ou recurso)? ─ não ───────► NEGADO (implícito)
  ├─ Permissions boundary deixa? ─────────── não ───────► NEGADO
  ├─ Session policy deixa? ───────────────── não ───────► NEGADO
  └─────────────────────────────────────────────────────► PERMITIDO
```

*(Versão simplificada. Resource-based policies têm exceções com boundaries, raras na prova.)*

### 3.2 Quem dá e quem só limita

| Policy | Anexada a | Dá acesso? | Tem `Principal`? |
|---|---|---|---|
| **Identity-based** | User, group, role | ✅ | ❌ |
| **Resource-based** | Bucket, fila, Lambda, chave KMS | ✅ | ✅ |
| **Trust policy** | Role | Permite **assumir** a role | ✅ |
| **Permissions boundary** | User ou role | ❌ teto | ❌ |
| **SCP** | Conta ou OU da organização | ❌ teto | ❌ |
| **Session policy** | Sessão temporária | ❌ teto | ❌ |

**Exemplo com teto:**

```
Policy da role:  s3:*  e  dynamodb:*
Boundary:        s3:*  e  sqs:*
Resultado:       s3:*        ← só o que está nos DOIS
```

> 💡 **Uso clássico do boundary:** deixar desenvolvedores criarem roles sem que eles criem uma role mais poderosa que o permitido.

### 3.3 Mesma conta x outra conta

| | O que precisa |
|---|---|
| **Mesma conta** | Allow na identidade **ou** no recurso |
| **Outra conta** | Allow na identidade **e** no recurso (ou assumir uma role lá) |
| **KMS e trust policy** | A policy **do recurso** precisa permitir, sempre |

### 3.4 Lendo uma policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PastaDoUsuario",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::documentos/${aws:username}/*"
    },
    {
      "Sid": "ExigeMfaParaApagar",
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::documentos/*",
      "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
    }
  ]
}
```

- **Policy variable** `${aws:username}`: uma policy serve para todos, cada um na sua pasta.
- `NotAction` com `Allow` = "tudo, menos isto". Perigoso e amplo.
- Várias condições no mesmo bloco = **E**. Vários valores na mesma chave = **OU**.

| Condição | Para quê |
|---|---|
| `aws:SecureTransport` | Exigir HTTPS |
| `aws:MultiFactorAuthPresent` | Exigir MFA |
| `aws:SourceIp` | Restringir IP |
| `aws:SourceVpce` | Só pelo VPC endpoint |
| `aws:SourceArn` / `aws:SourceAccount` | Só aquele recurso/conta pode acionar o serviço |
| `aws:PrincipalOrgID` | Só contas da minha organização |
| `aws:PrincipalTag` = `aws:ResourceTag` | **ABAC**: acesso por tags. Projeto novo não exige policy nova |

### 3.5 `iam:PassRole`

Criar uma Lambda **com** a role X exige `lambda:CreateFunction` **e** `iam:PassRole` sobre a X. Sem isso, alguém sem privilégio poderia criar uma função com role de administrador.

```json
{ "Effect": "Allow", "Action": "iam:PassRole",
  "Resource": "arn:aws:iam::111122223333:role/app-*",
  "Condition": { "StringEquals": { "iam:PassedToService": "lambda.amazonaws.com" } } }
```

> 💡 **PassRole x AssumeRole:** *pass* é **entregar** a role a um serviço. *Assume* é **vestir** a role.

### 3.6 Ferramentas

| Ferramenta | Uso |
|---|---|
| **Access Analyzer** | Acha acesso público ou externo, valida e **gera policies** a partir do uso real |
| **Policy simulator** | Testa sem executar |
| **Last accessed** | Mostra permissões não usadas, para remover |
| `aws sts get-caller-identity` | Quem sou eu agora? |
| `aws sts decode-authorization-message` | Abre a mensagem codificada do erro. Exige permissão própria |

---

## 4. Roles e STS (CAI MUITO)

### 4.1 Uma role tem duas policies

| | Pergunta | Se faltar |
|---|---|---|
| **Trust policy** | **Quem** pode assumir? | `AccessDenied` em `sts:AssumeRole` |
| **Permissions policy** | **O que** pode fazer? | `AccessDenied` na ação |

### 4.2 Quem usa role, e como

| Onde o código roda | Como recebe a role |
|---|---|
| **EC2** | **Instance profile** → IMDS |
| **Lambda** | **Execution role** |
| **ECS** | **Task role** |
| **EKS** | Pod Identity ou IRSA |
| **GitHub Actions** | OIDC → `AssumeRoleWithWebIdentity` |
| **Servidor fora da AWS** | IAM Roles Anywhere (certificado) |
| **Pessoas da empresa** | IAM Identity Center |

### 4.3 Cross-account, passo a passo

```
Conta A (111...)                          Conta B (222...)
role "Relatorio"                          role "LeituraVendas"
  policy: sts:AssumeRole                    trust: confia em 111...:role/Relatorio
          na role da conta B  ──────────►   permissions: dynamodb:Query
  ◄──────── credenciais temporárias (access key + secret + SESSION TOKEN)
```

```csharp
// Forma recomendada: o SDK assume e RENOVA sozinho
var credenciais = new AssumeRoleAWSCredentials(
    sourceCredentials: DefaultAWSCredentialsIdentityResolver.GetCredentials(),
    roleArn: "arn:aws:iam::222222222222:role/LeituraVendas",
    roleSessionName: "relatorio-diario");

var db = new AmazonDynamoDBClient(credenciais, RegionEndpoint.SAEast1);
```

Na CLI, basta um perfil:

```ini
[profile vendas]
role_arn = arn:aws:iam::222222222222:role/LeituraVendas
source_profile = default
mfa_serial = arn:aws:iam::111111111111:mfa/ana
```

### 4.4 APIs do STS

| API | Quem usa |
|---|---|
| **AssumeRole** | Identidade AWS que quer outra role |
| **AssumeRoleWithWebIdentity** | Quem tem token **OIDC**. Para apps móveis, prefira o **Cognito**, que cuida disso |
| **AssumeRoleWithSAML** | Login corporativo SAML |
| **GetSessionToken** | IAM user que precisa de **MFA** na API/CLI |
| **GetFederationToken** | Broker próprio, com IAM user |
| **GetCallerIdentity** | Qualquer um |

### 4.5 Confused deputy

**Problema:** você dá a um parceiro a role que lê sua conta. Outro cliente do parceiro descobre o ARN e pede "use esta role", e o parceiro acessa **seus** dados para ele.

| Quem é o intermediário | Proteção |
|---|---|
| **Empresa terceira** | **`sts:ExternalId`** na trust policy, um por cliente, gerado pelo terceiro |
| **Serviço AWS** | **`aws:SourceArn`** / **`aws:SourceAccount`** |

> 💡 O ExternalId **não é uma senha**. É só um identificador combinado.

### 4.6 Credencial vazou. E agora?

| Tipo | Ação |
|---|---|
| **Access key** de IAM user | Desativar e apagar a chave, criar outra, investigar no CloudTrail |
| **Sessão de role** | **Revoke active sessions**: nega tudo emitido antes de agora |

Não dá para "apagar" uma credencial temporária já emitida. O que se faz é **negar** as antigas, pela condição `aws:TokenIssueTime`.

---

## 5. Cognito (CAI MUITO)

### 5.1 Os dois pools

| | **User Pool** | **Identity Pool** |
|---|---|---|
| É | Um **diretório de usuários** | Um **trocador de credenciais** |
| Recebe | Usuário e senha, login social, SAML | Um token (do User Pool, Google, SAML...) |
| Entrega | **JWT** | **Credenciais AWS** temporárias |
| Convidado | ❌ | ✅ role *unauthenticated* |
| Protege | **Suas APIs** | Acesso **direto** a S3, DynamoDB... |

```
Só proteger API:          App ─► User Pool ─JWT─► API Gateway
Acessar AWS direto:       App ─► User Pool ─JWT─► Identity Pool ─credenciais─► S3
Visitante sem login:      App ──────────────────► Identity Pool ─credenciais─► S3 (pouco acesso)
```

### 5.2 Os três tokens

| Token | Para quê | Dentro |
|---|---|---|
| **ID token** | **Quem é** o usuário | `email`, `name`, `cognito:groups`, `aud` |
| **Access token** | **O que pode** | `scope`, `cognito:groups`, `client_id` |
| **Refresh token** | Novos tokens sem novo login | Opaco |

**JWT = `cabeçalho.dados.assinatura`**, em Base64. 💥 Está **assinado, não criptografado**: qualquer um lê. Não coloque segredo nele.

### 5.3 Validar um JWT (decore a lista)

1. **Assinatura** com a chave pública do **JWKS** (`https://cognito-idp.{região}.amazonaws.com/{poolId}/.well-known/jwks.json`), escolhida pelo `kid`
2. **`exp`**: não venceu
3. **`iss`**: é o meu User Pool
4. **`aud`** (ID token) ou **`client_id`** (access token): é o meu app
5. **`token_use`**: é o tipo esperado

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.Authority = "https://cognito-idp.sa-east-1.amazonaws.com/sa-east-1_AbC123"; // baixa o JWKS e valida iss
        o.MapInboundClaims = false;               // mantém os nomes originais dos claims
        o.TokenValidationParameters.ValidateAudience = false; // o access token não tem "aud"...
        o.Events = new JwtBearerEvents
        {
            OnTokenValidated = c =>
            {
                // ...então conferimos client_id e token_use aqui
                var ok = c.Principal!.FindFirst("client_id")?.Value == "meu-app-client-id"
                      && c.Principal.FindFirst("token_use")?.Value == "access";
                if (!ok) c.Fail("token de outro app ou de outro tipo");
                return Task.CompletedTask;
            }
        };
    });
```

> 💡 A validação local **não percebe** um token revogado. Por isso, access token de vida curta.

### 5.4 Fluxos OAuth

| Fluxo | Quando |
|---|---|
| **Authorization code + PKCE** | Web, SPA e mobile. **O recomendado** |
| **Implicit** | Legado. Token aparece na URL |
| **Client credentials** | **Máquina com máquina**, sem usuário. Exige client secret |

**PKCE** é um segredo criado na hora pelo app, que prova que quem iniciou o login é quem está trocando o código por token.

### 5.5 Lambda triggers

| Trigger | Uso típico |
|---|---|
| **Pre sign-up** | Aceitar só e-mails da empresa |
| **Post confirmation** | Criar o perfil no DynamoDB, enviar boas-vindas |
| **Pre authentication** | Bloquear certos logins |
| **Post authentication** | Registrar o login |
| **Pre token generation** | **Adicionar ou remover claims** (tenant, plano) |
| **Migrate user** | Trazer usuários do sistema antigo **no primeiro login**, sem reset de senha |
| **Define / Create / Verify auth challenge** | Login próprio, como código por e-mail ou CAPTCHA |
| **Custom message** | Personalizar e-mail e SMS |

O trigger tem **5 segundos**. Demorou? O login falha. Mande trabalho longo para uma fila.

### 5.6 Permissões por grupo

- **User Pool group** pode ter uma **role** associada. No Identity Pool, use *Choose role from token*.
- Ou crie **regras** no Identity Pool: `custom:departamento` igual a `financeiro` → role X.
- Na API: leia `cognito:groups` no token, ou use **scopes** no access token.

### 5.7 Extras

- **Managed login** (antiga Hosted UI): telas prontas, com domínio próprio.
- **Threat protection**: detecta senha vazada e login suspeito, e pode exigir MFA. Exige o plano Plus.
- **Resource server + scopes**: `pedidos/ler`, `pedidos/escrever`.

### 5.8 Qual autorizador no API Gateway?

| Situação | Use |
|---|---|
| Usuários no Cognito, sem regra especial | **Cognito authorizer** (REST) ou **JWT authorizer** (HTTP API) |
| Precisa de **scopes** | Cognito authorizer com **access token** |
| Token de outro sistema, regra própria | **Lambda authorizer** |
| Quem chama é serviço ou conta AWS | **IAM** (SigV4) |

---

## 6. KMS (CAI MUITO)

### 6.1 Tipos de chave

| | **AWS owned** | **AWS managed** | **Customer managed** |
|---|---|---|---|
| Nome | Invisível | `aws/s3`, `aws/rds`... | Seu alias |
| Você edita a key policy | ❌ | ❌ | ✅ |
| Outra conta pode usar | ❌ | ❌ | ✅ |
| Rotação | AWS decide | Cerca de 1 ano | Você decide |
| Aparece no seu CloudTrail | ❌ | ✅ | ✅ |
| Mensalidade | ❌ | ❌ | ✅ |

| Formato | Uso |
|---|---|
| **Simétrica** (padrão) | Uma chave cifra e decifra. Usada pelos serviços AWS |
| **Assimétrica** | Pública sai, privada fica. **Assinatura**, ou cifrar **fora da AWS** |
| **HMAC** | Gerar e verificar códigos de autenticação |

### 6.2 ⭐ Envelope encryption

```
            ┌────────────── GenerateDataKey ──────────────┐
            ▼                                             ▼
   data key em TEXTO PURO                       data key CIFRADA
            │                                             │
   cifra o arquivo (local)                        guarda junto
            │                                             │
      APAGA da memória                                    ▼
            └──────────►  [ arquivo cifrado + data key cifrada ]
```

**Para abrir:** `Decrypt` na data key cifrada → usa a chave em texto puro → decifra o arquivo localmente.

**Por que não mandar o arquivo ao KMS?** O limite é 4 KB, e seria lento e caro trafegar tudo.

| API | Use quando |
|---|---|
| `Encrypt` / `Decrypt` | Dado de até 4 KB (senha, token) |
| **`GenerateDataKey`** | Dado grande, vou cifrar **agora** |
| `GenerateDataKeyWithoutPlaintext` | Preparar a chave para usar **depois** |
| `ReEncrypt` | Trocar a chave KMS **sem** o texto passar por você |
| `Sign` / `Verify` | Assinatura digital |

> 💡 **AWS Encryption SDK** (existe para .NET) faz o envelope inteiro por você. "Menor esforço para cifrar no cliente" → Encryption SDK.

### 6.3 Quem pode usar a chave

- Toda chave tem **uma key policy**. Sem permissão nela, IAM policy **não adianta**.
- A key policy padrão tem o bloco *Enable IAM User Permissions*, com a conta (`:root`) como principal. Ele não dá acesso a todos: ele **autoriza as IAM policies** a valerem para essa chave.

| Mecanismo | Quando |
|---|---|
| **Key policy** | Base. Outra conta, administradores |
| **IAM policy** | Dia a dia, se a key policy delegar |
| **Grant** | Permissão **temporária e programática**, muito usada por serviços AWS. Só permite, nunca nega |

**Outra conta, dois passos:** (1) key policy da dona permite a conta externa; (2) IAM policy na conta externa permite a ação no **ARN da chave**.

**`kms:ViaService`**: a chave só pode ser usada através de um serviço, como o S3.

### 6.4 Encryption context

Pares de texto, **não secretos**, que ficam amarrados ao dado cifrado.

```csharp
var r = await kms.EncryptAsync(new EncryptRequest
{
    KeyId = "alias/clientes",
    Plaintext = new MemoryStream(Encoding.UTF8.GetBytes(token)),
    EncryptionContext = new() { ["clienteId"] = "C1" }
});
// Decrypt só funciona com o MESMO contexto. Outro clienteId → InvalidCiphertextException
```

Aparece no **CloudTrail** (não coloque segredo) e serve de **condição** na policy. Só para chaves simétricas.

### 6.5 Rotação

| | O que acontece |
|---|---|
| **Automática** ou **on-demand** | Novo material, **mesmo key ID**. Dados antigos continuam abrindo. Nada é recifrado |
| **Manual** | Nova chave + mover o **alias**. Mantenha a antiga para decifrar |
| Chave assimétrica, HMAC, custom key store | **Só manual** |

### 6.6 Desativar, apagar e várias regiões

- Dúvida se ainda é usada? **Desative** antes. É reversível.
- Apagar exige espera de **7 a 30 dias**. Depois disso, o que ela cifrou está **perdido para sempre**.
- Chave é **regional**. Copiou um snapshot cifrado para outra região? Precisa de uma chave **de lá**.
- **Multi-Region key**: mesmo key ID e material em várias regiões. Cifra em uma e decifra em outra. Uma chave comum **não pode** ser convertida.

### 6.7 Throttling do KMS

| Solução | Quando |
|---|---|
| **Exponential backoff** | Sempre |
| **S3 Bucket Keys** | Muitos objetos com SSE-KMS |
| **Data key caching** (Encryption SDK) | Sua aplicação cifra muito. Troca um pouco de segurança por menos chamadas |
| Pedir aumento de **quota** | Uso legítimo e alto |

A quota é **compartilhada** na conta: S3, Lambda e sua aplicação somam juntos.

---

## 7. Juntando tudo: um cenário completo

```
Usuário ─login─► Cognito User Pool ─access token─► API Gateway (authorizer)
                                                        │
                                                   Lambda (execution role: least privilege)
                                                        ├─► DynamoDB  (PK = sub do token)
                                                        ├─► S3 com SSE-KMS (precisa de kms:GenerateDataKey e kms:Decrypt)
                                                        └─► outra conta: sts:AssumeRole
```

**Ports & Adapters:** o domínio pede `IUsuarioAtual` e `ICofre`. Cognito e KMS ficam nos adapters, e os testes usam fakes.

```csharp
public interface ICofre { Task<byte[]> ProtegerAsync(byte[] dado, string dono, CancellationToken ct); }
```

---

## 8. Sintoma → causa → solução

| Sintoma | Causa | Solução |
|---|---|---|
| `AccessDenied` com Allow presente | Deny explícito, boundary, SCP ou KMS | Checar os tetos e a chave |
| `not authorized to perform: sts:AssumeRole` | Trust policy, ou falta permissão em quem chama | Conferir os **dois** lados |
| `DurationSeconds exceeds the MaxSessionDuration` | Pediu mais que a role permite | Ajustar a role, ou 1 h em role chaining |
| `ExpiredTokenException` | Credencial venceu e o código guardou | Deixar o SDK renovar |
| `InvalidClientTokenId` com credencial temporária | Faltou o **session token** | Enviar os três valores |
| `iam:PassRole` negado | Falta PassRole | Liberar para a role certa |
| API devolve 401 com token novo | Pool, client ou tipo de token errado | Conferir `iss`, `client_id`, `token_use` |
| Login falha de forma intermitente | Trigger passou de 5 s | Otimizar, mover para fila |
| `InvalidCiphertextException` | Contexto diferente ou dado corrompido | Mesmo encryption context |
| `KMSInvalidStateException` ou `DisabledException` | Chave desativada ou aguardando exclusão | Reativar, cancelar a exclusão |
| `ThrottlingException` do KMS | Quota da conta | Bucket Keys, cache, backoff |
| S3: `AccessDenied` só em objetos SSE-KMS | Falta `kms:Decrypt` | Liberar na chave e na role |

---

## 9. 🪤 PEGADINHAS DE PROVA

1. **Deny explícito** vence sempre.
2. Boundary e SCP **não concedem** nada.
3. Cross-account precisa dos **dois lados**.
4. **Trust** = quem assume. **Permissions** = o que faz.
5. Credencial temporária tem **três** partes. Sem o session token, falha.
6. Role chaining: **1 h**, mesmo que a role permita 12.
7. `PassRole` ≠ `AssumeRole`.
8. ExternalId é para **terceiros** e não é segredo.
9. **User Pool** = JWT. **Identity Pool** = credenciais AWS.
10. Visitante sem login → **Identity Pool**.
11. JWT é **legível** por qualquer um.
12. **ID token** = quem é. **Access token** = autorização.
13. Incluir claim → **pre token generation**.
14. Migrar usuários sem reset de senha → **migrate user**.
15. KMS `Encrypt` → **4 KB**. Maior → `GenerateDataKey`.
16. Guarde a data key **cifrada**, nunca a pura.
17. AWS managed key **não** vai para outra conta.
18. Rotação **não muda** o key ID e **não recifra** os dados.
19. Chave KMS é **regional**.
20. Permissão no S3 sem permissão no KMS **não basta**.
21. Encryption context aparece no CloudTrail: nada secreto.
22. Desative antes de apagar.

---

## 10. 📝 Mini simulado (tente antes de abrir a resposta)

**1.** Uma empresa quer que desenvolvedores criem roles para suas Lambdas, mas nenhuma role pode acessar o serviço de faturamento, mesmo que o desenvolvedor tente. O que usar?

A. Um IAM group para os desenvolvedores
B. Exigir um permissions boundary nas roles criadas
C. Uma inline policy com Allow
D. MFA nos desenvolvedores

<details><summary>Resposta</summary>

**B.** O teto vale mesmo que a policy da role seja ampla. **A** e **C** concedem, não limitam. **D** confirma a identidade, não limita a role.
</details>

**2.** Uma ferramenta de monitoramento de terceiros vai assumir uma role na sua conta. Como evitar que outro cliente dela use essa role?

A. Criar um IAM user para o terceiro
B. Limitar a role a 15 minutos
C. Trocar o nome da role toda semana
D. Exigir `sts:ExternalId` na trust policy

<details><summary>Resposta</summary>

**D.** Protege contra o confused deputy. **A** usa credencial fixa. **B** e **C** não impedem o uso indevido.
</details>

**3.** Um script assume a role A e, com ela, assume a role B pedindo 4 horas. A role B permite 12 horas, mas a chamada falha. Por quê?

A. Role chaining é limitado a 1 hora
B. A role B precisa de MFA
C. O STS não permite assumir duas roles
D. O máximo do AssumeRole é 1 hora

<details><summary>Resposta</summary>

**A.** **D** é falso: sem chaining, vai até 12 h. **C** é falso: é permitido. **B** não foi citado.
</details>

**4.** Uma policy dá `s3:PutObject` em `arn:aws:s3:::arquivos/${aws:username}/*`. Qual é o efeito?

A. Todos gravam em qualquer pasta
B. Só administradores gravam
C. Cada IAM user grava apenas na pasta com o seu nome
D. A policy é inválida

<details><summary>Resposta</summary>

**C.** A variável é trocada pelo nome de quem chama.
</details>

**5.** Um desenvolvedor copia a access key e a secret key obtidas com `AssumeRole` para variáveis de ambiente e recebe erro de token inválido. O que falta?

A. A região
B. `AWS_SESSION_TOKEN`
C. O número da conta
D. Um IAM user

<details><summary>Resposta</summary>

**B.** Credenciais temporárias têm três partes. **A** daria outro erro. **C** e **D** não são necessários.
</details>

**6.** Um jogo permite que **visitantes sem conta** leiam itens de uma tabela DynamoDB direto do app. O que usar?

A. Cognito User Pool
B. Access key embutida no app
C. Tabela pública
D. Cognito Identity Pool com role para não autenticados

<details><summary>Resposta</summary>

**D.** Credenciais temporárias e limitadas. **A** exige login. **B** pode ser extraída do app. **C** não existe.
</details>

**7.** Uma API SaaS precisa que o access token traga o `tenantId` de cada usuário, buscado em uma tabela. Qual trigger?

A. Pre token generation
B. Post confirmation
C. Custom message
D. Pre sign-up

<details><summary>Resposta</summary>

**A.** Roda na emissão do token. **B** e **D** rodam no cadastro. **C** altera e-mails.
</details>

**8.** Uma empresa vai migrar 2 milhões de usuários para o Cognito sem obrigar ninguém a trocar a senha. O que usar?

A. Importar um CSV com as senhas
B. Identity Pool
C. Trigger migrate user
D. GetSessionToken

<details><summary>Resposta</summary>

**C.** Valida no sistema antigo no primeiro login e cria o usuário. **A** a importação por CSV não leva senhas. **B** e **D** não migram usuários.
</details>

**9.** Dois microsserviços internos precisam se autenticar entre si com tokens do Cognito, sem usuário. Qual fluxo OAuth?

A. Authorization code com PKCE
B. Client credentials
C. Implicit
D. Refresh token

<details><summary>Resposta</summary>

**B.** Máquina com máquina. **A** e **C** têm usuário. **D** renova tokens já emitidos.
</details>

**10.** Uma aplicação cifra relatórios de 20 MB com KMS e falha. Qual é a correção com MENOS código?

A. Dividir em blocos de 4 KB e chamar `Encrypt` 5 mil vezes
B. Aumentar a quota do KMS
C. Usar uma chave assimétrica
D. Usar o AWS Encryption SDK, que aplica envelope encryption

<details><summary>Resposta</summary>

**D.** **A** é lento, caro e sujeito a throttling. **B** não muda o tamanho. **C** aceita ainda menos dados.
</details>

**11.** Após ativar a rotação automática de uma customer managed key, o time teme não abrir os arquivos antigos. O que é verdade?

A. Os arquivos antigos continuam abrindo, sem mudança no código
B. É preciso recifrar tudo antes da rotação
C. O key ID muda e o código deve ser atualizado
D. A chave antiga é apagada em 7 dias

<details><summary>Resposta</summary>

**A.** O KMS guarda o material antigo e o key ID não muda.
</details>

**12.** Objetos cifrados com a chave `aws/s3` precisam ser lidos por outra conta, que já tem permissão na bucket policy. A leitura falha. O que fazer?

A. Editar a key policy de `aws/s3`
B. Ativar versionamento
C. Recifrar os objetos com uma customer managed key e liberar a outra conta nela
D. Desligar o HTTPS

<details><summary>Resposta</summary>

**C.** A chave AWS managed não pode ser compartilhada nem editada (**A**). **B** e **D** não têm relação.
</details>

**13.** Uma Lambda vai assumir uma role em outra conta. **(Escolha 2 configurações necessárias)**

A. Criar access keys na outra conta
B. A execution role precisa de permissão `sts:AssumeRole` na role de destino
C. A Lambda precisa estar na VPC da outra conta
D. A trust policy da role de destino precisa confiar na execution role
E. As duas contas precisam usar a mesma chave KMS

<details><summary>Resposta</summary>

**B e D.** Os dois lados autorizam. **A** é credencial fixa. **C** e **E** não são exigidos.
</details>

**14.** Uma API valida JWTs do Cognito no próprio código. Ela confere apenas a assinatura. Quais verificações faltam? **(Escolha 2)**

A. Se o token está criptografado
B. Se não expirou (`exp`)
C. Se o emissor e o app client são os esperados
D. Se o usuário tem access key
E. Se o token tem menos de 4 KB

<details><summary>Resposta</summary>

**B e C.** Sem isso, aceitaria tokens vencidos ou de outro aplicativo. **A**: JWT é assinado, não cifrado. **D** e **E** não se aplicam.
</details>

**15.** Um data lake com SSE-KMS lê milhões de objetos pequenos por hora e recebe `ThrottlingException` do KMS. Qual ação reduz MAIS as chamadas?

A. Trocar a chave por uma assimétrica
B. Ativar S3 Bucket Keys para os objetos
C. Reduzir a rotação para 90 dias
D. Criar um grant por objeto

<details><summary>Resposta</summary>

**B.** Uma chave por bucket atende muitos objetos. Objetos já existentes precisam ser recifrados para aproveitar. **A** não é suportada no SSE-KMS. **C** e **D** não reduzem chamadas.
</details>

**Meu resultado:** ____ / 15

---

## 11. 🧠 Resumo de 1 minuto (flashcards)

- **Deny** explícito vence · sem Allow = negado
- **Boundary / SCP** teto, não concedem
- **Outra conta** Allow nos dois lados, ou AssumeRole
- **Trust** quem assume · **permissions** o que faz
- **AssumeRole** 1 h, até 12 h · **chaining** 1 h
- **MFA na CLI com IAM user** `GetSessionToken`
- **Terceiro** ExternalId · **serviço AWS** `aws:SourceArn`
- **Entregar role a um serviço** `iam:PassRole`
- **User Pool** login e JWT · **Identity Pool** credenciais AWS e visitantes
- **ID token** quem é · **access** o que pode · **refresh** renova
- **Validar JWT** assinatura, `exp`, `iss`, `aud`/`client_id`, `token_use`
- **Claim extra** pre token generation · **migrar** migrate user · limite de 5 s
- **Web e mobile** code + PKCE · **máquina** client credentials
- **KMS Encrypt** 4 KB · **grande** GenerateDataKey
- **Guardar** arquivo cifrado + data key cifrada
- **Key policy** sempre necessária · **grant** temporário
- **Rotação** mesmo key ID, dados antigos abrem
- **Apagar** 7 a 30 dias · desative antes
- **Throttling** Bucket Keys, cache de data keys, backoff

---

## ✍️ Minhas anotações

-
-
-
-
-

| O que errei | O que pensei | O certo |
|---|---|---|
| | | |
| | | |
| | | |

---

### Fontes oficiais consultadas

- IAM: [Avaliação](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html) · [Cross-account](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html) · [PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html) · [Confused deputy](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html) · [Revogar sessões](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html) · [Boas práticas](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- STS: [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) · [GetSessionToken](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetSessionToken.html)
- Cognito: [Triggers](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools-working-with-aws-lambda-triggers.html) · [Validar JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) · [Fluxos OAuth](https://docs.aws.amazon.com/cognito/latest/developerguide/federation-endpoints-oauth-grants.html) · [Roles no Identity Pool](https://docs.aws.amazon.com/cognito/latest/developerguide/role-based-access-control.html) · [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Threat protection](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-settings-threat-protection.html)
- KMS: [Encrypt](https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html) · [Key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html) · [Grants](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html) · [Encryption context](https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html) · [Rotação](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) · [Outra conta](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html) · [Multi-Region](https://docs.aws.amazon.com/kms/latest/developerguide/multi-region-keys-overview.html) · [Quotas](https://docs.aws.amazon.com/kms/latest/developerguide/requests-per-second.html)
