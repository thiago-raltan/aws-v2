# DIA 2 — Dados: DynamoDB, S3, cache e bancos relacionais

**Tempo:** cerca de 5h30 · **Leituras:** [ ] 1ª  [ ] 2ª  [ ] 3ª

| Bloco | Tempo |
|---|---|
| Revisão do Dia 1 (pegadinhas + meus erros) | 15 min |
| Parte A — DynamoDB (faça as contas no papel) | 2h |
| Parte B — S3 e CloudFront | 1h30 |
| Parte C — Cache, RDS e Aurora | 45 min |
| Pegadinhas + mini simulado | 45 min |
| Resumo + anotações | 15 min |

---

# PARTE A — DYNAMODB

## A1. O que é, em uma frase

**DynamoDB é um banco NoSQL serverless que busca por chave em milissegundos, em qualquer escala.**

**Analogia:** um guarda-volumes gigante. Com o número do armário (a chave), você acha na hora. Sem o número, precisa abrir **todos** os armários (Scan).

| Use quando | Não use quando |
|---|---|
| Você sabe como vai buscar (access pattern) | Precisa de JOIN e consultas variadas → RDS/Aurora |
| Escala alta, latência baixa | Relatórios analíticos → Athena no S3 |
| Sessões, carrinho, perfil, jogos, IoT | Arquivos grandes → S3 (guarde só o link) |

## A2. 🔢 Números para decorar

| Item | Valor | Como lembrar |
|---|---|---|
| Tamanho do item | **400 KB** | Com os nomes dos atributos |
| 1 **RCU** | 1 leitura **forte**/s de até **4 KB**, ou **2 eventuais** | **L**eitura = 4 |
| 1 **WCU** | 1 escrita/s de até **1 KB** | **E**scrita = 1 |
| Transação | Custa o **dobro** | Prepara + confirma |
| Por partição | **3.000 RCU e 1.000 WCU** | Acima disso: hot partition |
| Query / Scan | **1 MB** por chamada | Continue com `LastEvaluatedKey` |
| BatchGetItem | **100** itens, 16 MB | |
| BatchWriteItem | **25** operações, 16 MB | Só Put e Delete |
| Transação | **100** itens, 4 MB | |
| **LSI** | **5**, só na criação da tabela | Local = Limitado |
| **GSI** | **20** (dá para aumentar), a qualquer hora | Global = Grande |
| Streams | Retenção de **24 h** | |
| TTL | Apaga em **alguns dias** após vencer (clássico: até 48 h) | Não é imediato |

## A3. Chaves

| Tipo | Exemplo | Regra |
|---|---|---|
| **Partition key** (PK) sozinha | `UserId` | Precisa ser única |
| PK + **sort key** (SK) | `ClienteId` + `DataPedido` | A **combinação** é única. Permite vários itens por cliente, ordenados |

A PK passa por um *hash* que decide em qual **partição** (pedaço físico) o item fica. Por isso, escolha uma PK de **alta cardinalidade**, ou seja, com muitos valores diferentes.

- ✅ `UserId`, `OrderId`
- ❌ `Status`, `Data` do dia, `País`: todos os acessos caem no mesmo lugar. Isso é a **hot partition**

**Sem chave melhor?** Use **write sharding**: acrescente um sufixo, como `2026-12-08#3`, para espalhar as escritas.

## A4. Cálculo de RCU e WCU (cai quase sempre)

**Receita, em 3 passos:**

1. Arredonde o tamanho do item **para cima**: múltiplo de **4 KB** (leitura) ou **1 KB** (escrita).
2. Multiplique pelo número de itens por segundo.
3. Ajuste: eventual **÷ 2**, transacional **× 2**.

| Caso | Conta | Resultado |
|---|---|---|
| 10 leituras fortes/s de 6 KB | 6→8 KB = 2 unidades × 10 | **20 RCU** |
| 10 leituras eventuais/s de 6 KB | 20 ÷ 2 | **10 RCU** |
| 10 leituras transacionais/s de 6 KB | 20 × 2 | **40 RCU** |
| 20 escritas/s de 2,5 KB | 2,5→3 unidades × 20 | **60 WCU** |
| 20 escritas transacionais/s de 2,5 KB | 60 × 2 | **120 WCU** |
| 120 escritas por **minuto** de 1 KB | 120 ÷ 60 = 2/s × 1 | **2 WCU** |

