# DIA 8 — Revisão dirigida pelos seus erros

**Data:** 17/12/2026 · **Tempo:** cerca de 3 horas · Dia leve/moderado

| Bloco | Tempo |
|---|---|
| Diagnóstico do placar e das notas | 20 min |
| Domínio fraco 1 | 55 min |
| Pausa | 10 min |
| Domínio fraco 2 | 55 min |
| Flashcards e pegadinhas | 30 min |
| Registro do progresso | 10 min |

**Objetivo do dia:** você sai sabendo quais dois temas causaram mais erro e tendo explicado cada um em voz alta.

---

## 1. O que fazer agora

1. Abra [o placar dos simulados](../prova/00-placar.md).
2. Abra o caderno de erros dos Dias 1 a 7.
3. Separe os dois temas com mais erros de leitura ou conteúdo.
4. Não releia tudo. Use a tabela abaixo para escolher exatamente o que revisar.

| Domínio fraco | O que revisar |
|---|---|
| Development 30% | Lambda, DynamoDB, S3, API Gateway, mensageria, Step Functions |
| Security 26% | IAM, STS, Cognito, KMS, Secrets Manager, WAF |
| Testing and Deployment 22% | CodeBuild, CodeDeploy, CodePipeline, SAM, CDK, CloudFormation |
| Troubleshooting 22% | CloudWatch, X-Ray, CloudTrail, DLQ, throttling, métricas e traces |

## 2. Revisão dirigida

### Primeiro tema

1. Leia só tabelas, pegadinhas e resumo de 1 minuto do tema.
2. Refaça 5 questões erradas sem consultar o gabarito.
3. Depois da resposta, explique por que todas as alternativas erradas estão erradas.
4. Escreva uma frase curta que recupere o conceito.

### Segundo tema

Repita o mesmo processo. Não escolha um tema novo só porque ele parece fácil.

## 3. Flashcards obrigatórios

Pegue 8 flashcards dos seus erros e faça assim:

| Frente | Verso | Resultado |
|---|---|---|
| Palavra-chave do cenário | Serviço ou ação correta | Acertei / errei |
| Sintoma observado | Causa provável | Acertei / errei |
| Pergunta da prova | Restrição que decide | Acertei / errei |

Traga hoje pelo menos um item de cada tipo:

- `403` x `429` x `502` x `504`
- permissões IAM x resource policy
- fila x tópico x stream x regra de eventos
- métrica x trace x audit trail
- síncrono x assíncrono
- role de execução x role da aplicação
- custo x segurança x menor esforço operacional
- deploy imediato x canário x blue/green

## 4. Mini teste sem consulta

Responda antes de consultar o arquivo:

1. Quem fez uma chamada administrativa na AWS?
2. O que rastreia o percurso de uma requisição entre serviços?
3. Uma Lambda está lenta por falta de CPU. Como dar mais CPU a ela?
4. Qual serviço dá login de usuário e devolve JWT?
5. Qual serviço dá credenciais AWS temporárias para usuário autenticado?
6. Como reprocessar eventos das últimas horas em vários consumidores?
7. Como um cliente processa mensagens em ordem por cliente?
8. Como trocar uma senha de banco automaticamente?
9. Como transformar uma palavra dos logs (por exemplo, `ERROR`) em métrica com alarme? Ela conta os logs antigos?
10. Como mandar 10% do tráfego para a nova versão da Lambda, esperar 5 minutos e só então mandar o resto?

<details><summary>Respostas</summary>

1. CloudTrail.
2. X-Ray.
3. Aumentar a **memória**. Na Lambda, a CPU cresce junto com a memória (1 vCPU em 1.769 MB).
4. Cognito User Pool.
5. Cognito Identity Pool.
6. Kinesis Data Streams, dentro da retenção configurada.
7. SQS FIFO com `MessageGroupId` por cliente.
8. Secrets Manager com rotation.
9. **Metric filter** no CloudWatch Logs e um alarme sobre a métrica. **Não**: ele só conta os logs que chegam depois de criado.
10. CodeDeploy com `Canary10Percent5Minutes` (no SAM: `AutoPublishAlias` + `DeploymentPreference`). Em dois passos é **canary**. Em passos iguais seria **linear**.

</details>

## 5. Caderno de hoje

| Tema | Palavra-chave que eu ignorei | Por que a alternativa certa vence | Próximo teste |
|---|---|---|---|
| | | | |
| | | | |

## 6. Encerramento obrigatório

- [ ] Dois domínios fracos escolhidos
- [ ] Pelo menos 10 questões refeitas
- [ ] Pelo menos 8 flashcards revisados
- [ ] O erro explicado sem olhar o gabarito
- [ ] Mini teste feito com 80% ou mais

**Pare aqui.** Amanhã começa o primeiro simulado completo.

## Links oficiais consultados

- [Guia DVA-C03](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html)
- [Domínios do exame](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)
