# Simulado 11 — CodeBuild, CodeDeploy, CodePipeline e Beanstalk

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [11-cicd.resposta.md](11-cicd.resposta.md).

---

## Questão 1

No buildspec, os testes rodam em `build` e o `docker push` está em `post_build`. Um teste falhou, mas a imagem foi enviada ao ECR mesmo assim. Por quê, e como corrigir?

- **A.** O cache guardou a imagem anterior. Desative o cache
- **B.** As fases rodam em paralelo. Adicione uma dependência entre as duas
- **C.** O `post_build` roda mesmo após falha. Teste o status antes do push
- **D.** O CodeBuild ignora falhas de teste. Ative o modo privileged

**Minha resposta:** 

---

## Questão 2

Um deploy do CodeDeploy em EC2 falha em `ApplicationStop`. A equipe corrige o script no novo pacote, tenta de novo, e o erro continua igual. Por quê?

- **A.** O CodeDeploy mantém o AppSpec em cache por 24 horas
- **B.** O `ApplicationStop` usa o script da revisão já instalada
- **C.** O script precisa estar no `buildspec.yml`
- **D.** O hook `ApplicationStop` é reservado e não aceita scripts próprios

**Minha resposta:** 

---

## Questão 3

Um ambiente Beanstalk tem 8 instâncias e usa rolling with additional batch, com lote de 2. Quantas instâncias existem no pico do deploy e quantas atendem, no mínimo?

- **A.** 10 no pico, com pelo menos 6 atendendo
- **B.** 8 no pico, com pelo menos 6 atendendo
- **C.** 16 no pico, com pelo menos 8 atendendo
- **D.** 10 no pico, com pelo menos 8 atendendo

**Minha resposta:** 

---

## Questão 4

Uma aplicação web no Beanstalk gera PDFs que demoram 3 minutos e deixam as páginas lentas. Qual é a solução com menos esforço, mantendo o Beanstalk?

- **A.** Processar os pedidos em um worker environment
- **B.** Aumentar o timeout do load balancer para 5 minutos
- **C.** Criar um cron em cada instância web
- **D.** Trocar a política de deploy para immutable

**Minha resposta:** 

---

## Questão 5

Todos os eventos de um deploy do CodeDeploy aparecem como "Skipped" em uma instância EC2 nova, em uma subnet privada sem saída para a internet. Qual é a causa mais provável?

- **A.** A configuração de deploy é `AllAtOnce`
- **B.** O agent não consegue falar com o CodeDeploy
- **C.** O script `ValidateService` devolveu erro
- **D.** O AppSpec tem um erro de indentação

**Minha resposta:** 

---

## Questão 6

O CodeBuild precisa passar o número da versão gerada para uma ação posterior do CodePipeline, sem criar arquivo. Como fazer?

- **A.** Definir a variável com `export` no `post_build`
- **B.** Gravar a variável em `env/variables` durante o build
- **C.** Declarar a variável em `exported-variables`
- **D.** Usar o cache do CodeBuild para a próxima ação

**Minha resposta:** 

---

## Questão 7

Um build falha ao autenticar no CodeArtifact. Quais permissões a service role do CodeBuild precisa para obter o token? **(Escolha 2)**

- **A.** `secretsmanager:GetSecretValue`
- **B.** `ecr:GetAuthorizationToken`
- **C.** `iam:PassRole`
- **D.** `codeartifact:GetAuthorizationToken`
- **E.** `sts:GetServiceBearerToken`

**Minha resposta:** 

---

## Questão 8

Uma equipe vai usar blue/green no ECS com o CodeDeploy e tráfego de teste. O que precisa existir no load balancer?

- **A.** Dois load balancers, um para cada versão da aplicação
- **B.** Um target group por task em execução
- **C.** Um target group e duas task definitions
- **D.** Dois target groups e dois listeners

**Minha resposta:** 

---

## Questão 9

Um revisor tem acesso de leitura ao pipeline, mas o botão de aprovar a etapa manual falha por falta de permissão. Qual permissão mínima conceder?

- **A.** `codepipeline:PutApprovalResult` na ação de aprovação
- **B.** `sns:Publish` no tópico de notificação
- **C.** `codepipeline:StartPipelineExecution`
- **D.** `codepipeline:*` em todos os pipelines

**Minha resposta:** 

---

## Questão 10

Uma equipe adotou o Kiro e quer que toda sugestão siga as convenções do projeto (xUnit, Ports & Adapters), sem repetir isso em cada conversa. Qual recurso usar?

- **A.** Steering
- **B.** MCP
- **C.** Hooks
- **D.** Specs

**Minha resposta:** 

---

**Terminou?** Confira em [11-cicd.resposta.md](11-cicd.resposta.md).