> 🪤 Cuidado com "por **minuto**". Converta para segundo antes.

**Faça no papel:** (1) 80 leituras eventuais/s de 10 KB. (2) 50 escritas/s de 512 bytes.

<details><summary>Conferir</summary>

(1) 10→12 KB = 3 unidades × 80 = 240 ÷ 2 = **120 RCU**. (2) 0,5→1 unidade × 50 = **50 WCU**.
</details>

> Na **Query**, o DynamoDB **soma** o tamanho de todos os itens lidos e arredonda no fim, não item a item.

### Modos de capacidade

| Modo | Como cobra | Quando |
|---|---|---|
| **On-demand** | Por requisição | Carga nova, imprevisível ou com picos. Menor esforço |
| **Provisioned** (+ auto scaling) | Por RCU/WCU reservada | Carga estável e previsível. Costuma ser mais barato |

## A5. Consistência

- **Eventually consistent** (padrão): pode vir um dado levemente antigo. Custa metade.
- **Strongly consistent**: sempre o mais novo. Passe `ConsistentRead = true`. **Não funciona em GSI.**

## A6. Query x Scan

| | **Query** | **Scan** |
|---|---|---|
| Lê | Só uma **partition key** | A **tabela inteira** |
| Custo | Baixo | Alto |
| Exige | `KeyConditionExpression` com a PK em igualdade | Nada |

- **FilterExpression** filtra **depois** de ler. **Não economiza RCU.**
- **ProjectionExpression** escolhe quais atributos voltam. Também não economiza RCU, mas reduz o tráfego.
- Precisa mesmo de Scan? *Parallel scan* é mais rápido. Um `Limit` menor reduz o impacto nos outros usuários.
- Precisa buscar por outro atributo? **Crie um GSI** em vez de fazer Scan.

```bash
aws dynamodb query --table-name Pedidos \
  --key-condition-expression "ClienteId = :c AND DataPedido >= :d" \
  --expression-attribute-values '{":c":{"S":"C1"},":d":{"S":"2026-12-01"}}'
```

**`ExpressionAttributeNames`** (`#s`) serve para usar palavras reservadas, como `Status`. **`ExpressionAttributeValues`** (`:v`) são os valores.

## A7. Índices: LSI x GSI

| | **LSI** (Local) | **GSI** (Global) |
|---|---|---|
| Partition key | **A mesma** da tabela | **Qualquer** atributo |
| Sort key | Outra | Outra (opcional) |
| Quando criar | **Só junto com a tabela** | A qualquer momento |
| Leitura forte | ✅ | ❌ só eventual |
| Capacidade | Usa a **da tabela** | Tem a **própria** |
| Limite | 10 GB por valor de PK | Sem esse limite |

> 🪤 **GSI com pouca WCU trava a tabela principal.** As escritas na tabela sofrem throttling. Solução: dar ao GSI capacidade de escrita suficiente.

**Projeção** é o que é copiado para o índice: `KEYS_ONLY`, `INCLUDE` ou `ALL`.

> Novidade: as chaves de um GSI podem ser formadas por até 4 atributos cada, sem concatenar texto.

## A8. Escrever com segurança

| Técnica | Para quê | Como |
|---|---|---|
| **Condition expression** | Só grava se a condição for verdadeira | `attribute_not_exists(Id)` evita sobrescrever |
| **Optimistic locking** | Evita que dois usuários se sobrescrevam | Atributo de **versão** + condição |
| **Atomic counter** | Contador sem ler antes | `SET Visitas = Visitas + :um` |
| **Transação** | Tudo ou nada, entre tabelas | `TransactWriteItems` |
| **Batch** | Menos idas à rede | **Não** é tudo ou nada |

- Condição falsa gera **`ConditionalCheckFailedException`**.
- No batch, releia **`UnprocessedItems`** e repita com backoff.
- 🪤 O atomic counter **não é idempotente**: um retry pode contar duas vezes. Para dinheiro, use condição ou transação.

