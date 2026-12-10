# 00 — Plano de estudo: DVA-C03 em 12 dias

> **Como usar este arquivo:** leia uma vez inteiro no Dia 1 (15 minutos). Depois, volte só ao cronograma do dia e, no Dia 12, à seção 5 (estratégia de prova).
>
> **Calendário:** estudo de 10/12 a 21/12/2026 e prova em **22/12/2026 às 09:00**. Na manhã da prova não há estudo.
>
> ⏰ **Prazo para remarcar:** até **21/12 às 09:00** (24 horas antes). Por isso a decisão de fazer ou remarcar é no [Dia 11](dias/dia-11.md).

---

## 1. A prova em números

| Item | Valor | O que isso muda para você |
|---|---|---|
| Código | **DVA-C03** (em uso desde 01/12/2026) | Material antigo (DVA-C02) ainda ajuda, mas não cobre a parte nova de IA |
| Questões | **65** | 50 valem nota e 15 não valem. Você não sabe quais são, então responda todas a sério |
| Tempo | **130 minutos** | Média de **2 minutos por questão** |
| Nota mínima | **720**, numa escala de 100 a 1.000 | É uma nota ajustada (*scaled score*). **Não** significa "72% de acerto" |
| Correção | Só o total importa | Não há nota mínima por domínio. Ir bem em um compensa ir mal em outro |
| Chute | **Não desconta ponto** | Questão em branco conta como errada. **Nunca deixe em branco** |
| Idioma | Há opção em **português (Brasil)** | Veja a seção 1.2 antes de agendar |
| Preço | 150 USD, mais câmbio e taxas | |
| Onde | Centro Pearson VUE ou online com fiscal (*online proctored*) | |
| Validade | 3 anos | |

### 1.1 Tipos de questão

| Tipo | Como é | Regra |
|---|---|---|
| **Multiple choice** | 4 alternativas, 1 certa | Elimine 2 e decida entre as outras 2 |
| **Multiple response** | 5 ou mais alternativas, 2 ou mais certas | **Só pontua se acertar todas.** O enunciado diz quantas marcar |

### 1.2 Português ou inglês?

- Quem não é falante nativo de inglês pode pedir **30 minutos extras** ("ESL +30") para fazer a prova **em inglês**. Seriam 160 minutos no total.
- O pedido precisa ser feito **antes de agendar**: conta de certificação → *Request Exam Accommodations* → *ESL +30 MINUTES*.
- **Recomendação:** se você lê documentação em inglês sem sofrer, faça em inglês com os 30 minutos extras. Se trava na leitura, faça em português. Este guia mantém os termos técnicos em inglês para servir aos dois casos.

### 1.3 Regras práticas

- Remarcar ou cancelar: até **24 horas antes**. Depois disso, você perde a taxa. Cada agendamento pode ser remarcado até 2 vezes.
- Se reprovar: espere **14 dias corridos** e pague de novo.
- Resultado: sai na sua conta em até **5 dias úteis**.
- Documentos: a AWS pede um documento oficial e um **segundo documento**. As regras mudam entre online e presencial, então confira o e-mail de confirmação da Pearson VUE.

---

## 2. O que cai: domínios e cobertura

| Domínio | Peso | Equivale a, nas 50 que valem nota |
|---|---|---|
| 1. Development with AWS Services | **30%** | cerca de 15 questões |
| 2. Security | **26%** | cerca de 13 questões |
| 3. Testing and Deployment | **22%** | cerca de 11 questões |
| 4. Troubleshooting and Optimization | **22%** | cerca de 11 questões |

**Leitura rápida:** Development e Security somam **56%** da prova. Por isso Lambda, DynamoDB, API Gateway, mensageria, IAM e KMS recebem mais horas.

### 2.1 Onde cada task do guia oficial é estudada

O guia tem 12 tasks (tarefas) e 72 skills (habilidades). O material está em um arquivo por dia, na pasta `dias`:

