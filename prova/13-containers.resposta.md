# Respostas 13 — ECR, ECS, Fargate e EKS

Abra só depois de responder o [13-containers.md](13-containers.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | D | A e E | B | C | A | A | B e E | D | C | B |

### 1. Resposta: D

- ❌ **A.** Em Fargate nem existe instância sua.
- ❌ **B.** A task role não é usada nessa etapa.
- ❌ **C.** Expõe a senha em texto puro na task definition.
- ✅ **D.** Quem busca o segredo antes de o container iniciar é o agente do ECS.

> 🪤 **Onde o povo erra:** Se o **seu código** chama o Secrets Manager, é a task role. Se é a seção **`secrets`**, é a execution role.

### 2. Resposta: A e E

- ✅ **A.** As camadas da imagem ficam no S3.
- ❌ **B.** Tornaria a subnet pública, e a task precisaria de IP público.
- ❌ **C.** Gateway endpoint só existe para S3 e DynamoDB.
- ❌ **D.** VPC link é um recurso do API Gateway.
- ✅ **E.** Autenticação e operações do registro.

> 🪤 **Onde o povo erra:** Criar só os endpoints do ECR. As **camadas** da imagem vêm do **S3**.

### 3. Resposta: B

- ❌ **A.** Interrompe o deploy com falha, mas a aplicação continua sem subir.
- ✅ **B.** O ECS ignora as falhas do load balancer durante a inicialização.
- ❌ **C.** Todas cairiam no mesmo ciclo.
- ❌ **D.** Tasks com defeito passariam a receber tráfego.

> 🪤 **Onde o povo erra:** O circuit breaker parece ideal, mas ele **desiste** do deploy. O que falta é **tempo** para iniciar.

### 4. Resposta: C

- ❌ **A.** Precisa ser maior, para dar margem.
- ❌ **B.** Funciona em EC2 e Fargate.
- ✅ **C.** Não pode ter menos nem mais que 4. Aumente o máximo ou reduza o mínimo.
- ❌ **D.** Não existe essa regra.

> 🪤 **Onde o povo erra:** Pôr 100/100 pensando em segurança. Sem **folga** para cima ou para baixo, não há troca possível.

### 5. Resposta: A

- ✅ **A.** Cada versão gera uma nova revisão. Fica claro o que está rodando, e o rollback é simples.
- ❌ **B.** O ECS não observa o repositório.
- ❌ **C.** Causa indisponibilidade e não identifica a versão.
- ❌ **D.** Funciona, mas continua impossível saber qual versão roda e voltar com segurança.

> 🪤 **Onde o povo erra:** "Forçar novo deployment" **resolve o sintoma**. A pergunta pede a **melhor prática**.

### 6. Resposta: A

- ✅ **A.** O ALB descobre a porta de cada task pelo target group.
- ❌ **B.** Exigiria uma task definition por cópia.
- ❌ **C.** Caro e desnecessário.
- ❌ **D.** Continua havendo uma só porta 80 por instância.

> 🪤 **Onde o povo erra:** Mexer na porta do **container**. O conflito está na porta do **host**.

### 7. Resposta: B e E

- ❌ **A.** Apaga imagens antigas.
- ✅ **B.** É o lado do recurso.
- ❌ **C.** Protege tags e não dá acesso.
- ❌ **D.** Expõe a imagem para qualquer pessoa.
- ✅ **E.** É o lado da identidade, com o token de login.

> 🪤 **Onde o povo erra:** Repare no padrão: SQS, S3, KMS, ECR. Entre contas, é sempre **recurso + identidade**.

### 8. Resposta: D

- ❌ **A.** É o que já causa os reinícios.
- ❌ **B.** Todas dependem do mesmo banco e reiniciariam também.
- ❌ **C.** Pods travados ficariam no ar.
- ✅ **D.** O liveness fica só com a saúde do processo. Com o banco lento, o pod sai do tráfego sem ser reiniciado.

> 🪤 **Onde o povo erra:** Pensar que quanto mais o liveness checa, melhor. Reiniciar o pod **não conserta** o banco.

### 9. Resposta: C

- ❌ **A.** Cobre só o sistema operacional e roda no envio.
- ❌ **B.** Controla tags e limpeza, não vulnerabilidades.
- ✅ **C.** Cobre bibliotecas e reavalia quando surgem novas vulnerabilidades.
- ❌ **D.** Continua sem cobrir bibliotecas.

> 🪤 **Onde o povo erra:** Duas pistas em uma frase: "**biblioteca**" e "**enviada há meses**". Só o enhanced atende às duas.

### 10. Resposta: B

- ❌ **A.** Sai da rede para voltar ao mesmo lugar.
- ✅ **B.** No modo `awsvpc`, os containers da task dividem a mesma interface de rede.
- ❌ **C.** Custo e complexidade desnecessários.
- ❌ **D.** Só existe no modo de rede `bridge`.

> 🪤 **Onde o povo erra:** Tratar containers da mesma task como máquinas separadas. Eles são **vizinhos no mesmo quarto**.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Task role | Execution role | Seu código × agente do ECS |
| `secrets` na task | Código lê o segredo | Execution role × task role |
| Liveness | Readiness | Reinicia × tira do tráfego |
| Grace period | Circuit breaker | Dá tempo × desiste e volta |
| Basic scanning | Enhanced scanning | Sistema, no push ou manual × bibliotecas, contínuo |
| `containerPort` | `hostPort` | Dentro do container × na instância |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 10 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 8?** Releia o tema em [dia-3.md](../dias/dia-3.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html>
- <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html>
- <https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_CreateService.html>
- <https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html>
- <https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html>
