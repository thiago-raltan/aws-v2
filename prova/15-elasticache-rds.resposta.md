# Respostas 15 — ElastiCache, RDS e Aurora

Abra só depois de responder o [15-elasticache-rds.md](15-elasticache-rds.md).

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| **Resposta** | C | B | A | C | D | B | C e E | A |

### 1. Resposta: C

- ❌ **A.** Réplicas copiam os mesmos dados, sem mais espaço para chaves.
- ❌ **B.** Perde o ganho do cache.
- ✅ **C.** Os itens não lidos expiram e liberam memória.
- ❌ **D.** Enche ainda mais a memória.

> 🪤 **Onde o povo erra:** Pensar que TTL só serve para **dado velho**. Ele também controla **memória**.

### 2. Resposta: B

- ❌ **A.** Acaba com o pico, mas os dados ficam velhos.
- ✅ **B.** As chaves passam a expirar em momentos diferentes.
- ❌ **C.** O pico passa a ocorrer a cada 10 minutos.
- ❌ **D.** O comportamento de expiração seria o mesmo.

> 🪤 **Onde o povo erra:** É a mesma ideia do **jitter** no retry: o problema é todo mundo agir **ao mesmo tempo**.

### 3. Resposta: A

- ✅ **A.** A sessão fica fora da instância e sobrevive à troca. Use réplica para alta disponibilidade.
- ❌ **B.** Evita o sintoma, com custo maior, e falhas ainda derrubariam sessões.
- ❌ **C.** O disco também fica preso à instância e à AZ.
- ❌ **D.** A instância some do mesmo jeito.

> 🪤 **Onde o povo erra:** Sticky session parece resolver estado. Ela só **esconde** que a aplicação não é stateless.

### 4. Resposta: C

- ❌ **A.** Melhora a disponibilidade, não o atraso.
- ❌ **B.** Todas têm o mesmo atraso possível.
- ✅ **C.** A réplica é assíncrona e pode estar atrasada.
- ❌ **D.** Gerencia conexões, e o atraso continua.

> 🪤 **Onde o povo erra:** Tratar réplica como espelho instantâneo. É o mesmo raciocínio da **leitura eventual** do DynamoDB.

### 5. Resposta: D

- ❌ **A.** O erro seria de excesso de conexões, não de autenticação.
- ❌ **B.** Ele só é verificado ao abrir a conexão.
- ❌ **C.** Com autenticação IAM, não há senha fixa.
- ✅ **D.** O token do IAM vale 15 minutos. Gere um novo ao abrir cada conexão.

> 🪤 **Onde o povo erra:** Só as conexões **novas** falham: essa é a pista de credencial vencida.

### 6. Resposta: B

- ❌ **A.** Espera mais tempo pelo servidor errado.
- ✅ **B.** O failover muda o IP por trás do mesmo nome.
- ❌ **C.** A reserva clássica não aceita conexões diretas.
- ❌ **D.** O Multi-AZ já faz o failover sozinho.

> 🪤 **Onde o povo erra:** Culpar o banco. O failover funcionou. Quem guardou o **IP** foi a aplicação.

### 7. Resposta: C e E

- ❌ **A.** Segura as conexões por mais tempo.
- ❌ **B.** O DAX só funciona com DynamoDB.
- ✅ **C.** Evita repetir a consulta.
- ❌ **D.** Trata disponibilidade.
- ✅ **E.** Compartilha as conexões.

> 🪤 **Onde o povo erra:** Marcar **DAX** por ser "cache de banco". Ele é **exclusivo** do DynamoDB.

### 8. Resposta: A

- ✅ **A.** Têm sorted sets (ranking), réplicas com failover e persistência por backup.
- ❌ **B.** O ranking e o failover continuam sem solução.
- ❌ **C.** Mais nós não dão ordenação, réplica nem persistência.
- ❌ **D.** O DAX é cache do DynamoDB e não atende ao pedido.

> 🪤 **Onde o povo erra:** Deixar uma vantagem real do Memcached (multi-thread) pesar mais que os **requisitos** do enunciado.

---

# ⚔️ O QUE MAIS CONFUNDE

| Isto | Ou isto? | A diferença |
|---|---|---|
| Multi-AZ | Read replica | Disponibilidade × leitura, com atraso |
| DAX | ElastiCache | Só DynamoDB × qualquer fonte |
| RDS Proxy | ElastiCache | Conexões × consultas repetidas |
| Sticky session | Session store | Prende ao servidor × independe dele |
| TTL por dado velho | TTL por memória | Os dois motivos são válidos |
| Memcached | Valkey / Redis OSS | Simples, multi-thread × réplica, backup, sorted sets |

---

# 📊 MEU RESULTADO

**Acertos:** ____ / 8 · **Chutes certos (conte como erro):** ____

| Questão que errei | Por que errei (não sabia, confundi ou li errado) | O que vou lembrar |
|---|---|---|
| | | |
| | | |
| | | |

**Ficou abaixo de 7?** Releia o tema em [dia-2.md](../dias/dia-2.md) e refaça só as que errou.

---

## Links oficiais

- <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html>
- <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.concepts.html>
