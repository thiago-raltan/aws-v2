# Simulado 09 — Amazon Cognito

**Nível:** médio a difícil · **Questões:** 8 · **Tempo:** 16 minutos · **Meta:** 7 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [09-cognito.resposta.md](09-cognito.resposta.md).

---

## Questão 1

Uma REST API usa Cognito authorizer. Depois que a equipe configurou o scope `pedidos/ler` no método, as chamadas com ID token passaram a receber 401. O que corrigir?

- **A.** Trocar o authorizer por um Identity Pool
- **B.** Enviar o access token, que é o que contém os scopes
- **C.** Adicionar o scope como atributo do usuário no User Pool
- **D.** Enviar o refresh token no header `Authorization`

**Minha resposta:** 

---

## Questão 2

Um usuário foi retirado do grupo `admin` no User Pool, mas continua acessando rotas administrativas por quase uma hora. A API valida o JWT localmente. Por quê?

- **A.** O token já emitido ainda traz o grupo e vale até expirar
- **B.** Grupos só são removidos quando o usuário troca a senha
- **C.** O refresh token mantém o grupo para sempre
- **D.** O User Pool demora até 24 horas para replicar a mudança de grupos

**Minha resposta:** 

---

## Questão 3

Uma policy de Identity Pool deve limitar cada usuário à própria pasta no S3. O backend grava as pastas com o `sub` do User Pool, e a policy usa `${cognito-identity.amazonaws.com:sub}`. Os usuários recebem `AccessDenied`. Por quê?

- **A.** O S3 não aceita as credenciais temporárias emitidas pelo Identity Pool
- **B.** O bucket precisa ser público para o Cognito
- **C.** Policies de Identity Pool não aceitam variáveis
- **D.** A variável traz o ID do Identity Pool, não o `sub` do User Pool

**Minha resposta:** 

---

## Questão 4

Uma SPA em JavaScript vai fazer login com o Cognito. Qual configuração do app client é a mais segura?

- **A.** Implicit grant, sem client secret
- **B.** Authorization code com PKCE, sem client secret
- **C.** Authorization code com o client secret no JavaScript
- **D.** Client credentials com scopes de leitura

**Minha resposta:** 

---

## Questão 5

O trigger post confirmation grava o usuário em um CRM externo que leva 8 segundos. Os cadastros começaram a falhar. Qual é a melhor solução?

- **A.** Mover a lógica para o trigger pre sign-up
- **B.** Aumentar o timeout da Lambda para 30 segundos
- **C.** Enviar para uma fila SQS e gravar no CRM depois
- **D.** Ativar provisioned concurrency na Lambda do trigger

**Minha resposta:** 

---

## Questão 6

Um app móvel precisa de login por e-mail, chamadas a uma API protegida e upload direto no S3 com credenciais AWS. O que usar? **(Escolha 2)**

- **A.** Só o User Pool, usando o ID token para assinar no S3
- **B.** Uma API key embutida no app para o S3
- **C.** Cognito Identity Pool para as credenciais do S3
- **D.** Um IAM user por usuário do app
- **E.** Cognito User Pool para o login e os tokens da API

**Minha resposta:** 

---

## Questão 7

Somente e-mails `@empresa.com` podem se cadastrar, e a recusa deve ocorrer **antes** de a conta ser criada. Qual trigger usar?

- **A.** Pre authentication
- **B.** Pre token generation
- **C.** Pre sign-up
- **D.** Post confirmation

**Minha resposta:** 

---

## Questão 8

O mesmo app client do User Pool é usado pelo site, com authorization code. A equipe tenta ativar nele também o client credentials para um job noturno e não consegue. O que fazer?

- **A.** Criar outro app client, com secret, para o job
- **B.** Ativar o implicit grant no app client atual
- **C.** Usar o refresh token de um administrador no job
- **D.** Criar outro User Pool só para o job

**Minha resposta:** 

---

**Terminou?** Confira em [09-cognito.resposta.md](09-cognito.resposta.md).
