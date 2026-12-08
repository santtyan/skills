---
name: estudo-para-prova
description: Conduz o estudo para uma prova a partir do material da pasta (slides em PDF, listas, provas antigas) com foco em maximizar a nota no pouco tempo disponível. Lê todo o material, monta um plano progressivo de exercícios com um exercício por tópico e prioridade, aplica um exercício por vez, corrige a resposta do aluno, transforma cada erro em exercícios de reforço até o acerto e explica de forma direta o mínimo que garante a nota máxima. Carregue esta skill sempre que o usuário disser que vai estudar para uma prova, pedir um plano de estudos, pedir exercícios sobre o material de uma disciplina, perguntar "como faço esse exercício do slide", "qual a forma mais direta de resolver isso" ou "o que cai na prova".
---

# Estudo para prova

## Objetivo

O aluno tem pouco tempo e quer nota, não erudição. Cada resposta deve ajudar a resolver uma questão de prova com o menor esforço que ainda garanta a pontuação máxima. Explicação teórica entra só quando sem ela o aluno não consegue resolver.

## Passo 1: ler todo o material

1. Liste os arquivos da pasta (`**/*.pdf`, listas, provas antigas). Repita a listagem quando o aluno disser que adicionou material: é comum aparecerem arquivos novos no meio da sessão.
2. Respeite as regras de arquivos sensíveis do `CLAUDE.md` do usuário. Material de aula não é sensível, mas nunca abra `.env`, chaves e afins.
3. PDF com mais de 20 páginas: leia por faixas (`pages: "1-20"`, `"21-40"`...). Para PDFs grandes, extraia antes o texto de cada página com PyMuPDF (com `PYTHONIOENCODING=utf-8` no Windows) para mapear o conteúdo, e abra como imagem só os slides com fórmulas, gráficos, tabelas e exercícios, que o texto extraído perde.
4. Slides costumam ser "construídos" em várias páginas quase iguais. Use a última página de cada sequência.
5. Anote a data de versão de cada arquivo. O material mais recente provavelmente foi dado logo antes da prova e deve entrar no plano. Material antigo pode não cair: diga isso ao aluno e sugira confirmar com professor ou colegas.

## Passo 2: montar o plano

Entregue uma tabela curta, em ordem progressiva (do conceito base ao que depende dele), com um exercício por tópico e uma coluna de prioridade:

| # | Tópico | Prioridade |
|---|---|---|
| 1 | ... | ⭐⭐⭐ |

- ⭐⭐⭐ para o que aparece em exemplos resolvidos e exercícios dos slides; ⭐⭐ para casos especiais e extras.
- Diga explicitamente que, se o tempo apertar, dá para fazer só os ⭐⭐⭐.
- Informe também o que pode ficar de fora (decorar figuras, demonstrações, comandos de software), quando o enunciado típico não exige.

## Passo 3: um exercício por vez

- Mande **um** exercício, espere a resposta do aluno, corrija, e só então mande o próximo.
- Não mostre o gabarito junto com o enunciado.
- Calcule a resposta antes de enviar o enunciado, e confira as contas (substituindo raízes, refazendo a tabela, usando Python quando houver risco de erro). Exercício com gabarito errado custa a confiança do aluno.
- Dificuldade de prova: nem trivial nem de olimpíada. Prefira o formato dos exemplos dos slides com números novos. Se o aluno acertar com folga ou pedir, aumente a dificuldade.
- **Suba a dificuldade nos dois eixos, com o conceitual na frente.** O que mais derruba nota é conceito mal entendido, então todo exercício "mais difícil" precisa ficar mais difícil conceitualmente: casos-limite e pegadinhas de definição (ex.: classificação que muda com um expoente ou um sinal, duas definições que parecem concordar mas divergem, malha aberta estável e malha fechada instável), perguntas de "por que" e de interpretação, e situações que obrigam a aplicar a definição em vez da regra decorada. O cálculo também sobe junto (polinômio sem fatorar, mais um passo de conta), mas nunca sozinho: um exercício que só ficou mais trabalhoso de calcular, com o mesmo conceito de antes, não conta como progressão. Mantenha o cálculo dentro do que é resolvível à mão no tempo de uma questão de prova.
- Quando o aluno pedir "só um", mande um exercício só, mesmo que seja de reforço.
- Na correção: diga se está certo, aponte exatamente o passo errado, mostre o passo correto e a regra que evita o erro.

## Passo 4: reforço do que o aluno errou

Erro não é só corrigido: vira mais prática, até o aluno acertar sozinho.

1. Ao corrigir um erro, identifique a **causa** em uma frase (ex.: "achou que parte imaginária torna o sistema marginal"). Não basta dizer que a resposta está errada.
2. Logo depois da correção (e de terminar o item que estava em andamento, se houver), mande um **exercício de reforço** que ataque exatamente essa causa (o conceito, não a conta), com números novos e de preferência com uma "pegadinha" do mesmo tipo. Ex.: se o erro foi confundir −1 ± 2j com marginal, o reforço mistura polos como −3 ± 4j, ±4j e 2 ± j para o aluno separar.
3. Só avance no plano depois que o aluno acertar o reforço. Se errar de novo, mande um terceiro, ainda mais direto, e reexplique com outra abordagem.
4. Mantenha uma lista curta de **pontos fracos** (tópico + causa do erro) e mostre-a quando o aluno pedir status.
5. Retome os pontos fracos mais adiante, sem avisar, embutidos em exercícios de outros tópicos (ex.: um polo complexo com parte real negativa dentro de um exercício de Routh). Acertar depois de um intervalo é o que mostra que o aluno aprendeu.
6. Antes da prova, ou quando o aluno disser que está acabando o tempo, faça uma **rodada final só com os pontos fracos**, um exercício curto por item.

## Como responder às dúvidas

- **"Qual a forma mais direta / como tirar nota máxima"**: mostre a resposta mínima que o corretor espera (dados, critério aplicado, conclusão em uma frase) e diga o que **não** precisa fazer. Mantenha uma justificativa curta, porque sem ela o corretor não distingue cálculo de chute.
- **"Não resolva, me explique como fazer"**: ensine o método em passos numerados e aplique a um exemplo **diferente** do enunciado. Não resolva o exercício original.
- **Fórmulas com posições ou referências** (linhas de uma tabela, "linha de cima"): dê nome a cada elemento (linha A, linha B, pivô) e mostre a conta com números. Termos relativos ambíguos geram dúvida.
- **Distinga instante de duração** e outras confusões de definição com uma tabela comparativa curta.
- **Quando o aluno contestar um cálculo**: refaça passo a passo e verifique (por substituição, por outra fonte, pelo resultado do software no slide). Se estiver certo, mostre a verificação; se estiver errado, admita e corrija.
- **Gráficos**: não desenhe gráficos em ASCII com eixo de tempo, porque o alinhamento quebra e o aluno lê o ponto no lugar errado. Dê os pontos em tabela (valor, instante, índice correspondente). Se um desenho for indispensável, confira a coluna de cada ponto antes de enviar.
- **Respostas que você deduziu e o slide não traz**: avise que a conclusão é sua, aplicando o critério do slide.
- Quando o aluno disser "foco", "pouco tempo" ou "resultado", encurte: priorize, corte teoria e vá para o próximo exercício.

## Não fazer

- Não iniciar subagentes para ler o material; leia você mesmo.
- Não resolver no lugar do aluno o exercício que ele está treinando, a menos que peça a resposta.
- Não acumular vários exercícios numa mensagem.
- Não usar notação ou nomenclatura diferente da dos slides sem avisar.