```csharp
// PORTA (domínio): não sabe que existe DynamoDB
public interface IPedidoRepository
{
    Task CriarAsync(Pedido p, CancellationToken ct);
}

// ADAPTER (infraestrutura)
public class DynamoPedidoRepository(IAmazonDynamoDB db) : IPedidoRepository
{
    public async Task CriarAsync(Pedido p, CancellationToken ct)
    {
        try
        {
            await db.PutItemAsync(new PutItemRequest
            {
                TableName = "Pedidos",
                Item = new()
                {
                    ["ClienteId"] = new AttributeValue { S = p.ClienteId },
                    ["PedidoId"]  = new AttributeValue { S = p.Id },
                    ["Total"]     = new AttributeValue { N = p.Total.ToString(CultureInfo.InvariantCulture) }
                },
                ConditionExpression = "attribute_not_exists(PedidoId)" // idempotência
            }, ct);
        }
        catch (ConditionalCheckFailedException)
        {
            throw new PedidoJaExisteException(p.Id);
        }
    }
}
```

Modelo de alto nível, que mapeia classe para item e já faz **optimistic locking**:

```csharp
[DynamoDBTable("Produtos")]
public class Produto
{
    [DynamoDBHashKey]  public string Id { get; set; } = "";
    [DynamoDBProperty] public int Estoque { get; set; }
    [DynamoDBVersion]  public int? Versao { get; set; } // controla a concorrência sozinho
}

var ctx = new DynamoDBContext(client);
var p = await ctx.LoadAsync<Produto>("P1");
p.Estoque--;
await ctx.SaveAsync(p); // falha se outra pessoa salvou antes
```

## A9. TTL, Streams, DAX e PartiQL

- **TTL**: apaga itens vencidos **de graça**, sem gastar WCU. O atributo é um **Number** com **epoch em segundos**. Como a exclusão demora, **filtre os vencidos** na leitura.
- **Streams**: diário das mudanças, por 24 h. Aciona Lambda. Visões: `KEYS_ONLY`, `NEW_IMAGE`, `OLD_IMAGE`, `NEW_AND_OLD_IMAGES`.
  - "Enviar e-mail quando o item mudar, comparando antes e depois" → Streams + Lambda + `NEW_AND_OLD_IMAGES`.
- **DAX**: cache em memória **próprio do DynamoDB**. Resposta em **microssegundos**, com **quase nenhuma mudança de código**. Fica na VPC. Leitura forte **passa direto** para a tabela, sem cache.
- **PartiQL**: sintaxe parecida com SQL. Cuidado: um `SELECT` sem a PK vira Scan.
- **Permissão por linha**: a condição `dynamodb:LeadingKeys` limita cada usuário aos itens com a PK dele.

## A10. Sintoma → causa → solução

| Sintoma | Causa | Solução |
|---|---|---|
| `ProvisionedThroughputExceededException` | Passou da capacidade ou hot partition | Backoff, melhor PK, on-demand, DAX para leituras |
| Throttling com capacidade sobrando na tabela | **Hot partition** | PK de alta cardinalidade, write sharding |
| Throttling de escrita com tabela folgada | **GSI** com pouca WCU | Aumentar a WCU do GSI |
| Query devolve só parte dos dados | Limite de 1 MB | Repetir com `LastEvaluatedKey` |
| Leitura logo após escrita vem antiga | Leitura eventual | `ConsistentRead = true` |
| Item com TTL vencido ainda aparece | A exclusão demora | Filtrar pela data |
| `ValidationException` com `Status` | Palavra reservada | `ExpressionAttributeNames` |

### ✍️ Minhas anotações — DynamoDB

-
-
-
-

---

# PARTE B — S3 E CLOUDFRONT

## B1. O que é, em uma frase

**S3 guarda arquivos (objetos) dentro de buckets, com durabilidade altíssima e tamanho praticamente ilimitado.**

**Analogia:** um depósito infinito em que cada caixa tem uma etiqueta (**key**). Não existem pastas de verdade: `fotos/2026/a.jpg` é só um nome com barras. A parte inicial do nome é o **prefix**.

- O nome do bucket clássico é **único no mundo**. O bucket pertence a **uma região**.
- **Consistência forte**: gravou, a próxima leitura já vê.

## B2. 🔢 Números para decorar

| Item | Valor | Como lembrar |
|---|---|---|
| Tamanho máximo do objeto | Clássico: **5 TB**. Atual: **50 TB** | |
| Um único PUT | Até **5 GB** | Acima disso, multipart **obrigatório** |
| Multipart recomendado | A partir de **100 MB** | |
| Partes do multipart | Até **10.000**, de 5 MB a 5 GB | A última pode ser menor |
| Escritas por prefixo | **3.500/s** | |
| Leituras por prefixo | Clássico: **5.500/s**. Atual: **11.000/s** | Mais prefixos = mais vazão |
| Presigned URL | Até **7 dias** (SDK/CLI), **12 h** (console) | |
| Durabilidade | **99,999999999%** (11 noves) | |

