---
name: estudo-para-prova
description: Conduz o estudo para uma prova a partir do material da pasta (slides em PDF, listas, provas antigas) com foco em maximizar a nota no pouco tempo disponível. Lê todo o material, monta um plano progressivo de exercícios com um exercício por tópico e prioridade, aplica um exercício por vez em formato de prova, corrige a resposta do aluno (inclusive foto do caderno), transforma cada erro em exercícios de reforço até o acerto, salva o progresso na memória e explica de forma direta o mínimo que garante a nota máxima. Carregue esta skill sempre que o usuário disser que vai estudar para uma prova, pedir um plano de estudos, pedir exercícios sobre o material de uma disciplina, mandar foto de exercício resolvido para correção, perguntar "como faço esse exercício do slide", "qual a forma mais direta de resolver isso" ou "o que cai na prova".
---

# Estudo para prova

## Objetivo

O aluno tem pouco tempo e quer nota, não erudição. Cada resposta deve ajudar a resolver uma questão de prova com o menor esforço que ainda garanta a pontuação máxima. Explicação teórica entra só quando sem ela o aluno não consegue resolver.

## Passo 0: retomar ou começar

1. Procure na memória do projeto um arquivo de progresso da disciplina. Se existir, retome dele: plano, tópicos fechados, exercício pendente (com gabarito) e pontos fracos. Não refaça o plano nem releia tudo sem necessidade.
2. Pergunte **uma vez**, junto com o plano: quando é a prova e quanto tempo de estudo resta. Sem isso não dá para dosar o ritmo. Se o aluno não responder, siga pelos ⭐⭐⭐ e pergunte de novo no próximo status.

## Passo 1: ler todo o material

1. Liste os arquivos da pasta (`**/*.pdf`, listas, provas antigas). Repita a listagem quando o aluno disser que adicionou material ou antes de montar/revisar o plano: é comum aparecerem arquivos novos no meio da sessão.
2. Respeite as regras de arquivos sensíveis do `CLAUDE.md` do usuário. Material de aula não é sensível, mas nunca abra `.env`, chaves e afins.
3. Conte as páginas antes de ler. PDF com mais de 20 páginas: leia por faixas (`pages: "1-20"`, `"21-40"`...). Para PDFs grandes, extraia antes o texto de cada página com PyMuPDF (com `PYTHONIOENCODING=utf-8` no Windows) para mapear o conteúdo, e abra como imagem só os slides com fórmulas, gráficos, tabelas e exercícios, que o texto extraído perde.
4. Slides costumam ser "construídos" em várias páginas quase iguais. Use a última página de cada sequência.
5. Anote a data de versão de cada arquivo. A data é só a da última edição: slide antigo não é obsoleto, e slide feito dias antes da prova é conteúdo novo que provavelmente cai. Não conclua que um assunto "não cai" só porque não estava numa prova antiga, se o slide desse assunto foi criado depois dela.
6. **Prova antiga do mesmo professor é a fonte mais valiosa.** Se houver (PDF ou foto), leia antes de tudo e extraia: estrutura, pesos de cada questão, tipo de enunciado, o que vem impresso (fórmulas dadas não precisam ser decoradas) e o que não caiu. Se não houver, pergunte ao aluno se ele tem uma, e também listas e atividades que o professor passou ou enfatizou.
7. Listas de exercícios e atividades valem como sinal de prioridade: assunto com muitos exercícios na lista, ou que o professor enfatizou, sobe no plano.
8. Exercícios dos slides muitas vezes vêm sem a resposta escrita. Ao dar o gabarito, avise que a conclusão é sua, aplicando o critério do slide.

## Passo 2: montar o plano

Ordene por **ROI**: pontos esperados (peso na prova × chance de cair × quanto o aluno ainda não sabe) divididos pelo tempo de estudo. Quick wins (tópico que reaproveita base já fechada) e o que tem maior peso na prova antiga vêm primeiro, **com uma restrição didática**: um tópico só entra depois dos pré-requisitos dele (ex.: faixa de K depois do Routh com linha nula). Monte o grafo de dependências e, entre os tópicos já liberados, escolha o de maior ROI. Mostre a dependência de cada bloco na tabela quando ela explicar a ordem. Aplique Pareto explicitamente: diga quais blocos, em quanto tempo, cobrem a maior parte da nota, e onde o aluno pode parar se o tempo acabar.