| Task | Assunto | Dia |
|---|---|---|
| 1.1 | Desacoplamento, APIs, SDK, streaming, eventos, IA | 1, 3, 4 e 5 |
| 1.2 | Lambda | 1 |
| 1.3 | Bancos, armazenamento, ciclo de vida, cache | 2 |
| 2.1 | Autenticação e autorização, presigned URLs, roles | 1, 2 e 4 |
| 2.2 | Criptografia, certificados, dados sensíveis, segredos | 2 e 4 |
| 2.3 | **Segurança no uso de IA (novo)** | 4 |
| 3.1 | Artefatos, imagens de container, configuração | 3, 4 e 5 |
| 3.2 | Testes, mocks, eventos de teste, ambientes | 3 e 5 |
| 3.3 | CI/CD, IaC, estratégias de deploy, rollback | 1, 3 e 5 |
| 4.1 | Causa raiz, leitura de logs, métricas e traces | 5 |
| 4.2 | Logging, métricas custom, alertas, tracing, health checks | 3 e 5 |
| 4.3 | Concorrência, memória, mensageria, cache, gargalos | 1, 2, 3 e 5 |

### 2.2 Temas menores que também caem

Estão no guia oficial e são fáceis de esquecer. Não pule:

| Tema | Dia |
|---|---|
| EC2, Auto Scaling, EBS, EFS, VPC, ELB, Route 53 e PrivateLink (o básico) | 1 |
| Serialização de dados (Skill 1.1.7) | 1 |
| RDS, Aurora, Athena e como escolher o banco | 2 |
| Ambientes do AWS Copilot (Skill 3.2.4) | 3 |
| Certificados e chaves SSH para desenvolvimento (Skill 2.2.5) | 4 |
| Integrar serviços de IA na aplicação (Skill 1.1.10) e Amazon Quick | 4 |
| Kiro, IA no CI/CD, Amplify, OpenSearch, thread pool e connection pooling | 5 |

### 2.3 O que estudar menos

- **CodeCommit, App Runner e Amazon Q Developer** **não aparecem na lista oficial de serviços in scope**. A lista não é exaustiva, então há uma menção curta a eles: App Runner no Dia 3, CodeCommit e Q Developer no Dia 5. Nas ferramentas de IA, o foco é o **Kiro**.
- **Fora do escopo:** Amazon Quick Sight, SageMaker AI, Rekognition, Polly, Strands Agents, Shield, Transfer Family, Storage Gateway e Snow Family.
  - 🪤 Atenção aos nomes: **Amazon Quick está dentro** e **Amazon Quick Sight está fora**.
- **IA:** escolher modelos, escrever prompts e desenhar RAG (busca de documentos para alimentar o modelo) **não** são cobrados. O que cai é **usar IA com segurança**: acesso, privacidade, filtros, agentes e logs.

---

## 3. Cronograma dos 12 dias

Os **Dias 1 a 7** cobrem todo o material-base. Os **Dias 8 a 12** consolidam os erros e medem o nível com dois simulados completos. Escolha um ritmo:

- **Essencial:** só o arquivo do dia.
- **Recomendado:** arquivo do dia + aprofundado + simulados ⭐ do dia anterior.
- **Completo:** o recomendado + os simulados sem ⭐.

| Dia | Data | Arquivo / atividade | Conteúdo | Essencial | Recomendado | Completo |
|---|---|---|---|---|---|---|
| 1 | 10/12 | [dia-1.md](dias/dia-1.md) | Fundamentos, **Lambda**, Step Functions | 5h | **5h30** | 5h30 |
| 2 | 11/12 | [dia-2.md](dias/dia-2.md) | **DynamoDB**, S3, CloudFront, cache, RDS | 5h30 | **6h25** | 6h40 |
| 3 | 12/12 | [dia-3.md](dias/dia-3.md) | API Gateway, **mensageria**, containers | 5h30 | **6h25** | 7h |
| 4 | 13/12 | [dia-4.md](dias/dia-4.md) | **Segurança**: IAM, Cognito, KMS, segredos, IA | 5h30 | **6h40** | 7h20 |
| 5 | 14/12 | [dia-5.md](dias/dia-5.md) | CI/CD, IaC, observabilidade, otimização | 5h45 | **6h55** | 7h30 |
| 6 | 15/12 | [dia-6.md](dias/dia-6.md) | Simulado de 40 questões e correção | 2h45 | **3h25** | 3h45 |
| 7 | 16/12 | [dia-7.md](dias/dia-7.md) | Folha de cola e teste relâmpago | 1h30 | **1h30** | 1h30 |
| 8 | 17/12 | [dia-8.md](dias/dia-8.md) | Revisão dirigida: 2 domínios fracos e flashcards de pegadinha | 2h | **3h** | 4h |
| 9 | 18/12 | [dia-9.md](dias/dia-9.md) | **Simulado completo 1**: 65 questões de fonte externa, sem consulta | 3h30 | **4h** | 4h30 |
| 10 | 19/12 | [dia-10.md](dias/dia-10.md) | Correção profunda: causa raiz de cada erro | 3h | **4h** | 5h |
| 11 | 20/12 | [dia-11.md](dias/dia-11.md) | **Simulado completo 2** e **decisão: fazer ou remarcar** | 3h30 | **4h** | 4h30 |
| 12 | 21/12 | [dia-12.md](dias/dia-12.md) | Véspera: refazer erros de 2 ou 3 temas, folha de cola e descanso a partir das 18h | 2h | **2h45** | 3h |