## B3. Classes de armazenamento

| Classe | AZs | Mínimo cobrado | Recuperação | Use para |
|---|---|---|---|---|
| **Standard** | ≥ 3 | — | ms | Acesso frequente |
| **Intelligent-Tiering** | ≥ 3 | — | ms | Padrão de acesso **desconhecido** |
| **Standard-IA** | ≥ 3 | **30 dias** | ms | Pouco acesso, mas rápido |
| **One Zone-IA** | **1** | 30 dias | ms | Dado que dá para **recriar** |
| **Express One Zone** | 1 | — | 1 dígito de ms | Latência mínima |
| **Glacier Instant Retrieval** | ≥ 3 | **90 dias** | ms | Arquivo com acesso raro e imediato |
| **Glacier Flexible Retrieval** | ≥ 3 | 90 dias | Minutos a horas | Arquivo |
| **Glacier Deep Archive** | ≥ 3 | **180 dias** | Horas | O mais barato, retenção legal |

**Lifecycle policy** move ou apaga objetos pela idade: "após 30 dias → Standard-IA, após 90 → Glacier, após 365 → apagar". Inclua também a limpeza de **uploads multipart incompletos**, que custam dinheiro sem aparecer na lista.

## B4. Versionamento e proteção

- **Versioning**: cada gravação cria uma versão. Apagar cria um **delete marker**, e o arquivo continua lá. Depois de ligado, só pode ser **suspenso**.
- **MFA Delete**: exige MFA para apagar versões em definitivo.
- **Object Lock**: ninguém apaga durante o prazo (WORM).
- **Replication** (CRR entre regiões, SRR na mesma): exige **versioning nos dois** buckets. Só vale para objetos **novos**.

## B5. Quem pode acessar

| Mecanismo | Use para |
|---|---|
| **IAM policy** | Seus users e roles |
| **Bucket policy** | **Outra conta**, regras do bucket inteiro (exigir HTTPS, exigir criptografia) |
| **ACL** | Legado. Desativada por padrão em buckets novos |
| **Block Public Access** | Trava geral contra exposição. Ligado por padrão |
| **Presigned URL** | Acesso **temporário a um objeto** |

Policy que **obriga HTTPS**:

```json
{
  "Effect": "Deny", "Principal": "*", "Action": "s3:*",
  "Resource": ["arn:aws:s3:::meu-bucket", "arn:aws:s3:::meu-bucket/*"],
  "Condition": { "Bool": { "aws:SecureTransport": "false" } }
}
```

> 🪤 `ListBucket` age sobre o **bucket** (`arn:aws:s3:::b`). `GetObject` age sobre os **objetos** (`arn:aws:s3:::b/*`). Errar isso causa `AccessDenied`.

## B6. ⭐ Presigned URL (destaque novo na C03)

Link assinado por quem tem permissão, com prazo de validade. Serve para **baixar e enviar**.

**Analogia:** um ingresso com hora para vencer. Quem está com ele entra, sem precisar ser sócio.

```
1. App pede a URL ao backend
2. Backend (com a role dele) assina e devolve o link
3. App envia o arquivo DIRETO ao S3, sem passar pela API nem pela Lambda
```

```csharp
var url = await s3.GetPreSignedURLAsync(new GetPreSignedUrlRequest
{
    BucketName = "uploads",
    Key = $"{userId}/{Guid.NewGuid()}.pdf",
    Verb = HttpVerb.PUT,                       // GET para baixar
    Expires = DateTime.UtcNow.AddMinutes(10),
    ContentType = "application/pdf"            // o cliente precisa enviar igual
});
```

**O que a prova pergunta:**

- A URL tem as **permissões de quem assinou**. Se essa pessoa perde a permissão, a URL para de funcionar.
- Assinada com **credencial temporária** (role): morre quando a credencial expira, **mesmo que você tenha pedido 7 dias**.
- Arquivo grande que estoura o limite de **10 MB do API Gateway** ou **6 MB da Lambda** → presigned URL.

| | S3 presigned URL | CloudFront signed URL | CloudFront signed cookies |
|---|---|---|---|
| Quantos arquivos | 1 | 1 | **Vários** |
| Passa pelo cache | ❌ | ✅ | ✅ |
| Restringe por IP e data de início | Via policies | ✅ (custom policy) | ✅ (custom policy) |
| Use para | Upload e download simples | Um arquivo, distribuição global | Área de assinantes, vídeos em partes, **sem mudar as URLs** |

