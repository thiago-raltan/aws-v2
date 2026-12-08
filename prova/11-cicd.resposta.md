# Respostas 11 — CodeBuild, CodeDeploy, CodePipeline e Beanstalk

Abra só depois de responder o [11-cicd.md](11-cicd.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Resposta** | C | B | D | A | B | C | D e E | D | A | A |

### 1. Resposta: C

- ❌ **A.** O push foi executado de novo, sem relação com cache.
- ❌ **B.** As fases rodam em sequência.
- ✅ **C.** A variável `CODEBUILD_BUILD_SUCCEEDING` vale 1 se o build está com sucesso até ali, e 0 se falhou.
- ❌ **D.** O modo privileged é para usar o Docker.

> 🪤 **Onde o povo erra:** Supor que uma falha interrompe tudo. O `post_build` existe justamente para rodar **depois**, até em caso de falha.

### 2. Resposta: B

- ❌ **A.** Não existe esse cache.
- ✅ **B.** Use a opção de ignorar falhas do `ApplicationStop` nesse deploy.
- ❌ **C.** O buildspec é do CodeBuild.
- ❌ **D.** Aceita. Os reservados são outros, como `Install`.

> 🪤 **Onde o povo erra:** O pacote novo só é baixado no `DownloadBundle`, que vem **depois** do `ApplicationStop`.

### 3. Resposta: D

- ❌ **A.** O lote extra existe justamente para não reduzir a capacidade.
- ❌ **B.** É o comportamento do rolling comum.
- ❌ **C.** É o comportamento do immutable.
- ✅ **D.** O lote extra entra antes, e a capacidade total é mantida.

> 🪤 **Onde o povo erra:** Misturar as três contas: rolling **reduz**, additional batch **soma um lote**, immutable **dobra**.

### 4. Resposta: A

- ✅ **A.** O web tier envia o pedido a uma fila SQS, e o worker já a consome e entrega à aplicação.
- ❌ **B.** As instâncias web continuam ocupadas.
- ❌ **C.** Duplica o trabalho e mantém a carga no web tier.
- ❌ **D.** Trata deploy, não processamento.

> 🪤 **Onde o povo erra:** Esquecer que o Beanstalk tem **dois tipos** de ambiente. Tarefa longa vai para o **worker**.

### 5. Resposta: B

- ❌ **A.** Define quantas instâncias por vez e não pula eventos.
- ✅ **B.** Sem rota de saída na porta 443 (ou VPC endpoints), ele não recebe o trabalho.
- ❌ **C.** Apareceria "Failed" nesse hook, e não tudo pulado.
- ❌ **D.** Haveria falha ao ler o arquivo, depois do download.

> 🪤 **Onde o povo erra:** Ir direto aos scripts. Se **tudo** foi pulado, o problema veio antes deles: agent, rede ou role.

### 6. Resposta: C

- ❌ **A.** Ela morre com o container do build.
- ❌ **B.** Essa seção é entrada, não saída.
- ✅ **C.** Com um namespace na ação, a seguinte lê `#{namespace.VARIAVEL}`.
- ❌ **D.** O cache é para acelerar builds, não para comunicar ações.

> 🪤 **Onde o povo erra:** Confundir o `export` do shell com **`exported-variables`** do buildspec.

### 7. Resposta: D e E

- ❌ **A.** O token não fica no Secrets Manager.
- ❌ **B.** É o equivalente do ECR, para imagens.
- ❌ **C.** Serve para entregar uma role a um serviço.
- ✅ **D.** Pede o token ao CodeArtifact.
- ✅ **E.** Também é exigida para emitir o token.

> 🪤 **Onde o povo erra:** Marcar a do **ECR** por ter o mesmo nome. Repare no prefixo do serviço.

### 8. Resposta: D

- ❌ **A.** Um load balancer basta.
- ❌ **B.** As tasks de uma versão ficam no mesmo grupo.
- ❌ **C.** As duas versões precisam de grupos separados.
- ✅ **D.** Um grupo para cada versão. Um listener de produção e outro de teste, para validar a nova.

> 🪤 **Onde o povo erra:** Pensar em duplicar o **load balancer**. O que se duplica é o **target group**.

### 9. Resposta: A

- ✅ **A.** É a chamada que registra aprovar ou rejeitar.
- ❌ **B.** Permite avisar, não aprovar.
- ❌ **C.** Inicia uma nova execução.
- ❌ **D.** Resolve com permissão demais.

> 🪤 **Onde o povo erra:** Achar que receber o e-mail do SNS dá direito de aprovar. São coisas **independentes**.

### 10. Resposta: A

- ✅ **A.** Arquivos em `.kiro/steering/` com orientações permanentes do projeto.
- ❌ **B.** Conecta a IA a ferramentas e dados externos.
- ❌ **C.** Executam uma ação quando algo acontece, como salvar um arquivo.
- ❌ **D.** Planejam uma funcionalidade: requisitos, desenho e tarefas.

> 🪤 **Onde o povo erra:** Os quatro nomes se embaralham. **Steering** = regras, **specs** = plano, **hooks** = automação, **MCP** = conexão.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| buildspec | appspec | CodeBuild × CodeDeploy |
| Tudo "Skipped" | Um hook "Failed" | Agent, rede ou role × script |
| Rolling | Additional batch | Reduz a capacidade × mantém |
| Additional batch | Immutable | Um lote a mais × dobra |
| Cache | Artifact | Acelera o próximo build × passa para a próxima etapa |
| Specs | Steering | Plano da funcionalidade × regras do projeto |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 10 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 8?** Releia o tema em [dia-5-deploy.md](../aprofundados/dia-5-deploy.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html>
- <https://docs.aws.amazon.com/codebuild/latest/userguide/build-env-ref-env-vars.html>
- <https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html>
- <https://docs.aws.amazon.com/codedeploy/latest/userguide/troubleshooting-deployments.html>
- <https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.deploy-existing-version.html>
