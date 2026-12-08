# Regras do projeto: guia de estudo AWS Certified Developer – Associate (DVA-C03)

## Público
- Aluno brasileiro, desenvolvedor .NET 8 (C#, xUnit, DDD, Clean Code, Ports & Adapters).
- Considere que ele parte do ZERO em AWS. Explique todo termo na primeira vez que aparecer.

## Linguagem
- Português do Brasil, simples, direto, frases curtas, tom de professor paciente.
- Termos técnicos da AWS ficam em inglês (como aparecem na prova), com a explicação em português.
- Uma analogia do dia a dia para cada conceito importante.

## Precisão (obrigatório)
- A prova é a DVA-C03 (vigente desde 01/12/2026). Use o guia oficial como fonte do escopo:
  https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html
- Antes de escrever números e limites, confira na documentação oficial da AWS com #fetch.
- Se um limite mudou recentemente, mostre os dois: "valor clássico que aparece em simulados" e "valor atual".
- Nunca invente limite, nome de API ou nome de métrica. Se não tiver certeza, escreva "(confirmar na documentação)".
- No fim de cada arquivo, liste os links oficiais consultados.

## Organização
- Um arquivo por dia em `dias/` (dia-1.md a dia-7.md), com espaço para anotações. Dias 6 e 7 são leves (fim de semana).
- Pegadinhas, mini simulado e resumo são por dia, não por serviço.

## Estrutura obrigatória de cada dia (siga o estilo de dias/dia-1.md)
1. "O que é, em uma frase" + analogia.
2. Quando usar / quando NÃO usar (comparação com serviços parecidos).
3. 🔢 Tabela de números e limites para decorar, com coluna "como lembrar".
4. Conceitos explicados do básico ao avançado, com diagramas em texto (ASCII) quando ajudar.
5. Exemplos de código em C# .NET 8 com AWS SDK for .NET (curtos, só o essencial, comentados).
   Quando fizer sentido, mostre o serviço AWS como um adapter (Ports & Adapters).
6. Comandos AWS CLI / trechos de SAM ou CloudFormation quando forem cobrados na prova.
7. Tabela "sintoma → causa → solução" (troubleshooting).
8. 🪤 Pegadinhas de prova (mínimo 12).
9. 📝 Mini simulado: 12 a 15 questões no estilo da prova (cenário + 4 alternativas, algumas "escolha 2"),
   com resposta dentro de <details><summary>Resposta</summary> ... </details> explicando por que as erradas estão erradas.
10. 🧠 Resumo de 1 minuto (flashcards em lista).

## Formato
- Markdown limpo, títulos numerados, tabelas sempre que houver comparação.
- Destaque com **negrito** o que precisa ser decorado.
- Não encha linguiça: tudo que estiver no arquivo deve ajudar a acertar questão.