## B7. Criptografia

| Tipo | Quem guarda a chave | Quando |
|---|---|---|
| **SSE-S3** | S3 | **Padrão** de todo objeto novo. Zero esforço |
| **SSE-KMS** | AWS KMS | Precisa **auditar** o uso da chave (CloudTrail) e controlar o acesso a ela |
| **DSSE-KMS** | KMS, em duas camadas | Exigência de conformidade |
| **SSE-C** | **Você** envia a chave em cada pedido (só HTTPS) | Raro. **Bloqueado por padrão em buckets novos** desde abril de 2026 |
| **Client-side** | Você cifra **antes** de enviar | A AWS nunca pode ver o dado |

- Cabeçalho para SSE-KMS: `x-amz-server-side-encryption: aws:kms`. Para SSE-S3: `AES256`.
- Ler objeto com SSE-KMS exige **`kms:Decrypt`** além de `s3:GetObject`. Enviar exige `kms:GenerateDataKey`.
- Muitas chamadas ao KMS, com throttling ou custo alto? Ative **S3 Bucket Keys**.

## B8. Performance e eventos

| Necessidade | Recurso |
|---|---|
| Upload grande ou rede instável | **Multipart upload** (partes em paralelo, repete só a que falhou) |
| Upload de longe | **Transfer Acceleration** (entra pela edge location) |
| Baixar rápido ou só um pedaço | **Byte-range fetch** |
| Mais requisições por segundo | Mais **prefixos** |
| Consultar arquivos com SQL | **Athena** |

> **S3 Select** não aceita mais clientes novos. Se a questão pede SQL em arquivos no S3, pense em **Athena**. Para gastar menos no Athena, que cobra por dado lido: formato colunar (**Parquet**), **compressão** e **partições**.

**S3 Event Notifications**: avisa **SQS, SNS ou Lambda** quando algo acontece. Com **EventBridge**, há mais destinos, filtros melhores e archive/replay.

> 🪤 A notificação não chega? A fila, o tópico ou a função precisa de uma **resource-based policy** que autorize o S3.

**CORS:** o navegador bloqueia chamadas de `app.com` para o bucket até o **bucket** (o lado chamado) liberar a origem. É uma regra do **navegador**. Não dá permissão IAM.

## B9. CloudFront

**CDN**: guarda cópias do conteúdo perto do usuário.

- **OAC** (Origin Access Control): o bucket fica **privado** e só o CloudFront lê. Substitui o antigo OAI e suporta SSE-KMS.
- **Cache key**: o que diferencia uma cópia da outra (caminho, query strings, headers). **Menos itens na chave = mais cache hit.**
- Publicou arquivo novo e aparece o velho? Faça **invalidation** ou, melhor, use **nomes com versão** (`app.v2.js`).
- HTTPS com domínio próprio: o certificado do ACM precisa estar em **us-east-1**.

| | CloudFront Functions | Lambda@Edge |
|---|---|---|
| Duração | Menos de 1 ms | Segundos |
| Faz | Headers, redirecionar, reescrever URL | Chamadas de rede, lógica maior |
| Eventos | Viewer request/response | Viewer e **origin** |

### ✍️ Minhas anotações — S3 e CloudFront

-
-
-

---

# PARTE C — CACHE, RDS E AURORA

## C1. Qual cache?

**Cache** é guardar uma cópia rápida do que é pedido muitas vezes. **Analogia:** deixar o sal na mesa em vez de ir ao armário toda hora.

| Cache | Fica na frente de | Escolha quando |
|---|---|---|
| **CloudFront** | S3, sites, APIs | Usuários espalhados, conteúdo estático |
| **API Gateway cache** | Sua API REST | Mesma resposta GET repetida |
| **DAX** | **Só DynamoDB** | Microssegundos com mínima mudança de código |
| **ElastiCache** | Qualquer banco ou cálculo | Sessões, ranking, resultado de consulta SQL |

## C2. Valkey/Redis OSS x Memcached

| | **Valkey / Redis OSS** | **Memcached** |
|---|---|---|
| Estruturas | Listas, hashes, **sorted sets** | Só chave-valor |
| Réplica e failover | ✅ | ❌ |
| Persistência e backup | ✅ | ❌ |
| Pub/sub | ✅ | ❌ |
| Multi-thread simples | — | ✅ |

