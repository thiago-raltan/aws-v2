# Simulado 10 — KMS, Secrets Manager, Parameter Store, AppConfig e ACM

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [10-kms-segredos.resposta.md](10-kms-segredos.resposta.md).

---

## Questão 1

Um administrador retirou da key policy o bloco que dá acesso à própria conta (`:root`). Uma role com `kms:Decrypt` na IAM policy parou de decifrar. Por quê?

- **A.** A chave foi desativada automaticamente
- **B.** A IAM policy precisa usar `kms:*` quando a key policy muda
- **C.** O usuário root precisa aprovar cada operação da chave
- **D.** Sem esse bloco, as IAM policies deixam de valer para a chave

**Minha resposta:** 

---

## Questão 2

Um serviço cria pacotes que serão cifrados dias depois por **outro** componente. Ele precisa guardar uma data key cifrada, sem nunca ver a chave em texto puro. Qual API?

- **A.** `GenerateDataKeyWithoutPlaintext`
- **B.** `GenerateRandom`
- **C.** `Encrypt` com uma chave criada pelo serviço
- **D.** `GenerateDataKey`

**Minha resposta:** 

---

## Questão 3

Uma aplicação cifra um token com o encryption context `{"tenant": "A"}`. Ao decifrar sem informar contexto, recebe `InvalidCiphertextException`. O que está acontecendo?

- **A.** A chave foi rotacionada e perdeu o material antigo
- **B.** O token passou do limite de 4 KB
- **C.** O mesmo contexto usado para cifrar é exigido para decifrar
- **D.** O contexto precisa ser guardado em segredo no Secrets Manager

**Minha resposta:** 

---

## Questão 4

O código lê um parâmetro SecureString e recebe um texto cifrado, sem erro. O que falta?

- **A.** Mudar o parâmetro para o tipo String
- **B.** Pedir a leitura com `WithDecryption = true`
- **C.** Mudar o parâmetro para o tier Advanced
- **D.** Adicionar `ssm:GetParametersByPath` à role

**Minha resposta:** 

---

## Questão 5

Durante a rotação da senha do RDS no Secrets Manager, a aplicação tem falhas de login por alguns instantes. É preciso alta disponibilidade na rotação. Qual estratégia usar?

- **A.** Rotação com um único usuário, mais frequente
- **B.** Desativar a rotação e usar uma senha mais longa
- **C.** Rotação com usuários alternados
- **D.** Guardar a senha no Parameter Store e girar à mão

**Minha resposta:** 

---

## Questão 6

Uma aplicação cifra dados em `us-east-1` e os replica para `sa-east-1`, onde precisam ser decifrados **sem chamadas entre regiões**. O que usar?

- **A.** A chave AWS managed do serviço, que é global
- **B.** Um alias com o mesmo nome nas duas regiões
- **C.** Copiar a key policy para uma chave nova em `sa-east-1`
- **D.** Chave KMS multi-Region, com réplica em `sa-east-1`

**Minha resposta:** 

---

## Questão 7

Uma equipe emitiu um certificado no ACM em `sa-east-1`, mas ele não aparece na lista ao configurar o domínio próprio no CloudFront. O que fazer?

- **A.** Emitir o certificado em `us-east-1`
- **B.** Exportar o certificado e instalá-lo no bucket S3
- **C.** Esperar a replicação do certificado entre regiões
- **D.** Emitir o certificado na AWS Private CA

**Minha resposta:** 

---

## Questão 8

Um limite de crédito é lido de uma variável de ambiente da Lambda. O negócio quer alterá-lo várias vezes ao dia, com validação do valor, liberação gradual e retorno automático se houver alarme. O que usar?

- **A.** Secrets Manager com rotação
- **B.** AWS AppConfig
- **C.** Parameter Store com o tier Advanced
- **D.** Novas versões da Lambda com alias e pesos

**Minha resposta:** 

---

## Questão 9

Antes de apagar uma chave KMS antiga, a equipe quer ter certeza de que ninguém a usa e poder voltar atrás. Quais ações? **(Escolha 2)**

- **A.** Agendar a exclusão com espera de 1 dia
- **B.** Consultar no CloudTrail o uso recente da chave
- **C.** Desativar a chave e observar os erros antes de agendar a exclusão
- **D.** Apagar o alias, o que também apaga a chave
- **E.** Apagar a chave e recriá-la com o mesmo nome, se preciso

**Minha resposta:** 

---

## Questão 10

Uma aplicação cifra 3 milhões de registros por hora chamando `GenerateDataKey` para cada um e sofre throttling do KMS. Qual mudança reduz mais as chamadas, aceitando reutilizar chaves por um curto período?

- **A.** Usar data key caching no AWS Encryption SDK
- **B.** Trocar `GenerateDataKey` por `Encrypt`
- **C.** Ativar S3 Bucket Keys
- **D.** Criar dez chaves KMS e alternar entre elas

**Minha resposta:** 

---

**Terminou?** Confira em [10-kms-segredos.resposta.md](10-kms-segredos.resposta.md).
