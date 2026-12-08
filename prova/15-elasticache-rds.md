# Simulado 15 — ElastiCache, RDS e Aurora

**Nível:** médio a difícil · **Questões:** 8 · **Tempo:** 16 minutos · **Meta:** 7 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [15-elasticache-rds.resposta.md](15-elasticache-rds.resposta.md).

---

## Questão 1

Uma loja usa write-through para todos os produtos. O cache enche, há muitas evictions, e a maior parte dos itens guardados nunca é lida. Qual ajuste é o mais adequado?

- **A.** Aumentar o número de réplicas de leitura do cache
- **B.** Trocar para leitura direta no banco
- **C.** Adicionar TTL às chaves
- **D.** Gravar também os produtos inativos no cache

**Minha resposta:** 

---

## Questão 2

Milhares de chaves foram carregadas juntas no cache com TTL de 1 hora. A cada hora, o banco recebe um pico enorme. Como suavizar?

- **A.** Retirar o TTL de todas as chaves
- **B.** Somar um valor aleatório ao TTL de cada chave
- **C.** Reduzir o TTL de todas para 10 minutos
- **D.** Trocar Redis por Memcached

**Minha resposta:** 

---

## Questão 3

Uma aplicação web em um Auto Scaling group guarda a sessão na memória da instância, com sticky sessions. Usuários são deslogados quando o grupo reduz. Qual é a melhor solução?

- **A.** Guardar as sessões no ElastiCache for Valkey
- **B.** Desativar a redução automática do Auto Scaling group
- **C.** Guardar as sessões no disco EBS da instância
- **D.** Aumentar a duração do cookie de sticky session

**Minha resposta:** 

---

## Questão 4

O usuário altera o perfil e, ao recarregar a página, vê os dados antigos por um instante. As leituras vão para uma read replica do RDS. Qual é a correção mais adequada?

- **A.** Ativar Multi-AZ na read replica
- **B.** Criar mais read replicas
- **C.** Ler do banco principal logo após a escrita
- **D.** Colocar RDS Proxy entre a aplicação e a réplica

**Minha resposta:** 

---

## Questão 5

A aplicação usa IAM database authentication. Funciona ao iniciar, mas, após algum tempo, **novas** conexões do pool falham com erro de autenticação. As antigas seguem abertas. Por quê?

- **A.** O limite de conexões do banco foi atingido
- **B.** O token encerra as conexões abertas após 15 minutos
- **C.** A senha do banco foi rotacionada pelo Secrets Manager
- **D.** O código reutiliza um token que já venceu

**Minha resposta:** 

---

## Questão 6

Após um failover do RDS Multi-AZ, a aplicação continua tentando o servidor antigo por vários minutos. O código resolveu o endereço IP do banco na inicialização. O que fazer?

- **A.** Aumentar o timeout de conexão da aplicação
- **B.** Conectar sempre pelo nome DNS do endpoint, sem guardar o IP
- **C.** Trocar o endpoint pelo nome da instância reserva
- **D.** Promover uma read replica à mão a cada falha

**Minha resposta:** 

---

## Questão 7

Centenas de Lambdas simultâneas esgotam as conexões de um Aurora, e a mesma consulta de catálogo é repetida milhares de vezes. Quais ações tratam as duas causas? **(Escolha 2)**

- **A.** Aumentar o timeout das Lambdas
- **B.** Ativar DAX na frente do Aurora
- **C.** Guardar o resultado do catálogo no ElastiCache
- **D.** Ativar Multi-AZ no Aurora
- **E.** Colocar RDS Proxy entre as Lambdas e o banco

**Minha resposta:** 

---

## Questão 8

Uma aplicação precisa de um cache com ranking ordenado, failover automático e persistência. Um colega sugeriu Memcached por ser multi-thread. O que responder?

- **A.** Usar Valkey ou Redis OSS, com réplica
- **B.** Usar Memcached com snapshots diários no S3
- **C.** Usar Memcached com mais nós
- **D.** Usar DAX com um GSI para o ranking

**Minha resposta:** 

---

**Terminou?** Confira em [15-elasticache-rds.resposta.md](15-elasticache-rds.resposta.md).