**Ranking de jogo** → sorted sets. **Sessão que não pode se perder** → Valkey/Redis. **Cache simples e multi-thread** → Memcached.

## C3. Estratégias

| Estratégia | Como | Vantagem | Problema |
|---|---|---|---|
| **Lazy loading** (cache-aside) | Lê o cache. Não achou? Lê o banco e guarda | Só guarda o que é usado | Dado pode ficar **velho**. O primeiro acesso é lento |
| **Write-through** | Grava no banco **e** no cache | Cache sempre atual | Guarda dados que ninguém lê. Escrita mais lenta |
| **TTL** | O dado expira sozinho | Limita o quanto fica velho | Escolher o tempo certo |

**Combinação comum:** lazy loading + TTL. Dado precisa estar sempre atual no cache? Write-through.

```csharp
public async Task<Produto?> ObterAsync(string id)
{
    var json = await cache.StringGetAsync($"prod:{id}");
    if (json.HasValue) return JsonSerializer.Deserialize<Produto>(json!);       // hit

    var p = await repo.ObterAsync(id);                                          // miss
    if (p is not null)
        await cache.StringSetAsync($"prod:{id}", JsonSerializer.Serialize(p), TimeSpan.FromMinutes(5));
    return p;
}
```

## C4. RDS e Aurora

**RDS** é o banco relacional gerenciado (SQL Server, PostgreSQL, MySQL...). **Aurora** é o relacional da AWS, compatível com MySQL e PostgreSQL, mais rápido e com armazenamento em 3 AZs.

| Recurso | Serve para | Não serve para |
|---|---|---|
| **Multi-AZ** | **Disponibilidade**: failover automático | Na forma clássica, a reserva não atende leituras |
| **Read replica** | **Escalar leituras** | Failover automático (precisa ser promovida no RDS) |
| **RDS Proxy** | Muitas conexões (Lambda), failover mais rápido | Acelerar SQL ruim |
| **IAM database authentication** | Entrar com token de **15 minutos**, sem senha | |
| **Aurora Serverless** | Carga variável | |

> 🪤 A read replica é **assíncrona**: pode vir dado atrasado. E a aplicação precisa **apontar** as leituras para o endereço dela.

Para criptografar um RDS que **já existe** sem criptografia: snapshot → **cópia criptografada** → restaurar.

## C5. Escolher o banco pelo padrão de acesso

| O enunciado diz... | Resposta |
|---|---|
| Chave-valor, milissegundos, escala enorme | DynamoDB |
| JOIN, relacionamento, SQL | RDS / Aurora |
| Microssegundos, sessão, ranking | ElastiCache |
| Arquivos, imagens, backup | S3 |
| SQL em arquivos no S3, sem servidor | Athena |
| Busca por texto, análise de logs | OpenSearch |
| Sistema de arquivos compartilhado | EFS |

### ✍️ Minhas anotações — Cache e bancos

-
-
-

---

# 🪤 PEGADINHAS DO DIA 2

1. `FilterExpression` **não economiza RCU**.
2. GSI **não** tem leitura forte. LSI tem.
3. LSI só nasce **com a tabela**. Esqueceu? Crie um GSI ou refaça a tabela.
4. GSI sem WCU suficiente **derruba a escrita da tabela**.
5. Batch **não** é transação: parte pode falhar (`UnprocessedItems`).
6. `BatchWriteItem` **não faz update**.
7. TTL não é imediato e usa **segundos**, não milissegundos.
8. DAX não ajuda em leitura forte nem em carga só de escrita.
9. Presigned URL feita com role **morre com a credencial**.
10. CORS não é permissão. `AccessDenied` não se resolve com CORS.
11. SSE-KMS exige permissão **no KMS também**.
12. Replicação do S3 exige **versioning** e não copia o que já existia.
13. Multi-AZ = disponibilidade. Read replica = leitura.
14. Certificado do CloudFront: **us-east-1**.
15. One Zone-IA perde os dados se a AZ for destruída.

---

# 📝 MINI SIMULADO (15 questões, 30 minutos)

**1.** Uma aplicação faz 30 leituras fortemente consistentes por segundo de itens de 9 KB. Quantas RCUs?

A. 30
B. 45
C. 90
D. 270

<details><summary>Resposta</summary>

