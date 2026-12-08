# Simulado 03 — Amazon S3 e CloudFront

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [03-s3-cloudfront.resposta.md](03-s3-cloudfront.resposta.md).

---

## Questão 1

Uma role tem apenas `s3:GetObject` em `arn:aws:s3:::docs/*`. Ao pedir um objeto que não existe, a aplicação recebe 403 em vez de 404. Por quê?

- **A.** Sem `s3:ListBucket`, o S3 não revela se o objeto existe
- **B.** O Block Public Access transforma o 404 em 403
- **C.** A role também precisa de `s3:GetObjectVersion`
- **D.** O S3 sempre devolve 403 para objetos inexistentes

**Minha resposta:** 

---

## Questão 2

Um navegador envia um arquivo por presigned URL (PUT) e recebe `SignatureDoesNotMatch`. O mesmo link funciona em outro cliente. O backend definiu `ContentType = "application/pdf"` ao gerar a URL. Qual é a causa mais provável?

- **A.** A role que assinou não tem `s3:PutObject`
- **B.** O bucket não tem uma regra de CORS que permita o método PUT
- **C.** O navegador enviou um `Content-Type` diferente
- **D.** A URL expirou antes do envio

**Minha resposta:** 

---

## Questão 3

Uma distribuição CloudFront com OAC lê um bucket privado. Após mudar os objetos para SSE-KMS com customer managed key, os usuários recebem 403. A bucket policy está correta. O que falta?

- **A.** Permitir o CloudFront na key policy do KMS
- **B.** Tornar a chave KMS pública para os usuários finais
- **C.** Voltar a usar OAI no lugar de OAC
- **D.** Criar um certificado no ACM em us-east-1

**Minha resposta:** 

---

## Questão 4

O bucket tem criptografia padrão SSE-KMS, mas auditores encontraram objetos novos com SSE-S3. Como isso é possível, e como impedir?

- **A.** A criptografia padrão demora 24 h para valer. Aguarde
- **B.** O cliente pediu SSE-S3 no header. Crie um Deny na bucket policy
- **C.** A chave KMS foi rotacionada. Desative a rotação
- **D.** O S3 troca para SSE-S3 em objetos pequenos. Aumente o tamanho mínimo

**Minha resposta:** 

---

## Questão 5

Um bucket com versioning ligado teve um arquivo "apagado" por engano, sem informar o ID da versão. Como recuperá-lo da forma mais simples?

- **A.** Restaurar o objeto a partir do Glacier
- **B.** Apagar o delete marker do objeto
- **C.** Desativar o versioning para o arquivo reaparecer
- **D.** Abrir um chamado para a AWS recuperar o objeto

**Minha resposta:** 

---

## Questão 6

O upload por presigned URL funciona no `curl`, mas falha no navegador com erro no preflight `OPTIONS`. O que configurar?

- **A.** Uma regra de CORS no API Gateway que gera a URL
- **B.** Uma presigned URL com validade maior
- **C.** Uma bucket policy que permita `s3:PutObject` para todos
- **D.** Uma regra de CORS no bucket, com a origem do site e o método PUT

**Minha resposta:** 

---

## Questão 7

O cache hit ratio de uma distribuição CloudFront é de 4%. Todos os usuários veem o mesmo conteúdo, mas a cache policy inclui todos os cookies e o header `User-Agent`. O que fazer?

- **A.** Ativar o Transfer Acceleration no bucket de origem da distribuição
- **B.** Aumentar o TTL mínimo para 1 ano
- **C.** Retirar os cookies e o `User-Agent` da cache key
- **D.** Criar uma invalidation a cada hora

**Minha resposta:** 

---

## Questão 8

Um bucket versionado tem uma lifecycle rule que expira objetos após 30 dias, mas o armazenamento continua crescendo. Quais regras faltam? **(Escolha 2)**

- **A.** Ativar a replicação para outro bucket
- **B.** Expirar as versões não atuais (noncurrent)
- **C.** Abortar uploads multipart incompletos após alguns dias
- **D.** Trocar a criptografia para SSE-S3
- **E.** Ativar Object Lock nos objetos antigos

**Minha resposta:** 

---

## Questão 9

Uma equipe quer que cada upload no S3 envie uma mensagem para uma fila SQS **FIFO**, mas a configuração da notificação do bucket recusa a fila. Qual é a solução?

- **A.** Adicionar a fila à bucket policy do S3
- **B.** Ativar content-based deduplication na fila FIFO antes de configurar o bucket
- **C.** Retirar o sufixo `.fifo` do nome da fila
- **D.** Enviar os eventos ao EventBridge, com uma regra para a fila

**Minha resposta:** 

---

## Questão 10

Uma policy permite `s3:GetObject` e `s3:ListBucket` com `"Resource": "arn:aws:s3:::relatorios/*"`. Baixar funciona, mas listar dá `AccessDenied`. O que corrigir?

- **A.** Incluir o recurso `arn:aws:s3:::relatorios`
- **B.** Trocar o recurso para `arn:aws:s3:::relatorios/**`
- **C.** Trocar `s3:ListBucket` por `s3:ListAllMyBuckets`
- **D.** Adicionar `s3:GetBucketAcl` à policy

**Minha resposta:** 

---

**Terminou?** Confira em [03-s3-cloudfront.resposta.md](03-s3-cloudfront.resposta.md).
