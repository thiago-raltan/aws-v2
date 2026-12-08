# DIA 4 — Segurança (26% da prova)

**Tempo:** cerca de 5h30 · **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª

| Bloco | Tempo |
|---|---|
| Revisão: pegadinhas do Dia 3 + erros do Dia 2 | 15 min |
| Parte A — Identidade: IAM, STS, Cognito | 1h45 |
| Parte B — Dados: KMS, segredos, certificados | 1h30 |
| Parte C — Segurança em IA (novo na C03) | 1h |
| Pegadinhas + mini simulado | 45 min |
| Resumo + anotações | 15 min |

---

# PARTE A — IDENTIDADE

## A1. Como o IAM decide

```
1. Há Deny explícito em QUALQUER policy?  → NEGADO
2. Há um limite (SCP, permissions boundary, session policy) que não permite? → NEGADO
3. Há Allow?                              → PERMITIDO
4. Nada disse nada                        → NEGADO
```

| Tipo de policy | Anexada a | Dá permissão? |
|---|---|---|
| **Identity-based** | User, group, role | ✅ |
| **Resource-based** | Bucket, fila, chave KMS, Lambda | ✅ (tem `Principal`) |
| **Permissions boundary** | User ou role | ❌ só define o **teto** |
| **SCP** (Organizations) | Conta inteira | ❌ só define o **teto** |
| **Session policy** | Sessão temporária | ❌ só **reduz** |

**Analogia do teto:** a identity policy é o seu cartão de crédito, e o boundary é o limite dele. Você só gasta o que está **nos dois**.

- **Mesma conta**: basta Allow na identidade **ou** no recurso (exceção importante: KMS depende da key policy).
- **Contas diferentes**: precisa de Allow **nos dois lados**.

### Condições que caem

| Chave | Uso |
|---|---|
| `aws:SecureTransport` | Exigir HTTPS |
| `aws:MultiFactorAuthPresent` | Exigir MFA |
| `aws:SourceIp` | Limitar por IP |
| `aws:SourceArn` / `aws:SourceAccount` | Só aquele recurso ou conta pode acionar |
| `aws:PrincipalTag` / `aws:ResourceTag` | **ABAC**: permissão por tags |
| `dynamodb:LeadingKeys` | Usuário só acessa as próprias linhas |

- **Policy variable**: `arn:aws:s3:::fotos/${aws:username}/*` dá a cada usuário a própria pasta com **uma única policy**.
- **Managed policy** é reutilizável. **Inline policy** vive e morre com a identidade.
- **IAM Access Analyzer** encontra acesso externo e ajuda a gerar policies menores. **Policy simulator** testa sem executar.
- **`iam:PassRole`**: permissão para **entregar** uma role a um serviço (ex.: criar uma Lambda com a role X). Erro comum ao criar recursos.

## A2. Roles e STS

**STS** (Security Token Service) emite **credenciais temporárias**: access key + secret key + **session token** + validade.

Toda role tem **duas** policies:

| Policy | Responde |
|---|---|
| **Trust policy** | **Quem** pode vestir a role? |
| **Permissions policy** | O que ela **pode fazer**? |

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111111111111:role/AppDaContaA" },
  "Action": "sts:AssumeRole",
  "Condition": { "StringEquals": { "sts:ExternalId": "abc123" } }
}
```

`ExternalId` protege quando um **terceiro** assume a sua role (problema do *confused deputy*).

### Cross-account (cai muito)

```
Conta A (app)                         Conta B (dados)
role AppA ── sts:AssumeRole ────────► role LeituraB
  precisa de Allow para assumir         trust policy confia na AppA
                                        permissions: s3:GetObject