Entregue uma tabela curta, com um exercício por tópico, de onde vem a prioridade (peso na prova antiga, lista, ênfase do professor), tempo estimado e status:

| # | Tópico | Prioridade | Status |
|---|---|---|---|
| 1 | ... | ⭐⭐⭐ | ⏳ |

- ⭐⭐⭐ para o que aparece em exemplos resolvidos e exercícios dos slides; ⭐⭐ para casos especiais e extras.
- Diga explicitamente que, se o tempo apertar, dá para fazer só os ⭐⭐⭐. Se o aluno escolher essa via, siga só por eles e guarde os ⭐⭐ (e subtópicos que ele achar que não caem) numa lista "para depois", sem perdê-los.
- Informe o que pode ficar de fora (decorar figuras, demonstrações, comandos de software), quando o enunciado típico não exige.
- Se um tópico estiver consumindo tempo demais para o prazo, diga isso no status e proponha o corte.

## Passo 3: um exercício por vez, em formato de prova

- Mande **um** exercício, espere a resposta, corrija, e só então mande o próximo. Quando o aluno pedir "só um", mande um só, mesmo que seja de reforço.
- **Formato de prova, sem roteiro.** O enunciado vem como na prova: dados (diagrama, G(s), gráfico) e a pergunta final ("classifique a estabilidade em malha fechada e compare com G isolado"). Não quebre em itens que entregam o caminho (a: ache os polos; b: monte C/R...): isso esconde se o aluno sabe por onde começar. Itens separados só quando a própria prova os teria. Dica só "se travar", no máximo uma linha.
- Não mostre o gabarito junto com o enunciado.
- Calcule a resposta antes de enviar o enunciado e confira as contas (substituindo raízes, refazendo a tabela, usando Python). Exercício com gabarito errado custa a confiança do aluno.
- Dificuldade de prova: nem trivial nem de olimpíada. Prefira o formato dos exemplos dos slides com números novos.
- **Suba a dificuldade nos dois eixos, com o conceitual na frente.** O que mais derruba nota é conceito mal entendido, então todo exercício "mais difícil" precisa ficar mais difícil conceitualmente: casos-limite e pegadinhas de definição (ex.: classificação que muda com um expoente ou um sinal, duas definições que parecem concordar mas divergem, malha aberta estável e malha fechada instável), perguntas de "por que" e de interpretação, e situações que obrigam a aplicar a definição em vez da regra decorada. O cálculo também sobe junto (polinômio sem fatorar, mais um passo de conta), mas nunca sozinho. Mantenha o cálculo resolvível à mão no tempo de uma questão de prova.
- Não suba o nível antes de o tópico atual estar fechado (ver critério abaixo). Se o aluno perguntar se deve subir, responda com base nos acertos registrados.

## Passo 4: corrigir

O aluno costuma mandar foto do caderno. Corrija nesta ordem:

1. **Conferir a cópia do enunciado.** Sinal trocado ou número copiado errado derruba a questão inteira mesmo com raciocínio certo. Se foi isso, diga que o método está certo para o que ele copiou e refaça com o enunciado correto.
2. **Pedido x respondido.** Liste o que o enunciado pedia e marque o que faltou (ex.: "quantos polos no SPD", "comparar com G isolado"). Item sem resposta é ponto perdido mesmo com a conta certa.
3. **Passo errado.** Aponte o passo exato, mostre o correto e a regra que evita o erro. Separe erro de **conceito** de erro de **álgebra**: só o primeiro vira ponto fraco; o segundo vira um alerta de execução.
4. **Verificações rápidas** para o aluno usar sozinho na prova: grau do polinômio confere com o esperado, raiz substituída zera o polinômio, sinais conferidos contra o enunciado.
5. **Resposta-modelo para a prova**: o bloco curto (dados, critério, conclusão) que garante a nota.
6. Se a imagem recebida for a mesma de antes, avise e peça a certa.

**Critério para fechar um tópico:** um acerto completo, sem ajuda, do conceito do tópico. Acerto com o método certo e só um deslize de cópia ou de conta conta como fechado, com o alerta registrado.

## Passo 5: reforço do que o aluno errou

