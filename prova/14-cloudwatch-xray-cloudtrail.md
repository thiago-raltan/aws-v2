# Simulado 14 — CloudWatch, X-Ray e CloudTrail

**Nível:** médio a difícil · **Questões:** 10 · **Tempo:** 20 minutos · **Meta:** 8 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [14-cloudwatch-xray-cloudtrail.resposta.md](14-cloudwatch-xray-cloudtrail.resposta.md).

---

## Questão 1

A conta de métricas customizadas do CloudWatch disparou. O código envia métricas em EMF com `requestId` e `ambiente` como dimensions. O que corrigir?

- **A.** Trocar o EMF por `PutMetricData`
- **B.** Enviar as métricas em alta resolução
- **C.** Tirar `requestId` das dimensions
- **D.** Reduzir a retenção do log group

**Minha resposta:** 

---

## Questão 2

Um alarme de erros fica quase sempre em `INSUFFICIENT_DATA`, porque a métrica só é enviada quando há erro. A equipe quer que a falta de dados seja considerada normal. O que configurar?

- **A.** Tratar dados ausentes como `notBreaching`
- **B.** Tratar dados ausentes como `ignore`
- **C.** Aumentar o período do alarme para 24 horas
- **D.** Tratar dados ausentes como `breaching`

**Minha resposta:** 

---

## Questão 3

Às 15h, a equipe criou um metric filter para contar "TIMEOUT" nos logs. O gráfico não mostra os erros que ocorreram pela manhã. Como saber quantos foram?

- **A.** Consultar os logs da manhã com o Logs Insights
- **B.** Ativar detailed monitoring no log group
- **C.** Esperar 24 horas até o filtro reprocessar os logs
- **D.** Recriar o metric filter com data inicial às 8h

**Minha resposta:** 

---

## Questão 4

Clientes reclamam de lentidão, mas o alarme de latência **média**, de 200 ms, nunca dispara. Qual mudança revela o problema?

- **A.** Usar a latência mínima no alarme
- **B.** Reduzir o limite da média para 150 ms
- **C.** Usar o percentil p99 da latência no alarme
- **D.** Usar a soma das latências no alarme

**Minha resposta:** 

---

## Questão 5

Um alarme dispara a cada pico isolado de CPU de 1 minuto e cansa a equipe. Ele deve disparar só se 3 dos últimos 5 minutos estiverem altos. O que configurar?

- **A.** Evaluation periods = 5 e datapoints to alarm = 5
- **B.** Um período de 5 minutos com 1 ponto
- **C.** Evaluation periods = 3 e datapoints to alarm = 3
- **D.** Evaluation periods = 5 e datapoints to alarm = 3

**Minha resposta:** 

---

## Questão 6

A equipe quer registrar no X-Ray todas as requisições de `/checkout`, mas só uma pequena parte das demais. O que fazer?

- **A.** Adicionar `checkout` como metadata nos segmentos
- **B.** Criar uma regra de sampling para `/checkout`
- **C.** Criar um grupo do X-Ray com o filtro `/checkout`
- **D.** Adicionar `checkout` como annotation nos segmentos

**Minha resposta:** 

---

## Questão 7

Um serviço no ECS Fargate usa o X-Ray, mas nenhum trace aparece. O que verificar? **(Escolha 2)**

- **A.** Se a task role permite `xray:PutTraceSegments`
- **B.** Se há um coletor (daemon, CloudWatch agent ou ADOT) como sidecar na task
- **C.** Se o CloudTrail está com data events ativos
- **D.** Se a execution role permite ler imagens do ECR
- **E.** Se os logs estão em formato EMF

**Minha resposta:** 

---

## Questão 8

Um arquivo confidencial foi baixado de um bucket S3 ontem. O CloudTrail está com a configuração padrão, e a busca pelo `GetObject` não encontra nada. Por quê?

- **A.** O CloudTrail só guarda eventos por 24 horas
- **B.** Data events não são registrados por padrão
- **C.** O evento só aparece no CloudWatch Metrics
- **D.** O CloudTrail não registra chamadas feitas ao S3

**Minha resposta:** 

---

## Questão 9

Os logs de uma aplicação devem chegar a um domínio do OpenSearch em quase tempo real. O que usar no CloudWatch Logs?

- **A.** Metric filter
- **B.** Export para o S3
- **C.** Consulta agendada do Logs Insights
- **D.** Subscription filter

**Minha resposta:** 

---

## Questão 10

Um sistema precisa detectar em cerca de 10 segundos a queda de uma métrica de negócio enviada pela aplicação. O que é necessário?

- **A.** Publicar em alta resolução e criar um alarme com período de 10 s
- **B.** Publicar em alta resolução e criar um alarme com período de 60 s
- **C.** Publicar a métrica padrão e criar um alarme com período de 10 s
- **D.** Ativar detailed monitoring na instância

**Minha resposta:** 

---

**Terminou?** Confira em [14-cloudwatch-xray-cloudtrail.resposta.md](14-cloudwatch-xray-cloudtrail.resposta.md).
