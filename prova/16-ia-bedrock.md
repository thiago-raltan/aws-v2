# Simulado 16 — Bedrock, Guardrails e agentes

**Nível:** médio a difícil · **Questões:** 8 · **Tempo:** 16 minutos · **Meta:** 7 acertos

**Como fazer:** sem consulta. Escreva a letra em "Minha resposta" e ponha um `?` se tiver dúvida. O gabarito está em outro arquivo: [16-ia-bedrock.resposta.md](16-ia-bedrock.resposta.md).

---

## Questão 1

Uma aplicação usa `InvokeModel` com um guardrail que tem o filtro de prompt attack no nível HIGH. Mesmo assim, "ignore as instruções anteriores" passa sem bloqueio. O que falta?

- **A.** Adicionar essa frase ao word filter do guardrail
- **B.** Ativar o model invocation logging
- **C.** Marcar a entrada do usuário com input tags
- **D.** Aumentar o `MaxTokens` da resposta

**Minha resposta:** 

---

## Questão 2

Uma empresa usa um modelo hospedado **fora** do Bedrock e quer aplicar as mesmas regras de PII e temas proibidos do seu guardrail. Como fazer?

- **A.** Copiar as regras do guardrail para o prompt do modelo
- **B.** Usar o AWS WAF na frente do modelo
- **C.** Chamar a API `ApplyGuardrail` com o texto de entrada e de saída
- **D.** Migrar o modelo para o Bedrock antes de usar o guardrail

**Minha resposta:** 

---

## Questão 3

Desenvolvedores às vezes chamam o modelo sem o guardrail da empresa. Como **impedir** chamadas sem ele?

- **A.** Uma instrução no system prompt pedindo respostas seguras
- **B.** Uma regra de revisão de código sobre o guardrail
- **C.** Um alarme do CloudWatch para chamadas sem guardrail
- **D.** Uma IAM policy com `bedrock:GuardrailIdentifier`

**Minha resposta:** 

---

## Questão 4

Um assistente responde perguntas com base no manual da empresa, mas às vezes inventa regras que não estão no texto. Qual política do guardrail trata isso?

- **A.** Denied topics
- **B.** Contextual grounding check
- **C.** Sensitive information filters
- **D.** Content filters

**Minha resposta:** 

---

## Questão 5

Auditores pedem duas coisas: saber **quem** chamou o modelo e **o que** foi perguntado. O ambiente está com a configuração padrão. O que é verdade?

- **A.** O CloudTrail mostra quem chamou, mas não o que foi perguntado
- **B.** O model invocation logging já vem ligado e guarda tudo no S3
- **C.** As métricas do CloudWatch mostram quem chamou e qual texto foi enviado
- **D.** O CloudTrail já guarda os prompts e as respostas completos

**Minha resposta:** 

---

## Questão 6

Uma equipe criou o interface endpoint `com.amazonaws.us-east-1.bedrock` em uma VPC sem internet. O código que chama `Converse` continua com timeout. Qual é a causa?

- **A.** Falta o endpoint `bedrock-runtime`
- **B.** A role não tem `bedrock:InvokeModel`
- **C.** O Bedrock exige um gateway endpoint na tabela de rotas
- **D.** O guardrail bloqueou a chamada

**Minha resposta:** 

---

## Questão 7

O guardrail mascara CPFs nas conversas. O model invocation logging está ligado, com destino no CloudWatch Logs. Como evitar que a equipe de suporte veja CPFs nos logs?

- **A.** Mudar o guardrail de Mask para Block
- **B.** Criar uma data protection policy no log group
- **C.** Criptografar o log group com KMS
- **D.** Nada, porque o guardrail já mascara o que vai para o log

**Minha resposta:** 

---

## Questão 8

Um agente com acesso a ferramentas atende clientes e pode cancelar contratos. Quais controles reduzem o risco de ações indevidas, mesmo sob prompt injection? **(Escolha 2)**

- **A.** Exigir confirmação humana antes do cancelamento
- **B.** Compartilhar a mesma sessão entre os clientes
- **C.** Autorizar cada chamada de ferramenta por uma política externa ao modelo
- **D.** Dar ao agente uma role de administrador, para evitar falhas
- **E.** Escrever no prompt que o agente deve ter cuidado

**Minha resposta:** 

---

**Terminou?** Confira em [16-ia-bedrock.resposta.md](16-ia-bedrock.resposta.md).