Os tempos são aproximados. Reserve mais alguns minutos para corrigir cada simulado por serviço. O tempo no topo de cada arquivo é o do ritmo essencial.

**Manhã da prova (22/12, 09:00):** nada de conteúdo. A última leitura é no Dia 12.

**Para estudar longe do PC:** a pasta `DOC` tem as folhas por serviço em Word, para imprimir. Ela não é publicada no site.

### Arquivos aprofundados (um por dia de semana)

Leia o aprofundado **no lugar** da parte indicada, não além dela. Cada um soma uns 30 minutos ao dia.

| Dia | Aprofundado | Lê no lugar de |
|---|---|---|
| 1 | [dia-1-lambda.md](aprofundados/dia-1-lambda.md) | Parte B do Dia 1 |
| 2 | [dia-2-dynamodb.md](aprofundados/dia-2-dynamodb.md) | Parte A do Dia 2 |
| 3 | [dia-3-mensageria.md](aprofundados/dia-3-mensageria.md) | Parte B do Dia 3 |
| 4 | [dia-4-seguranca.md](aprofundados/dia-4-seguranca.md) | Parte A e seção B1 do Dia 4 |
| 5 | [dia-5-deploy.md](aprofundados/dia-5-deploy.md) | Partes A e B do Dia 5 |

Nas releituras, faça o contrário: use a parte curta do dia como resumo. Se o tempo apertar, faça o mini simulado do dia e deixe o do aprofundado para a revisão.

### Simulados por serviço (pasta `prova`)

São 16 simulados curtos, só com pegadinhas e confusões comuns. Faça os de um dia **na manhã seguinte**, como revisão, e anote o resultado no [placar](prova/00-placar.md).

| Na manhã do | Faça (⭐) | Se sobrar tempo |
|---|---|---|
| Dia 2 | [Lambda](prova/01-lambda.md) | [Step Functions](prova/07-step-functions.md) |
| Dia 3 | [DynamoDB](prova/02-dynamodb.md) | [S3 e CloudFront](prova/03-s3-cloudfront.md), [ElastiCache e RDS](prova/15-elasticache-rds.md) |
| Dia 4 | [API Gateway](prova/04-api-gateway.md), [SQS e SNS](prova/05-sqs-sns.md) | [EventBridge e Kinesis](prova/06-eventbridge-kinesis.md), [Containers](prova/13-containers.md) |
| Dia 5 | [IAM e STS](prova/08-iam-sts.md), [KMS e segredos](prova/10-kms-segredos.md) | [Cognito](prova/09-cognito.md), [Bedrock e IA](prova/16-ia-bedrock.md) |
| Dia 6 | [CI/CD](prova/11-cicd.md), [CloudWatch e X-Ray](prova/14-cloudwatch-xray-cloudtrail.md) | [CloudFormation, SAM e CDK](prova/12-cloudformation-sam-cdk.md) |

### Só tenho 4 horas hoje. O que corto?

Corte nesta ordem:

1. Os simulados por serviço sem ⭐, depois os com ⭐.
2. O aprofundado. Leia a parte curta, no arquivo do dia.
3. Nos temas que **não** estão em negrito no cronograma, leia só as tabelas, as pegadinhas e o resumo de 1 minuto.

**Nunca corte** o mini simulado do dia nem a revisão de 15 minutos do dia anterior. São o que mais fixa.

---

## 4. Como estudar

### 4.1 O ciclo de cada dia

