# Simulado 12 — CloudFormation, SAM e CDK

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [12-cloudformation-sam-cdk.resposta.md](12-cloudformation-sam-cdk.resposta.md).

---

## Questão 1

Um template usa `Resource: !Ref MinhaFila` em uma IAM policy, e a criação falha porque o recurso da policy é inválido. `MinhaFila` é uma fila SQS. O que corrigir?

- **A.** Adicionar `DependsOn: MinhaFila`
- **B.** Usar `!ImportValue MinhaFila`
- **C.** Usar `!Sub "${MinhaFila}"`
- **D.** Usar `!GetAtt MinhaFila.Arn`

**Minha resposta:** 

---

## Questão 2

Um custom resource com Lambda fica em `CREATE_IN_PROGRESS` por muito tempo até falhar. O log mostra que a função terminou sem erro. Qual é a causa?

- **A.** O custom resource só funciona em nested stacks
- **B.** A função precisa ser invocada de forma síncrona pelo template
- **C.** A função não enviou a resposta à `ResponseURL`
- **D.** O template precisa de `CAPABILITY_AUTO_EXPAND`

**Minha resposta:** 

---

## Questão 3

A detecção de drift mostra que alguém mudou à mão a memória de uma Lambda. A equipe executa um update comum com o **mesmo** template e recebe "No updates are to be performed". Por quê?

- **A.** O update não pode mudar a memória da Lambda
- **B.** O update compara só os templates, não o recurso real
- **C.** A stack está com termination protection
- **D.** A detecção de drift já corrigiu a memória quando mostrou a diferença

**Minha resposta:** 

---

## Questão 4

A stack `rede` exporta o ID da VPC, usado pela stack `app` com `ImportValue`. A equipe tenta mudar esse Export e recebe erro. Qual é o caminho correto?

- **A.** Executar o update da stack `rede` com `--disable-rollback`
- **B.** Apagar a stack `rede` e criá-la de novo
- **C.** Retirar antes o `ImportValue` da stack `app`
- **D.** Transformar as duas em um StackSet

**Minha resposta:** 

---

## Questão 5

Após `cdk destroy`, a tabela DynamoDB criada por um construct L2 continua na conta. Era um ambiente de testes. O que explicaria isso?

- **A.** O `cdk destroy` só apaga os recursos da conta de bootstrap
- **B.** A removal policy padrão de recursos com dados costuma ser RETAIN
- **C.** Faltou executar `cdk synth` antes do destroy
- **D.** Tabelas do DynamoDB não podem ser apagadas pelo CloudFormation

**Minha resposta:** 

---

## Questão 6

Uma equipe quer impedir que um update acidental substitua o banco de produção, mas ainda precisa atualizar os outros recursos da stack. O que usar?

- **A.** Stack policy negando a substituição desse recurso
- **B.** `DependsOn` em todos os outros recursos
- **C.** Termination protection na stack
- **D.** `DeletionPolicy: Retain` no banco

**Minha resposta:** 

---

## Questão 7

O pipeline gera `app.zip` com o mesmo nome a cada build e atualiza a stack do CloudFormation com o mesmo template. A Lambda continua com o código antigo. Qual solução é a mais adequada?

- **A.** Ativar drift detection na stack
- **B.** Apagar e recriar a stack a cada deploy, para forçar o código novo
- **C.** Aumentar a frequência dos updates da stack
- **D.** Usar um `S3Key` diferente a cada build, por parâmetro

**Minha resposta:** 

---

## Questão 8

Um template deve criar um alarme somente em produção e usar tamanhos diferentes de instância por ambiente, já conhecidos. Quais seções usar? **(Escolha 2)**

- **A.** `Metadata`, para definir valores por ambiente
- **B.** `Mappings`, para o tamanho por ambiente
- **C.** `Transform`, para ligar ou desligar recursos
- **D.** `Outputs`, para escolher o tamanho
- **E.** `Conditions`, para criar o alarme só em produção

**Minha resposta:** 

---

## Questão 9

Uma equipe usa `sam sync --watch` em desenvolvimento e quer usar o mesmo comando no pipeline de produção, por ser mais rápido. Qual é a melhor orientação?

- **A.** Usar `sam deploy` no pipeline de produção
- **B.** Usar `sam sync --watch` com aprovação manual antes
- **C.** Usar `sam build` em produção, que já publica
- **D.** Usar `sam local start-api` em produção

**Minha resposta:** 

---

## Questão 10

Um projeto CDK publica bem em `us-east-1`. Ao publicar a mesma stack em `sa-east-1`, na mesma conta, falha porque faltam recursos de apoio. O que fazer?

- **A.** Executar `cdk bootstrap` para a conta em `sa-east-1`
- **B.** Executar `cdk synth` com a região nova
- **C.** Copiar o bucket de assets de `us-east-1` para `sa-east-1`
- **D.** Trocar os constructs L2 por L1

**Minha resposta:** 

---

**Terminou?** Confira em [12-cloudformation-sam-cdk.resposta.md](12-cloudformation-sam-cdk.resposta.md).