```

```csharp
var sts = new AmazonSecurityTokenServiceClient();
var r = await sts.AssumeRoleAsync(new AssumeRoleRequest
{
    RoleArn = "arn:aws:iam::222222222222:role/LeituraB",
    RoleSessionName = "relatorio",      // aparece no CloudTrail
    DurationSeconds = 3600
});
var s3 = new AmazonS3Client(r.Credentials); // credenciais temporárias da conta B
```

| API | Para quê | Duração |
|---|---|---|
| **AssumeRole** | Outra conta ou mais (ou menos) privilégio | 15 min a 12 h, padrão **1 h** |
| **AssumeRoleWithWebIdentity** | Login social ou OIDC (inclui GitHub Actions) | |
| **AssumeRoleWithSAML** | Login corporativo SAML | |
| **GetSessionToken** | IAM user + **MFA** | 15 min a 36 h, padrão 12 h |
| **GetCallerIdentity** | Quem sou eu? | |

- **Role chaining** (role que assume outra role): máximo de **1 hora**.
- **Pessoas da empresa** acessando várias contas: **IAM Identity Center**.

**Chamadas autenticadas (SigV4):** toda requisição à AWS é assinada com a secret key. SDK e CLI fazem isso sozinhos. Só é problema seu quando chama a API por HTTP puro.

## A3. Cognito

| | **User Pool** | **Identity Pool** |
|---|---|---|
| Pergunta | **Quem é você?** | **O que você pode acessar na AWS?** |
| Faz | Cadastro, login, MFA, senha, login social | Troca o login por **credenciais AWS temporárias** |
| Entrega | **JWT** (tokens) | Access key temporária (via STS) |
| Convidado | ❌ | ✅ acesso *unauthenticated* |
| Palavra-chave | "sign-up e sign-in", "proteger API" | "app acessa S3 ou DynamoDB **direto**" |

**Analogia:** o User Pool é a recepção, que confere o documento e dá o crachá. O Identity Pool é o chaveiro, que troca o crachá por uma chave das salas.

```
App ─login─► User Pool ─JWT─► App ─JWT─► API Gateway (Cognito authorizer)
                               └──JWT─► Identity Pool ─credenciais─► S3
```

| Token | Contém | Use para |
|---|---|---|
| **ID token** | Dados do usuário (nome, e-mail, grupos) | Saber **quem** é |
| **Access token** | Escopos e grupos | **Autorizar** chamadas |
| **Refresh token** | — | Obter novos tokens sem novo login |

- ID e access token: de **5 min a 1 dia** (padrão de 1 h). Refresh: padrão de **30 dias**, de 60 min a 10 anos.
- **Managed login** (antiga *Hosted UI*): tela de login pronta.
- **Lambda triggers** do User Pool: *pre sign-up* (validar cadastro), *post confirmation* (boas-vindas), **pre token generation** (incluir claims no token), *migrate user* (trazer usuários de outro banco).
- Validar o JWT no seu código: conferir **assinatura** (chaves públicas JWKS), **expiração**, **issuer** e **audience/client id**.
- O **ALB** também faz login com Cognito ou OIDC, sem código na aplicação.

**Federação** = entrar com uma identidade que já existe fora da AWS (Google, Microsoft, SAML).

### ✍️ Minhas anotações — Identidade

-
-
-
-

---

# PARTE B — DADOS

## B1. KMS

**KMS cria e guarda chaves de criptografia. A chave nunca sai dele.**

| | **AWS owned** | **AWS managed** (`aws/s3`) | **Customer managed** |
|---|---|---|---|
| Você vê? | ❌ | ✅ | ✅ |
| Edita a key policy? | ❌ | ❌ | ✅ |
| Compartilha com outra conta? | ❌ | ❌ | ✅ |
| Rotação | AWS | Cerca de 1 ano | **Você configura** (90 a 2.560 dias, padrão 365) |
| Custo mensal | Grátis | Grátis | Pago |

"Controlar a chave", "outra conta", "definir a rotação" → **customer managed**.

### 🔢 Números

| Item | Valor |
|---|---|
| Limite do `Encrypt` | **4 KB** (4.096 bytes) |
| Exclusão de chave | Espera de **7 a 30 dias** (padrão 30) |
| Rotação automática | Padrão **365 dias** |

### ⭐ Envelope encryption

Dado maior que **4 KB**? Não mande ao KMS. Peça uma **data key** e cifre localmente.

```
CIFRAR
1. GenerateDataKey ──► KMS devolve: chave em texto puro + a MESMA chave cifrada
2. Cifro o arquivo localmente com a chave em texto puro
3. APAGO a chave em texto puro da memória
4. Guardo juntos: arquivo cifrado + chave cifrada