```
Ler ──► Fechar o arquivo e ──► Mini simulado ──► Anotar ──► Rever amanhã
        explicar em voz alta    sem consulta      os erros
```

Explicar em voz alta é o *rubber duck debugging* aplicado ao estudo: onde você travar, está o furo.

### 4.2 Revisão espaçada

Memória funciona como cache com TTL: se ninguém acessa o dado, ele expira. Cada revisão renova o prazo. Por isso, o cronograma traz o conteúdo de volta **no dia seguinte**, **dias depois** e **nos simulados**.

### 4.3 Flashcards

Use a seção "Resumo de 1 minuto" de cada dia.

1. Cubra a resposta e **responda antes de olhar**. Só reler dá falsa sensação de saber.
2. Separe em três grupos:

| Grupo | Quando rever |
|---|---|
| 🔴 Errei | Hoje à noite e amanhã |
| 🟡 Acertei com dúvida | Amanhã |
| 🟢 Acertei na hora | Nos Dias 6 e 12 |

### 4.4 Caderno de erros

Os Dias 1 a 5 terminam com uma tabela "O que errei hoje". Preencha uma linha por erro:

| Tema | O que pensei | O certo | Palavra que ignorei |
|---|---|---|---|
| SQS | Standard garante ordem | Só FIFO garante ordem | "in order" |

A última coluna é a mais valiosa. Muitos erros são de **leitura**, não de conteúdo.

### 4.5 Como fazer os simulados

- Cronômetro no ritmo da prova, **2 minutos por questão** (80 minutos no simulado do Dia 6), celular longe, sem consulta.
- Marque com "?" toda questão em que chutou. **Acerto no chute conta como erro** na hora de revisar.
- Na correção, entenda por que **cada alternativa errada** está errada. Na prova, ela pode ser a certa de outra questão.

| Seu resultado no simulado | O que fazer |
|---|---|
| 80% ou mais | Bom sinal. Revise só os erros |
| 65% a 79% | Releia os 2 domínios mais fracos |
| Menos de 65% | Considere remarcar a prova, respeitando as 24 horas |

> Essas faixas são uma margem de segurança minha, não um critério da AWS. A AWS não publica a conversão de acertos em nota.

**Extra oficial:** o AWS Skill Builder oferece *Official Practice Question Sets* gratuitos, com 20 questões. Veja se já há um para a DVA-C03 e, se houver, use no Dia 9 e faça a revisão no Dia 10.

---

## 5. Estratégia para responder

### 5.1 Método em 4 passos

1. **Leia a última frase primeiro.** É nela que está a pergunta.
2. **Ache a restrição:** custo, esforço, segurança, latência ou ordem.
3. **Elimine** o que não funciona tecnicamente. Normalmente sobram 2.
4. **Desempate pela restrição.** As duas que sobram costumam funcionar, mas só uma atende à palavra-chave.

### 5.2 Palavras que decidem a questão

| Em inglês | Em português | Costuma apontar para |
|---|---|---|
| *LEAST operational overhead* | Menor esforço operacional | Serviço gerenciado ou recurso nativo: Lambda, Fargate, DynamoDB. Desconfie de EC2 e de código próprio |
| *MOST cost-effective* | Menor custo | A opção mais simples que ainda cumpre **todos** os requisitos |
| *MOST secure* | Mais seguro | IAM roles, credenciais temporárias, least privilege (permissão mínima) |
| *LEAST amount of code changes* | Menos mudança de código | Configuração em vez de reescrita. Ex.: DAX na frente do DynamoDB |
| *Decouple* | Desacoplar | SQS, SNS, EventBridge |
| *In order, exactly once* | Em ordem, sem duplicar | SQS FIFO |
| *Real time, multiple consumers, replay* | Tempo real, vários consumidores, reler dados | Kinesis Data Streams |
| *Rotate automatically* | Rotação automática de segredo | Secrets Manager |
| *Temporary access to an object* | Acesso temporário a um arquivo | S3 presigned URL |
| *Sign-up and sign-in* | Cadastro e login de usuários | Cognito User Pools |
| *Temporary AWS credentials for app users* | Credenciais AWS para usuários do app | Cognito Identity Pools |
| *Who made the API call?* | Quem fez a chamada? | CloudTrail |
| *Trace requests across services* | Rastrear a requisição entre serviços | X-Ray |
| *Shift a small percentage of traffic first* | Liberar para poucos primeiro | Deploy canary |
| *Block harmful content or PII in prompts* | Filtrar conteúdo ou dados pessoais na IA | Bedrock Guardrails |