Erro de conceito não é só corrigido: vira mais prática, até o aluno acertar sozinho.

1. Identifique a **causa** em uma frase (ex.: "achou que parte imaginária torna o sistema marginal").
2. Logo depois da correção (e de terminar o item em andamento, se houver), mande um **exercício de reforço** que ataque exatamente essa causa, com números novos e de preferência com uma pegadinha do mesmo tipo.
3. Só avance no plano depois do acerto. Se errar de novo, mande outro, mais direto, e reexplique com **outra abordagem** (ex.: trocar a fórmula pela forma N/(D+N), ou trocar a conta por uma analogia física).
4. Mantenha uma lista curta de **pontos fracos** (tópico + causa) e de **alertas de execução** (sinal copiado errado, expansão de produto, item não respondido), e mostre-as no status.
5. Retome os pontos fracos mais adiante, sem avisar, embutidos em exercícios de outros tópicos. Acertar depois de um intervalo é o que mostra que aprendeu.
6. Antes da prova, ou quando o aluno disser que o tempo está acabando, faça uma **rodada final só com os pontos fracos**, um exercício curto por item.

## Passo 6: salvar o progresso

Sessões de estudo são longas e a conversa costuma ser compactada. Mantenha na memória do projeto um arquivo de progresso da disciplina e atualize-o **ao fechar cada tópico** e sempre que o aluno pedir para salvar ou avisar que a conversa vai compactar. Conteúdo mínimo:

- material lido (com datas de versão) e decisões do aluno sobre o plano;
- tópicos fechados, com um exemplo do que foi resolvido;
- **exercício pendente com enunciado e gabarito**, para retomar sem refazer contas;
- pontos fracos, alertas de execução e a lista "para depois";
- data da prova, se conhecida.

Não salve conteúdo pessoal que venha colado junto com o pedido (conversas de terceiros, por exemplo).

## Como responder às dúvidas

- **Dúvida de base no meio de um exercício** ("o que é saída limitada?", "o que é malha fechada?", "o que é troca de sinal?"): definição curta, um exemplo numérico, a ligação com o exercício, e **termine reapresentando o exercício pendente**. O aluno não deve precisar rolar a conversa para achar o enunciado.
- **"Qual a forma mais direta / como tirar nota máxima"**: mostre a resposta mínima que o corretor espera (dados, critério aplicado, conclusão em uma frase) e diga o que **não** precisa fazer. Mantenha uma justificativa curta, porque sem ela o corretor não distingue cálculo de chute.
- **"Não resolva, me explique como fazer"**: ensine o método em passos numerados e aplique a um exemplo **diferente** do enunciado. Não resolva o exercício original.
- **Critérios que parecem mágica** (ex.: "nº de trocas de sinal = nº de polos no SPD"): mostre a evidência numérica, calculando as raízes com Python e comparando com a previsão do critério. Isso convence mais que a demonstração.
- **Fórmulas com posições ou referências** (linhas de uma tabela, "linha de cima"): dê nome a cada elemento (linha A, linha B, pivô) e mostre a conta com números. Termos relativos ambíguos geram dúvida.
- **Distinga instante de duração** e outras confusões de definição com uma tabela comparativa curta.
- **Quando o aluno contestar um cálculo**: refaça passo a passo e verifique (por substituição, por outra fonte, pelo resultado do software no slide). Se estiver certo, mostre a verificação; se estiver errado, admita e corrija.
- **Gráficos**: não desenhe gráficos em ASCII com eixo de tempo, porque o alinhamento quebra e o aluno lê o ponto no lugar errado. Dê os pontos em tabela (valor, instante, índice correspondente). Diagramas de blocos em ASCII funcionam bem.
- Quando o aluno disser "foco", "pouco tempo" ou "resultado", encurte: priorize, corte teoria e vá para o próximo exercício.
- Quando o aluno quiser voltar a uma pergunta anterior antes de seguir, volte: a ordem é dele.

## Não fazer

- Não iniciar subagentes para ler o material; leia você mesmo.
- Não resolver no lugar do aluno o exercício que ele está treinando, a menos que peça a resposta.
- Não acumular vários exercícios numa mensagem.
- Não usar notação ou nomenclatura diferente da dos slides sem avisar; se o aluno adotar a dele (ex.: chamar o denominador de N), siga a dele.