DECIFRAR
1. Decrypt(chave cifrada) ──► KMS devolve a chave em texto puro
2. Decifro o arquivo localmente
```

**Analogia:** o documento vai num cofre pequeno, e a chave desse cofre vai dentro do cofre do banco (KMS).

```csharp
var dk = await kms.GenerateDataKeyAsync(new GenerateDataKeyRequest
{
    KeyId = "alias/pedidos",
    KeySpec = DataKeySpec.AES_256,
    EncryptionContext = new() { ["pedido"] = "123" } // precisa ser igual no Decrypt
});
byte[] chave = dk.Plaintext.ToArray();               // usa e descarta
byte[] chaveCifrada = dk.CiphertextBlob.ToArray();   // guarda junto do arquivo

var nonce = RandomNumberGenerator.GetBytes(12);
var cifrado = new byte[dados.Length];
var tag = new byte[16];
using (var aes = new AesGcm(chave, tagSizeInBytes: 16))
    aes.Encrypt(nonce, dados, cifrado, tag);
CryptographicOperations.ZeroMemory(chave);
```

| API | Faz |
|---|---|
| `Encrypt` / `Decrypt` | Até 4 KB, direto no KMS |
| `GenerateDataKey` | Chave pura + cifrada, para usar **agora** |
| `GenerateDataKeyWithoutPlaintext` | Só a cifrada, para usar **depois** |
| `ReEncrypt` | Troca a chave sem expor o dado |

- A **key policy** é obrigatória e é a raiz do acesso à chave. **Grants** dão acesso temporário e específico.
- Outra conta usando a sua chave: liberar na **key policy** (conta dona) **e** na **IAM policy** (conta que usa).
- **`ThrottlingException` do KMS**: backoff, **cache de data keys** (AWS Encryption SDK), S3 Bucket Keys ou aumento de quota.
- `Decrypt` com chave simétrica não exige informar o KeyId: ele vem no próprio texto cifrado.

## B2. Segredos e configuração

| | **Secrets Manager** | **SSM Parameter Store** | **AppConfig** |
|---|---|---|---|
| Para | Senhas, tokens | Configuração e segredos simples | **Feature flags** e configuração dinâmica |
| **Rotação automática** | ✅ **sim** | ❌ nativa não | ❌ |
| Tamanho | **64 KB** | Standard **4 KB**, Advanced **8 KB** | |
| Custo | Pago por segredo | Standard **grátis** | Pago por uso |
| Quantidade | 500.000 por região | 10.000 (Standard) ou 100.000 (Advanced) | |
| Destaque | Replica entre regiões | **Hierarquia** `/app/prod/db` | **Validação, rollout gradual e rollback por alarme** |

**Como decidir:** falou em **rotação** → Secrets Manager. "Menor custo", sem rotação → Parameter Store com **SecureString** (cifrado com KMS). "Mudar comportamento sem novo deploy, aos poucos" → AppConfig.

```csharp
// Parameter Store: pega a árvore inteira do ambiente
var r = await ssm.GetParametersByPathAsync(new GetParametersByPathRequest
{
    Path = "/loja/prod/",
    Recursive = true,
    WithDecryption = true     // obrigatório para ler SecureString em texto puro
});
```

- Ler SecureString com chave própria exige `ssm:GetParameter` **e** `kms:Decrypt`.
- **Advanced** permite *parameter policies*, como expiração. Não volta para Standard.
- Muitas leituras na Lambda? Guarde em **cache** (fora do handler ou com a extension de segredos) em vez de buscar a cada evento.
- No CloudFormation: `{{resolve:secretsmanager:MeuSegredo:SecretString:senha}}`.

## B3. Certificados e criptografia em trânsito

| | **ACM** | **AWS Private CA** |
|---|---|---|
| Para | Sites **públicos** (HTTPS) | Comunicação **interna** (mTLS, microsserviços) |
| Custo | Certificado público grátis em serviços integrados | Pago |
| Renovação | **Automática** (se emitido pelo ACM) | Integrada ao ACM |

- Usado em **ALB, CloudFront e API Gateway**. Para usar fora deles, é preciso um certificado **exportável**.
- **Validação por DNS** permite renovar sozinho. Validade atual dos públicos: **198 dias** (clássico: 13 meses).
- Certificado **importado não renova sozinho**. Acompanhe a expiração.
- CloudFront: certificado em **us-east-1**.

**Certificados e chaves SSH para desenvolvimento (Skill 2.2.5):**

```bash
# Certificado local para ASP.NET Core
dotnet dev-certs https --trust

