# Respostas 03 — Amazon S3 e CloudFront

Abra só depois de responder o [03-s3-cloudfront.md](03-s3-cloudfront.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | A | C | A | B | B | D | C | B e C | D | A |

### 1. Resposta: A

- ✅ **A.** Com `s3:ListBucket` no bucket, a resposta passa a ser 404.
- ❌ **B.** Ele trata acesso público, não chamadas com role.
- ❌ **C.** Só é usada para ler versões específicas.
- ❌ **D.** Com permissão de listar, devolve 404.

> 🪤 **Onde o povo erra:** Ver 403 e sair procurando um Deny. Às vezes, o objeto **simplesmente não existe**.

### 2. Resposta: C

- ❌ **A.** O erro seria `AccessDenied`.
- ❌ **B.** O navegador bloquearia a chamada com erro de CORS, e não de assinatura.
- ✅ **C.** O header entrou na assinatura e precisa ser idêntico.
- ❌ **D.** O erro seria de expiração (`Request has expired`).

> 🪤 **Onde o povo erra:** Tratar todo problema de presigned URL como CORS. Leia o **nome do erro**: assinatura, expiração e permissão são diferentes.

### 3. Resposta: A

- ✅ **A.** O serviço precisa de `kms:Decrypt` para entregar o objeto.
- ❌ **B.** Os usuários não falam com o KMS. Quem decifra é o S3, em nome do CloudFront.
- ❌ **C.** O OAI é legado e não suporta SSE-KMS.
- ❌ **D.** Trata HTTPS com domínio próprio, não a leitura na origem.

> 🪤 **Onde o povo erra:** Conferir só a bucket policy. Com SSE-KMS há **duas portas**: S3 e KMS.

### 4. Resposta: B

- ❌ **A.** Ela não explica pedidos que chegam com SSE-S3 explícito.
- ✅ **B.** A criptografia padrão só vale quando o pedido não especifica outra. O Deny deve recusar uploads sem `aws:kms`.
- ❌ **C.** A rotação não muda o tipo de criptografia.
- ❌ **D.** Não existe essa troca por tamanho.

> 🪤 **Onde o povo erra:** Confundir **padrão** com **obrigatório**. Para obrigar, é preciso uma policy com Deny.

### 5. Resposta: B

- ❌ **A.** Ele não foi arquivado.
- ✅ **B.** A versão anterior volta a ser a atual.
- ❌ **C.** O versioning só pode ser suspenso, e isso não traz o arquivo de volta.
- ❌ **D.** Não é necessário: a versão continua no bucket.

> 🪤 **Onde o povo erra:** Achar que apagar em bucket versionado remove os dados. Só remove quando você informa o **ID da versão**.

### 6. Resposta: D

- ❌ **A.** O envio vai direto ao S3 e não passa pela API.
- ❌ **B.** A validade não afeta o preflight.
- ❌ **C.** Abre o bucket e não responde ao preflight.
- ✅ **D.** O navegador pergunta ao S3 se aquela origem pode chamar.

> 🪤 **Onde o povo erra:** Configurar CORS no lugar errado. Ele fica no serviço que **recebe** a chamada do navegador.

### 7. Resposta: C

- ❌ **A.** Acelera uploads de longe e não trata o cache.
- ❌ **B.** Cada combinação continua com a própria cópia.
- ✅ **C.** Eles não mudam a resposta. Menos variações na chave significam mais acertos.
- ❌ **D.** Esvazia o cache e reduz ainda mais os acertos.

> 🪤 **Onde o povo erra:** Pensar só em TTL. O vilão mais comum do cache hit baixo é a **cache key** com itens demais.

### 8. Resposta: B e C

- ❌ **A.** Dobra o armazenamento.
- ✅ **B.** A expiração comum só cria um delete marker. As versões antigas continuam cobradas.
- ✅ **C.** As partes enviadas ocupam espaço e não aparecem na listagem comum.
- ❌ **D.** Não muda o espaço usado.
- ❌ **E.** Impede a exclusão e aumenta o armazenamento.

> 🪤 **Onde o povo erra:** Achar que "expirar" em bucket versionado libera espaço. É preciso tratar as **versões antigas** à parte.

### 9. Resposta: D

- ❌ **A.** A bucket policy controla o acesso ao bucket, não o tipo de destino aceito.
- ❌ **B.** Não torna a fila um destino aceito.
- ❌ **C.** O sufixo é obrigatório em filas FIFO.
- ✅ **D.** As notificações diretas do S3 só aceitam fila standard.

> 🪤 **Onde o povo erra:** Supor que é falta de permissão. Aqui é um **destino não suportado** pela notificação direta.

### 10. Resposta: A

- ✅ **A.** Sem o `/*`, o ARN representa o bucket, e listar é uma ação sobre o bucket.
- ❌ **B.** O formato não passa a representar o bucket.
- ❌ **C.** Essa ação lista os buckets da conta.
- ❌ **D.** Lê a ACL e não permite listar objetos.

> 🪤 **Onde o povo erra:** Ler o ARN rápido demais. `bucket` e `bucket/*` são **recursos diferentes**.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Presigned URL | Signed URL do CloudFront | Direto no S3 × passa pelo cache |
| CORS | Permissão IAM | Regra do navegador × autorização da AWS |
| Criptografia padrão | Criptografia obrigatória | Configuração do bucket × Deny na policy |
| `arn:...:bucket` | `arn:...:bucket/*` | Listar × ler e gravar objetos |
| `SignatureDoesNotMatch` | `AccessDenied` | Pedido diferente do assinado × falta permissão |
| Expirar objeto | Expirar versão noncurrent | Cria delete marker × libera espaço |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 10 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 8?** Releia o tema em [dia-2.md](../dias/dia-2.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html>
- <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html>
- <https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html>
- <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html>