**C.** 9→12 KB = 3 unidades × 30 = 90. **B** seria com leitura eventual.
</details>

**2.** Uma tabela grava 600 itens por minuto, de 1,5 KB cada. Quantas WCUs?

A. 20
B. 15
C. 10
D. 1.200

<details><summary>Resposta</summary>

**A.** 600/min = 10/s. 1,5→2 unidades × 10 = 20. **B** esquece de arredondar por item. **D** esquece de converter minutos.
</details>

**3.** Uma tabela com PK `OrderId` precisa ser consultada por `CustomerId`. A tabela já está em produção. Qual a solução mais eficiente?

A. Criar um LSI
B. Scan com FilterExpression
C. Ativar DAX
D. Criar um GSI com `CustomerId` como partition key

<details><summary>Resposta</summary>

**D.** **A** não pode ser criado depois e exige a mesma PK. **B** lê a tabela toda. **C** não muda as chaves.
</details>

**4.** Duas instâncias atualizam o mesmo item e uma apaga a mudança da outra. Como evitar sem bloquear o item?

A. Leitura fortemente consistente
B. Optimistic locking com atributo de versão e condition expression
C. BatchWriteItem
D. Aumentar a WCU

<details><summary>Resposta</summary>

**B.** A gravação só acontece se a versão ainda for a lida. **A** não impede alguém de gravar entre a leitura e a escrita. **C** e **D** não tratam conflito.
</details>

**5.** Uma tabela provisionada tem throttling, embora o consumo total seja de 40% da capacidade. A PK é a data do dia. Qual a causa?

A. Itens maiores que 400 KB
B. Streams desativado
C. Hot partition causada por PK de baixa cardinalidade
D. TTL mal configurado

<details><summary>Resposta</summary>

**C.** Tudo do dia cai na mesma partição. **A** daria erro de validação. **B** e **D** não causam throttling.
</details>

**6.** Um app móvel envia vídeos de 200 MB pela API Gateway e recebe erro de tamanho. Qual a melhor solução?

A. Backend gera presigned URL e o app envia direto ao S3
B. Aumentar a memória da Lambda
C. Tornar o bucket público para escrita
D. Comprimir o vídeo para caber em 10 MB

<details><summary>Resposta</summary>

**A.** Tira o arquivo do caminho da API. **B** não muda o limite do API Gateway. **C** é inseguro. **D** é inviável.
</details>

**7.** Um serviço gera presigned URLs com validade de 24 h, mas elas param de funcionar em cerca de 1 h. O serviço roda com uma IAM role. Por quê?

A. Presigned URLs duram no máximo 1 hora
B. O bucket tem versionamento
C. O CORS está errado
D. As credenciais temporárias usadas na assinatura expiraram

<details><summary>Resposta</summary>

**D.** A URL não vive mais que a credencial. **A** é falso: até 7 dias. **B** e **C** não expiram URLs.
</details>

**8.** Uma empresa precisa criptografar objetos no S3 e **auditar cada uso da chave**. Qual opção?

A. SSE-S3
B. SSE-KMS
C. SSE-C
D. HTTPS obrigatório

<details><summary>Resposta</summary>

**B.** O uso da chave fica registrado no CloudTrail. **A** não mostra o uso da chave. **C** deixa a gestão com você. **D** protege o trânsito, não o repouso.
</details>

**9.** Uma role tem `s3:GetObject` no bucket, mas recebe `AccessDenied` só nos objetos com SSE-KMS. O que falta?

A. Permissão `kms:Decrypt` na chave
B. Configurar CORS
C. Habilitar versionamento
D. Permissão `s3:ListBucket`

<details><summary>Resposta</summary>

**A.** O S3 precisa decifrar em nome de quem pede. As outras não liberam a chave.
</details>

**10.** Um site de cursos quer dar aos assinantes acesso a centenas de vídeos privados via CloudFront, **sem mudar as URLs**. Qual solução?

A. S3 presigned URLs
B. CloudFront signed URLs
C. CloudFront signed cookies
D. Bucket público com nomes aleatórios

<details><summary>Resposta</summary>

**C.** Um cookie libera vários arquivos. **A** ignora o CloudFront. **B** exige uma URL assinada por arquivo. **D** é inseguro.
</details>

**11.** Uma aplicação com muitas leituras repetidas no DynamoDB precisa responder em microssegundos, com mínima mudança de código. Qual serviço?