Não se preocupe se ainda não conhece esses serviços. Volte a esta tabela no Dia 6: ela deve parecer óbvia.

> A tabela dá **pistas, não regras**. Se o cenário contradiz a pista, vale o cenário.

### 5.3 Sinais de alternativa errada

| Sinal | Por quê |
|---|---|
| Access key no código, na imagem ou no repositório | Prefira sempre uma **IAM role** |
| Policy com `"Action": "*"` e `"Resource": "*"` | Fere o least privilege |
| Bucket público para resolver erro de acesso | Use policy, presigned URL ou CloudFront com OAC |
| Script próprio para algo que o serviço já faz | Mais esforço operacional |
| Aumentar o timeout para esconder lentidão | Não trata a causa |
| Resolve só metade dos requisitos | É a armadilha mais comum. Confira **todos** |

### 5.4 Exemplo resolvido

> Uma aplicação em EC2 precisa ler objetos de um bucket S3. Qual é a solução **MAIS segura**?
>
> A. Guardar access keys em variáveis de ambiente
> B. Anexar à instância uma IAM role com permissão de leitura no bucket
> C. Tornar o bucket público
> D. Anexar à instância uma IAM role com `s3:*` em todos os recursos

<details>
<summary>Resposta</summary>

**B.**

- **A** funciona, mas usa credencial de longa duração, que pode vazar.
- **C** funciona, mas expõe os dados para qualquer pessoa.
- **D** usa role, o que é bom, mas dá permissão demais.
- **B** usa credenciais temporárias, renovadas automaticamente, e permissão mínima.

As quatro **funcionam**. Só a palavra "MAIS segura" decide. É assim que a prova pensa.

</details>

### 5.5 Controle do tempo

| Passada | O que fazer | Meta |
|---|---|---|
| 1ª | Responda tudo. Travou por mais de 2 minutos? **Chute, marque para revisão e siga** | Terminar em 100 a 105 min |
| 2ª | Volte só às marcadas | 20 a 25 min |
| Final | Confira se não há questão em branco | Últimos minutos |

**Pontos de controle:** questão 20 perto dos 32 minutos, questão 40 perto dos 64 e questão 65 perto dos 104.

Na revisão, só troque a resposta se achar um **motivo concreto**, como uma palavra que você não tinha lido.

---

## 6. Checklist

**Hoje**
- [ ] Decidir o idioma e, se for inglês, pedir o ESL +30 **antes** de agendar
- [ ] Agendar a prova e conferir os documentos exigidos

**Véspera**
- [ ] Prova online: testar computador, câmera e internet com a ferramenta da Pearson VUE
- [ ] Prova presencial: conferir endereço e tempo de trajeto
- [ ] Separar os dois documentos

**Progresso**
- [ ] Dia 1
- [ ] Dia 2
- [ ] Dia 3
- [ ] Dia 4
- [ ] Dia 5
- [ ] Dia 6: simulado — acertos: ____ / 40
- [ ] Dia 7: teste relâmpago — acertos: ____ / 20
- [ ] Dia 8: dois domínios fracos revisados
- [ ] Dia 9: simulado completo 1 — acertos: ____ / 65
- [ ] Dia 10: correção profunda concluída
- [ ] Dia 11: simulado completo 2 — acertos: ____ / 65 · decisão: manter ou remarcar (até 21/12, 09:00)
- [ ] Dia 12: erros refeitos, folha de cola lida, parar às 18h
- [ ] Prova: 22/12 às 09:00

---

## 7. Links oficiais consultados (09/12/2026)

- [Guia da prova DVA-C03](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html)
- [Mudanças da C02 para a C03](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html)
- Domínios: [1](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html), [2](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html), [3](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html) e [4](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)
- [Serviços in scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html) e [out of scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-out-of-scope-services.html)
- [Página da certificação](https://aws.amazon.com/certification/certified-developer-associate/)
- [Regras antes da prova](https://aws.amazon.com/certification/policies/before-testing/) e [depois da prova](https://aws.amazon.com/certification/policies/after-testing/)
- [Preparação oficial e questões gratuitas](https://aws.amazon.com/certification/certification-prep/)