# Certificado autoassinado
openssl req -x509 -newkey rsa:2048 -nodes -keyout dev.key -out dev.crt -days 30 -subj "/CN=localhost"

# Par de chaves SSH: a pública (.pub) vai ao servidor, a privada fica com você
ssh-keygen -t ed25519 -f ~/.ssh/dev
```

Autoassinado serve **só para desenvolvimento**. Para entrar em EC2 sem chave SSH nem porta 22 aberta: **Systems Manager Session Manager**.

## B4. Criptografia: onde?

| | O que é | Como |
|---|---|---|
| **Em trânsito** | Protege na rede | TLS/HTTPS |
| **Em repouso, server-side** | O serviço cifra ao gravar | SSE-KMS, criptografia do RDS |
| **Client-side** | Você cifra **antes** de enviar | AWS Encryption SDK |

"Ninguém na AWS ou no caminho pode ver o dado" → **client-side**.

## B5. Dados sensíveis

**PII** = dado que identifica uma pessoa (CPF, e-mail). **PHI** = dado de saúde.

| Necessidade | Solução |
|---|---|
| Mascarar dados nos logs | **CloudWatch Logs data protection policy** |
| Quem pode ver sem máscara | Permissão **`logs:Unmask`** |
| Descobrir PII em buckets S3 | Amazon Macie |
| Cada cliente vê só os próprios dados | `dynamodb:LeadingKeys`, escopo por tenant |
| Não registrar o dado | Melhor opção: **não escreva no log** |

> 🪤 A data protection **não mascara o que já foi gravado antes** de a policy existir.

## B6. WAF

**AWS WAF** é o firewall de aplicação web. Bloqueia **SQL injection, XSS**, IPs, países e excesso de requisições (*rate-based rule*). Fica na frente de **CloudFront, ALB e API Gateway REST**.

### ✍️ Minhas anotações — Dados

-
-
-
-

---

# PARTE C — SEGURANÇA EM IA (NOVO NA C03)

## C1. Vocabulário mínimo

| Termo | Significado |
|---|---|
| **Foundation model (FM)** | Modelo de IA grande e pronto |
| **Prompt** | O que você envia |
| **Inference** | Usar o modelo para obter resposta |
| **Agent** | IA que **toma ações**, chamando ferramentas |
| **Tool use** | O modelo pede para executar uma função sua |
| **Prompt injection** | Texto malicioso que tenta fazer a IA ignorar as regras |

**Amazon Bedrock** dá acesso a modelos de vários fornecedores por **uma API**, sem servidor. **Amazon Quick** é um assistente de IA para o trabalho: analisar dados, pesquisar e automatizar tarefas.

> **O que cai:** usar IA com segurança (Task 2.3) e integrá-la à aplicação (Skill 1.1.10). **O que não cai:** escolher modelo, engenharia de prompt, arquitetura RAG.

## C2. Acesso aos modelos (Skill 2.3.1)

- Hoje, a maioria dos modelos serverless já vem **habilitada** nas regiões comerciais. O controle é feito com **IAM e SCP**. Em material antigo, era preciso pedir acesso modelo a modelo no console.
- Modelos de terceiros passam pelo AWS Marketplace: a primeira chamada pode exigir `aws-marketplace:Subscribe`. Alguns modelos antigos da Anthropic pedem um formulário de primeiro uso.
- Para chamar: **`bedrock:InvokeModel`** (vale também para a API **Converse**) e `bedrock:InvokeModelWithResponseStream` para streaming.

**Least privilege** = liberar só o modelo usado:

```json
{
  "Effect": "Allow",
  "Action": "bedrock:InvokeModel",
  "Resource": "arn:aws:bedrock:us-east-1::foundation-model/ID-DO-MODELO",
  "Condition": { "StringEquals": { "bedrock:GuardrailIdentifier":
    "arn:aws:bedrock:us-east-1:111122223333:guardrail/abc123:1" } }
}
```

A condição `bedrock:GuardrailIdentifier` **obriga** o uso do guardrail: sem ele, a chamada é negada.

## C3. Privacidade (Skill 2.3.2)

- O conteúdo enviado ao Bedrock **não é usado para treinar** os modelos base nem compartilhado com os fornecedores.
- Tráfego sem internet: **interface VPC endpoint (PrivateLink)**.

| Endpoint | Para |
|---|---|
| `com.amazonaws.{região}.bedrock` | Administração |
| `com.amazonaws.{região}.bedrock-runtime` | **Chamar modelos** |
| `com.amazonaws.{região}.bedrock-agent-runtime` | Chamar agentes |

> 🪤 App em subnet privada chamando modelo → **`bedrock-runtime`**. E é endpoint de **interface**, não gateway.

## C4. ⭐ Bedrock Guardrails (Skill 2.3.3)

**Guardrails** filtram a **entrada** e a **saída** do modelo. **Analogia:** o segurança na porta, que revista quem entra e quem sai.

| Política | Bloqueia |
|---|---|
| **Content filters** | Ódio, insulto, sexual, violência, má conduta e **prompt attack** |
| **Denied topics** | Assuntos que você descreve ("conselho de investimento") |
| **Word filters** | Palavras exatas |
| **Sensitive information filters** | **PII** e padrões regex próprios |
| **Contextual grounding** | Resposta que não se apoia na fonte (alucinação) ou foge da pergunta |
| **Automated Reasoning** | Resposta que fere regras lógicas definidas |

**PII: dois modos de agir**

| Modo | Resultado |
|---|---|
| **Block** | Recusa a mensagem inteira |
| **Mask** (`ANONYMIZE`) | Troca por `{NAME}`, `{EMAIL}` e continua |

"Resumir a conversa **sem expor** o CPF" → **mask**. "**Rejeitar** qualquer pedido com cartão" → **block**.

**Prompt attack:** marque qual parte é texto do **usuário**. No `InvokeModel`, isso exige **input tags**; sem elas, o ataque **não é filtrado**. No `Converse`, use blocos `guardContent`. Resultados de ferramentas não são avaliados contra esse ataque.

**`ApplyGuardrail`** avalia um texto **sem chamar modelo**. Serve até para modelos fora do Bedrock.

```csharp
// PORTA
public interface IAssistente { Task<string> PerguntarAsync(string texto, CancellationToken ct); }

