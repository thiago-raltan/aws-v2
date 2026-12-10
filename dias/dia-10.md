# DIA 10 — Correção profunda

**Data:** 19/12/2026 · **Tempo:** cerca de 4 horas · Dia pesado

| Bloco | Tempo |
|---|---|
| Classificar os erros | 30 min |
| Revisar o maior grupo de erros | 60 min |
| Pausa | 10 min |
| Revisar o segundo grupo | 60 min |
| Repetir 20 questões erradas | 40 min |
| Caderno e plano final | 40 min |

**Objetivo:** corrigir causa raiz, não decorar resposta isolada.

---

## 1. Classifique

| Classe | Definição | Ação |
|---|---|---|
| Leitura | Ignorou menor custo, mais seguro, least privilege ou choose TWO | Explique a restrição em voz alta |
| Conhecimento | Não sabia o serviço ou a API | Leia só o trecho necessário |
| Confusão | Misturou dois serviços parecidos | Faça tabela X versus Y |
| Cálculo | Errou RCU, WCU, concorrência ou shard | Repita a conta |
| Chute | Sem justificativa técnica | Não conta como domínio dominado |

## 2. Regra de ouro

Cada erro precisa virar uma frase assim:

> Quando o cenário diz **[palavra-chave]**, eu penso **[conceito]** porque **[motivo técnico]**.

Exemplo:

> Quando o cenário diz *temporary AWS credentials for app users*, eu penso **Cognito Identity Pool** porque Identity Pool dá credenciais AWS temporárias; User Pool autentica usuários e fornece JWT.

## 3. Corrija os grupos

### Grupo A — Desenvolvimento

Releia só o necessário em [Dia 1](dia-1.md), [Dia 2](dia-2.md) e [Dia 3](dia-3.md).

Pontue novamente:

- Lambda: memória, timeout, cold start, concorrência, destino e evento
- DynamoDB: RCU/WCU, chave, GSI/LSI, TTL e idempotência
- S3/CloudFront: presigned, OAC, SSE e ciclo de vida
- API Gateway: REST/HTTP API, stage, cache, auth e throttling
- Mensageria: Standard/FIFO, Kinesis, EventBridge e retry

### Grupo B — Segurança

Releia só o necessário em [Dia 4](dia-4.md).

- User Pool autentica pessoa e devolve JWT
- Identity Pool dá credenciais AWS temporárias
- Deny explícito vence Allow
- Resource policy + identity policy: entre contas, cheque os dois lados
- KMS dá criptografia; quem pode usar a chave é decidido pela **key policy** (e pelo IAM, só se a key policy permitir)
- Secrets Manager gira segredo; Parameter Store guarda configuração barata

### Grupo C — Deploy e troubleshooting

Releia só o necessário em [Dia 5](dia-5.md).

- buildspec é CodeBuild
- appspec é CodeDeploy
- change set mostra antes; drift mostra depois
- CloudWatch observa; X-Ray rastreia; CloudTrail audita
- CloudWatch agent mede memória da EC2
- Retry usa backoff; não conserte código lento aumentando timeout

## 4. Refaça

Pegue 20 questões erradas no Dia 9:

1. Cubra o gabarito.
2. Leia a questão sem olhar alternativas.
3. Escreva a resposta em uma frase.
4. Só então compare.

Se você acertar por reconhecer o texto da questão, trate como dúvida e anote para refazer no [Dia 12](dia-12.md).

## 5. Encerramento

| Categoria | Quantidade hoje | Meta amanhã |
|---|---|---|
| Erros de leitura | | 0 repetição |
| Confusões X versus Y | | tabela fechada |
| Cálculos errados | | repetir sem fórmula |
| Conhecimento novo | | explicado em voz alta |

- [ ] Todas as questões do Dia 9 classificadas
- [ ] Pelo menos 20 erradas refeitas
- [ ] A causa raiz escrita por questão
- [ ] Nenhuma alternativa certa decorada sem explicação

## Links oficiais consultados

- [Guia DVA-C03](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html)
- [Domínio 4: Troubleshooting and Optimization](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)