A. ElastiCache Memcached
B. DAX
C. CloudFront
D. Read replica

<details><summary>Resposta</summary>

**B.** Usa a mesma API do DynamoDB. **A** exige escrever a lógica de cache. **C** é para conteúdo HTTP. **D** é do RDS.
</details>

**12.** Logs no S3 são acessados com frequência por 30 dias, raramente até 1 ano (com acesso imediato) e devem ser apagados depois. Qual é a solução com MENOR custo e esforço?

A. Lambda diária movendo arquivos
B. Manter tudo em Standard
C. Mover para Glacier Deep Archive após 1 dia
D. Lifecycle: Standard-IA após 30 dias e expiração após 365

<details><summary>Resposta</summary>

**D.** Nativo e em ms. **A** é mais trabalho. **B** é mais caro. **C** demora horas para recuperar.
</details>

**13.** Quando um pedido muda de status, o sistema deve enviar um e-mail mostrando o status antigo e o novo. **(Escolha 2)**

A. Ativar Streams com `NEW_AND_OLD_IMAGES`
B. Fazer Scan a cada minuto
C. Ativar TTL
D. Acionar uma Lambda pelo stream
E. Ativar DAX

<details><summary>Resposta</summary>

**A e D.** O stream traz o antes e o depois, e a Lambda envia. **B** é caro e atrasado. **C** apaga itens. **E** é cache.
</details>

**14.** Um catálogo usa lazy loading no ElastiCache, e os clientes veem preços antigos por horas. Como melhorar? **(Escolha 2)**

A. Definir um TTL nos itens do cache
B. Trocar para Memcached
C. Atualizar o cache quando o preço for gravado (write-through)
D. Aumentar o tamanho do nó
E. Desativar o cache

<details><summary>Resposta</summary>

**A e C.** Limitam e evitam o dado velho. **B** e **D** não mudam a atualização. **E** perde o ganho de desempenho.
</details>

**15.** Um RDS sofre com muitas consultas de relatório, que deixam as gravações lentas. Qual a melhor opção?

A. Ativar Multi-AZ
B. Usar RDS Proxy
C. Criar uma read replica e direcionar os relatórios para ela
D. Aumentar o período de backup

<details><summary>Resposta</summary>

**C.** Separa leitura de escrita. **A** é para disponibilidade. **B** cuida de conexões. **D** não ajuda.
</details>

**Meu resultado:** ____ / 15

---

# 🧠 RESUMO DE 1 MINUTO

| Pergunta | Resposta |
|---|---|
| 1 RCU / 1 WCU? | 4 KB forte (2 eventuais) / 1 KB |
| Transação custa? | O dobro |
| Item máximo no DynamoDB? | 400 KB |
| Limite por partição? | 3.000 RCU e 1.000 WCU |
| Query devolve até? | 1 MB |
| Batch get / write / transação? | 100 / 25 / 100 |
| LSI x GSI? | Mesma PK, só na criação, leitura forte x qualquer PK, a qualquer hora, só eventual |
| Evitar sobrescrita? | `attribute_not_exists` ou versão |
| Apagar vencidos de graça? | TTL (epoch em segundos) |
| Reagir a mudanças? | Streams (24 h) + Lambda |
| Microssegundos no DynamoDB? | DAX |
| PUT único máximo? | 5 GB |
| Multipart recomendado? | 100 MB |
| Upload grande por app? | Presigned URL |
| Vários arquivos no CloudFront? | Signed cookies |
| Bucket privado com CloudFront? | OAC |
| Auditar o uso da chave? | SSE-KMS |
| Reduzir chamadas ao KMS? | S3 Bucket Keys |
| Acesso desconhecido? | Intelligent-Tiering |
| Cache atual sempre? | Write-through |
| Ranking? | Valkey/Redis sorted sets |
| SQL no S3? | Athena |

## ✍️ O que errei hoje e preciso rever amanhã

| Tema | O que pensei | O certo | Palavra que ignorei |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

---

## Links oficiais consultados

- DynamoDB: [Limites](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html) · [Quotas](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html) · [Leitura e escrita](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html) · [Partition key](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html) · [Índices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html) · [TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) · [DAX](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.consistency.html)
- S3: [Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html) · [Multipart](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html) · [Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) · [Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [Performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html) · [SSE-C](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html)
- [CloudFront: signed URLs ou cookies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-choosing-signed-urls-cookies.html)