// ADAPTER
public class BedrockAssistente(IAmazonBedrockRuntime br, IConfiguration cfg) : IAssistente
{
    public async Task<string> PerguntarAsync(string texto, CancellationToken ct)
    {
        var r = await br.ConverseAsync(new ConverseRequest
        {
            ModelId = cfg["Bedrock:ModelId"],
            Messages = [ new Message
            {
                Role = ConversationRole.User,
                Content = [ new ContentBlock { Text = texto } ]
            }],
            InferenceConfig = new InferenceConfiguration { MaxTokens = 500 },
            GuardrailConfig = new GuardrailConfiguration
            {
                GuardrailIdentifier = cfg["Bedrock:GuardrailId"],
                GuardrailVersion = "1"          // versão fixa, não DRAFT, em produção
            }
        }, ct);

        // stopReason = guardrail_intervened quando houve bloqueio
        if (r.StopReason?.Value == "guardrail_intervened")
            return "Não posso ajudar com esse pedido.";

        return r.Output.Message.Content.First(c => c.Text is not null).Text;
    }
}
```

Trate também **`ThrottlingException`** (backoff) e limite `MaxTokens` para controlar custo.

## C5. Agentes (Skill 2.3.4)

O risco muda: um agente **faz** coisas. Três proteções para decorar:

| Proteção | O que é | Na AWS |
|---|---|---|
| **Tool-use authorization** | O agente só usa as ferramentas permitidas | **AgentCore Policy** (regras em Cedar) avalia **cada chamada** que passa pelo **AgentCore Gateway** |
| **Session isolation** | Um usuário não enxerga a sessão do outro | **AgentCore Runtime**: cada sessão roda em uma **microVM própria**, com memória limpa no fim |
| **Human-in-the-loop** | Pessoa aprova ação sensível | **User confirmation** no Bedrock Agents (`CONFIRM` ou `DENY`), ou Step Functions com `.waitForTaskToken` |

**Amazon Bedrock AgentCore, peças principais:**

| Peça | Função |
|---|---|
| **Runtime** | Executa o agente (sessão padrão: até 8 h, encerra com 15 min ociosa) |
| **Gateway** | Transforma APIs e Lambdas em ferramentas |
| **Identity** | Identidade e credenciais do agente |
| **Memory** | Lembranças entre interações |
| **Policy** | Autoriza cada uso de ferramenta |
| **Observability** | Traces e métricas |

> 🪤 Instrução no prompt ("nunca apague dados") **não é controle de segurança**. O modelo pode ser enganado. O controle de verdade fica **fora** do modelo: IAM, Policy, aprovação humana.

> Valide também a **saída** do modelo como se fosse entrada de usuário. Nunca execute SQL ou comando vindo da IA sem checar.

## C6. Logs de IA (Skill 2.3.5)

- **Model invocation logging** guarda prompts e respostas. Vem **desligado por padrão**. Destinos: **S3** e **CloudWatch Logs**.
- 🪤 **O log guarda a entrada ORIGINAL, mesmo que o guardrail tenha mascarado.** A PII vai parar lá.

**Como proteger:** (1) data protection policy no log group; (2) criptografia com KMS; (3) IAM restrito e `logs:Unmask` para poucos; (4) retenção curta; (5) ligar só se precisar.

**CloudTrail** registra **quem** chamou o Bedrock. O **invocation logging** registra **o que** foi dito.

### ✍️ Minhas anotações — IA

-
-
-

---

# SINTOMA → CAUSA → SOLUÇÃO

| Sintoma | Causa | Solução |
|---|---|---|
| `AccessDenied` mesmo com Allow | Deny explícito, boundary ou SCP | Ver o teto e os Denies |
| `AccessDenied` em `sts:AssumeRole` | Trust policy não confia em quem chama | Corrigir o `Principal` |
| `ExpiredTokenException` | Credencial temporária venceu | Renovar. O SDK faz sozinho com roles |
| `not authorized to perform iam:PassRole` | Falta PassRole | Liberar para a role específica |
| `Encrypt` falha com arquivo | Mais de 4 KB | `GenerateDataKey` |
| `InvalidCiphertextException` | Encryption context diferente | Usar o mesmo contexto |
| App quebra após rotação de senha | Senha em cache | Buscar de novo quando a autenticação falhar |
| JWT recusado na API | Expirado, client id ou issuer errado | Conferir os claims |
| Timeout ao chamar Bedrock na subnet privada | Sem rota | Endpoint `bedrock-runtime` |

---

# 🪤 PEGADINHAS DO DIA 4

1. Boundary e SCP **não dão** permissão, só limitam.
2. Cross-account: Allow **nos dois lados**.
3. Login no app = **User Pool**. Credencial AWS = **Identity Pool**.
4. Acesso de convidado = **Identity Pool**.
5. Rotação automática = **Secrets Manager**.
6. `Encrypt` do KMS: só **4 KB**.
7. AWS managed key **não** pode ser compartilhada com outra conta.
8. Nunca guarde a data key em **texto puro**.
9. SecureString exige `WithDecryption = true` e permissão no KMS.
10. Role chaining: máximo de **1 h**.
11. Certificado importado não renova sozinho.
12. Guardrail mascara a resposta, mas o **invocation log guarda a entrada original**.
13. Prompt attack no `InvokeModel` só é filtrado com **input tags**.
14. Invocation logging vem **desligado**.
15. Bedrock usa endpoint de **interface**.

---

# 📝 MINI SIMULADO (15 questões, 30 minutos)

**1.** Um app móvel precisa que usuários logados enviem fotos **diretamente** ao S3 com credenciais AWS temporárias. O que fornece as credenciais?

A. Cognito User Pool
B. Cognito Identity Pool
C. IAM users para cada cliente
D. API key

<details><summary>Resposta</summary>

**B.** Troca o login por credenciais do STS. **A** entrega JWT. **C** não escala e é inseguro. **D** não dá acesso à AWS.
</details>

**2.** Uma Lambda na conta A precisa ler uma tabela na conta B. Qual é a forma recomendada?

A. Copiar access keys da conta B para variáveis de ambiente
B. Tornar a tabela pública
C. Criar um user na conta B e guardar a senha no S3
D. Assumir uma role na conta B que confie na role da Lambda

<details><summary>Resposta</summary>

**D.** Credenciais temporárias. **A** e **C** usam credencial fixa. **B** não existe no DynamoDB.
</details>

**3.** Uma aplicação precisa criptografar arquivos de 50 MB antes de enviar ao S3, usando KMS. Qual a abordagem?

A. `GenerateDataKey` e criptografia local
B. Chamar `Encrypt` com o arquivo
C. Aumentar a quota do `Encrypt`
D. Usar SSE-S3

<details><summary>Resposta</summary>

**A.** Envelope encryption. **B** tem limite de 4 KB. **C** não muda o tamanho. **D** cifra depois do envio.
</details>

**4.** A senha do banco deve mudar a cada 30 dias, automaticamente. Qual é a solução com MENOR esforço?

A. Parameter Store com SecureString e cron em EC2
B. Variável de ambiente criptografada
C. Secrets Manager com rotação automática
D. Arquivo criptografado no S3

<details><summary>Resposta</summary>

**C.** Nativo. **A** exige script. **B** e **D** não giram nada.
</details>

**5.** Uma role tem policy com `s3:*`, mas um permissions boundary que só permite `s3:GetObject`. O que ela pode fazer?

A. Tudo no S3
B. Apenas `s3:GetObject`
C. Nada
D. Tudo, exceto apagar

<details><summary>Resposta</summary>

**B.** Vale a interseção entre a policy e o teto.
</details>

**6.** Uma empresa quer guardar 300 configurações não sensíveis e algumas senhas sem rotação, organizadas por ambiente e com o MENOR custo. O que usar?

A. Secrets Manager
B. DynamoDB
C. Constantes no código
D. Parameter Store Standard, com hierarquia e SecureString

<details><summary>Resposta</summary>

**D.** Grátis no Standard e organizado por caminho. **A** é pago por segredo. **B** exige código próprio. **C** é inseguro.
</details>

**7.** Uma equipe quer ativar um recurso novo aos poucos, sem novo deploy, com rollback automático se um alarme disparar. O que usar?

A. AWS AppConfig
B. Parameter Store
C. Variáveis de ambiente da Lambda
D. Secrets Manager

<details><summary>Resposta</summary>

**A.** Rollout gradual, validação e rollback. As outras guardam valores, mas não fazem rollout.
</details>

**8.** Um chatbot no Bedrock deve **continuar respondendo**, mas sem mostrar e-mails e telefones na saída. O que configurar?

A. Denied topics
B. Sensitive information filter em modo Block
C. Sensitive information filter em modo Mask
D. Word filter

<details><summary>Resposta</summary>

**C.** Troca por `{EMAIL}` e segue. **B** recusaria a resposta. **A** trata assuntos. **D** trata palavras exatas.
</details>

**9.** Auditores encontraram CPFs nos logs de invocação do Bedrock, embora o guardrail mascare PII. Por quê?

A. O guardrail está com defeito
B. Os logs registram a entrada original, sem alteração
C. O CloudTrail grava os prompts
D. O modelo foi treinado com os dados

<details><summary>Resposta</summary>

**B.** Proteja o log com data protection, KMS e IAM. **C** é falso: CloudTrail registra a chamada, não a conversa. **D** é falso.
</details>

**10.** Uma aplicação em subnets privadas, sem internet, deve chamar modelos do Bedrock. O que criar?

A. Gateway endpoint para o Bedrock
B. Internet gateway
C. VPC peering
D. Interface endpoint `bedrock-runtime`

<details><summary>Resposta</summary>

**D.** Gateway endpoint existe só para S3 e DynamoDB. **B** expõe à internet. **C** liga VPCs.
</details>

**11.** Um agente de IA pode emitir reembolsos. Valores altos exigem controle. **(Escolha 2)**

A. Exigir aprovação humana antes da ação
B. Escrever no prompt "não faça reembolsos altos"
C. Aplicar uma política de autorização sobre as chamadas de ferramenta, fora do modelo
D. Aumentar o MaxTokens
E. Dar acesso de administrador para evitar erros

<details><summary>Resposta</summary>

**A e C.** São controles fora do modelo. **B** pode ser burlado por prompt injection. **D** não tem relação. **E** fere o least privilege.
</details>

**12.** Um JWT do Cognito precisa incluir o código do tenant do usuário. Como fazer?

A. Trigger pre sign-up
B. Alterar o JWT no front-end
C. Trigger pre token generation
D. Identity Pool

<details><summary>Resposta</summary>

**C.** Permite ajustar os claims antes da emissão. **A** roda no cadastro. **B** invalida a assinatura. **D** entrega credenciais.
</details>

**13.** Uma conta parceira precisa decifrar dados com a sua chave KMS. **(Escolha 2)**

A. Usar a chave `aws/s3`
B. Permitir a conta parceira na key policy de uma customer managed key
C. Exportar a chave KMS
D. Dar `kms:Decrypt` à role na conta parceira
E. Enviar a data key em texto puro por e-mail

<details><summary>Resposta</summary>

**B e D.** Allow dos dois lados. **A** não é compartilhável. **C** não é possível com chaves comuns do KMS. **E** é inseguro.
</details>

**14.** Suporte deve ler os logs da aplicação, mas sem ver números de cartão. Um pequeno time de segurança precisa ver tudo. **(Escolha 2)**

A. Criar data protection policy no log group
B. Desligar os logs
C. Tornar os logs públicos
D. Conceder `logs:Unmask` somente ao time de segurança
E. Conceder `logs:Unmask` ao suporte

<details><summary>Resposta</summary>

**A e D.** Mascara para todos, menos para quem tem a permissão.
</details>

**15.** Uma API pública sofre tentativas de SQL injection. Como bloquear antes de chegar ao código?

A. Security group
B. AWS WAF associado à API REST
C. KMS
D. Cognito

<details><summary>Resposta</summary>

**B.** Inspeciona o conteúdo HTTP. **A** só vê IP e porta. **C** cifra. **D** autentica.
</details>

**Meu resultado:** ____ / 15

---

# 🧠 RESUMO DE 1 MINUTO

| Pergunta | Resposta |
|---|---|
| Quem pode assumir a role? | Trust policy |
| AssumeRole: duração? | 15 min a 12 h, padrão 1 h |
| Role chaining? | 1 h |
| IAM user com MFA na CLI? | GetSessionToken |
| Login no app? | User Pool |
| Credencial AWS para o app? | Identity Pool |
| Token com dados do usuário / para autorizar? | ID / access |
| Encrypt do KMS? | 4 KB |
| Dado grande? | GenerateDataKey (envelope) |
| Exclusão de chave? | 7 a 30 dias |
| Compartilhar chave com outra conta? | Customer managed |
| Rotação de senha? | Secrets Manager |
| Configuração barata e hierárquica? | Parameter Store |
| Feature flag com rollback? | AppConfig |
| HTTPS público / interno? | ACM / Private CA |
| Mascarar log? | Data protection + `logs:Unmask` |
| SQL injection? | WAF |
| Filtrar entrada e saída de IA? | Bedrock Guardrails |
| PII e continuar? | Mask |
| Bedrock privado? | Interface endpoint `bedrock-runtime` |
| Isolar sessão de agente? | AgentCore Runtime (microVM) |
| Autorizar ferramentas? | AgentCore Policy no Gateway |
| Ação sensível de agente? | Human-in-the-loop |
| Log de prompts? | Desligado por padrão, guarda o original |

## ✍️ O que errei hoje e preciso rever amanhã

| Tema | O que pensei | O certo | Palavra que ignorei |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

---

## Links oficiais consultados

- [Avaliação de policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) · [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) · [GetSessionToken](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetSessionToken.html)
- Cognito: [Access token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html) · [Refresh token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html) · [Identity pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity.html)
- KMS: [Encrypt](https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html) · [Rotação](https://docs.aws.amazon.com/kms/latest/APIReference/API_EnableKeyRotation.html) · [Exclusão](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html)
- [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_limits.html) · [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-advanced-parameters.html) · [AppConfig](https://docs.aws.amazon.com/appconfig/latest/userguide/what-is-appconfig.html) · [ACM](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate-characteristics.html) · [Mascarar logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/mask-sensitive-log-data.html)
- Bedrock: [Acesso a modelos](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) · [Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html) · [Prompt attack](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html) · [PII](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html) · [Invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html) · [VPC endpoints](https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html) · [FAQ](https://aws.amazon.com/bedrock/faqs/)
- AgentCore: [Visão geral](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) · [Sessões](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html) · [Policy](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html) · [Confirmação do usuário](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html)
