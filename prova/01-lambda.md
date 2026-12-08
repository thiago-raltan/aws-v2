# Simulado 01 — AWS Lambda

**Nível:** médio a difícil · **Questões:** 12 · **Tempo:** 24 minutos · **Meta:** 10 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [01-lambda.resposta.md](01-lambda.resposta.md).

---

## Questão 1

Um upload em massa de 2.000 arquivos no S3 aciona uma Lambda com reserved concurrency de 10. A métrica Throttles dispara, mas horas depois todos os arquivos foram processados, sem erro. Por quê?

- **A.** A DLQ da função reprocessou sozinha os eventos que sofreram throttling
- **B.** O S3 reenviou cada notificação até receber uma resposta de sucesso
- **C.** A Lambda guardou os eventos na fila interna e tentou de novo por até 6 horas
- **D.** As 2 tentativas automáticas foram suficientes para processar os 2.000 arquivos

**Minha resposta:** 

---

## Questão 2

Uma API chama a Lambda pelo ARN `...:function:pedidos`. A equipe configurou provisioned concurrency de 50 no alias `prod`, mas os cold starts continuam. O que corrigir?

- **A.** Aumentar a provisioned concurrency para 100
- **B.** Apontar a integração da API para o ARN do alias `prod`
- **C.** Configurar também reserved concurrency de 50
- **D.** Aplicar a provisioned concurrency diretamente em `$LATEST`

**Minha resposta:** 

---

## Questão 3

A versão 5 da função está em produção pelo alias `prod`. Um desenvolvedor altera uma variável de ambiente no console, mas a produção continua com o valor antigo. O que fazer?

- **A.** Esperar os ambientes de execução antigos expirarem
- **B.** Editar a variável de ambiente diretamente na versão 5
- **C.** Publicar uma nova versão e apontar o alias `prod` para ela
- **D.** Reiniciar a função com reserved concurrency igual a 0

**Minha resposta:** 

---

## Questão 4

Uma fila SQS aciona uma Lambda que grava em um banco com limite de 40 conexões. Com reserved concurrency de 40, muitas mensagens vão para a DLQ sem nunca terem sido processadas. Qual é a melhor correção?

- **A.** Definir maximum concurrency de 40 no event source mapping
- **B.** Configurar uma DLQ também na própria função
- **C.** Trocar por provisioned concurrency de 40
- **D.** Aumentar o `maxReceiveCount` da fila para 100, para tolerar o throttling

**Minha resposta:** 

---

## Questão 5

Uma função acumula linhas em uma `static List<string>` e grava um relatório no fim. Em produção, alguns relatórios trazem linhas de execuções anteriores. Qual é a causa?

- **A.** Duas invocações rodaram ao mesmo tempo no mesmo ambiente de execução
- **B.** O `/tmp` foi compartilhado entre ambientes diferentes
- **C.** A Lambda repetiu o evento por causa de um erro de rede
- **D.** O ambiente foi reaproveitado com a lista ainda na memória

**Minha resposta:** 

---

## Questão 6

Com 1 GB de memória, uma função dura 10 s. Com 2 GB, dura 4 s. Considerando só o custo de duração, o que é verdade?

- **A.** Com 2 GB custa menos, pois consome 8 GB-s em vez de 10 GB-s
- **B.** Com 2 GB custa o dobro, porque a memória dobrou
- **C.** Com 1 GB custa menos, porque só a memória define o preço
- **D.** O custo é igual, porque o total de trabalho não mudou

**Minha resposta:** 

---

## Questão 7

Um serviço .NET invoca uma Lambda com `RequestResponse`. A função lança uma exceção, mas o serviço recebe status 200 e segue como se tudo estivesse certo. O que corrigir no chamador?

- **A.** Verificar o campo `FunctionError` da resposta
- **B.** Configurar um destination de falha na função
- **C.** Trocar o tipo de invocação para `Event`
- **D.** Tratar `TooManyRequestsException` no chamador

**Minha resposta:** 

---

## Questão 8

Uma Lambda em subnets privadas, sem NAT, precisa ler um segredo do Secrets Manager e recebe timeout. A execution role está correta. O que é necessário? **(Escolha 2)**

- **A.** Mover a função para uma subnet pública
- **B.** Liberar a porta 443 no security group do endpoint para a função
- **C.** Adicionar `secretsmanager:*` à execution role
- **D.** Criar um interface VPC endpoint para o Secrets Manager
- **E.** Criar um gateway VPC endpoint para o Secrets Manager

**Minha resposta:** 

---

## Questão 9

Uma Lambda redimensiona imagens e grava o resultado no mesmo bucket que a aciona. O custo explodiu. Quais ações, cada uma sozinha, resolvem a causa? **(Escolha 2)**

- **A.** Ativar versionamento no bucket
- **B.** Filtrar a notificação pelo prefixo de entrada e gravar em outro prefixo
- **C.** Gravar as imagens prontas em outro bucket
- **D.** Reduzir as retentativas assíncronas para 0
- **E.** Aumentar a memória para terminar mais rápido

**Minha resposta:** 

---

## Questão 10

Uma equipe ativou SnapStart em uma função .NET, mas nos testes pelo console, em `$LATEST`, o cold start não mudou. Qual é o motivo?

- **A.** SnapStart precisa de `/tmp` configurado acima de 512 MB
- **B.** SnapStart exige provisioned concurrency ativa na mesma versão
- **C.** SnapStart só funciona com runtimes Java
- **D.** SnapStart só atua em versões publicadas

**Minha resposta:** 

---

## Questão 11

A conta tem o limite padrão de 1.000 execuções simultâneas. Uma equipe tenta reservar 950 para uma única função e recebe erro. Por quê?

- **A.** Reserved concurrency é limitada a 500 por função
- **B.** A Lambda mantém 100 unidades sem reserva para as demais funções
- **C.** A função precisa estar em uma VPC para reservar concorrência
- **D.** É preciso ativar provisioned concurrency antes de reservar

**Minha resposta:** 

---

## Questão 12

Uma função lê uma fila SQS com timeout de 2 minutos. O visibility timeout da fila é de 2 minutos e não há janela de lote. Em picos, há mensagens duplicadas. Qual valor a AWS recomenda para o visibility timeout?

- **A.** O máximo, de 12 horas
- **B.** Pelo menos 12 minutos
- **C.** Pelo menos 4 minutos
- **D.** Exatamente 2 minutos, igual ao da função

**Minha resposta:** 

---

**Terminou?** Confira em [01-lambda.resposta.md](01-lambda.resposta.md).
