---
name: slide-progresso-sessao
description: Gera um slide Beamer panorâmico de tudo que foi produzido num período (não uma única decisão técnica) — conquistas mensuráveis, decisões com o porquê, métricas com contexto, riscos/pendências com indicador de status, próximos passos, com um passo obrigatório de autocrítica adversarial e revisão gramatical antes de considerar o slide pronto. Use quando o usuário pedir "um slide de tudo que fizemos", "resumo de progresso para apresentar", "status report", ou "panorama da sessão/semana" — genérica, não específica de nenhum projeto/domínio.
---

# Slide panorâmico de progresso (status report)

## Diferença central em relação a slides de decisão técnica isolada

Um slide de decisão técnica isolada (formato "3 batidas": o que medimos → o que significou → o
que decidimos) serve para **uma** decisão. Esta skill produz o nível acima: um **panorama de
várias frentes de trabalho** num período — várias decisões, vários números, o estado de cada
uma. Se o projeto já tiver uma skill dedicada a slide de decisão técnica isolada, reusar o
formato de 3 batidas **dentro** de cada frame de frente de trabalho, quando aplicável, em vez de
recriar essa estrutura do zero.

## Padrão-ouro pesquisado: estrutura de status report de engenharia

Pesquisa em templates/práticas de status report e sprint review de times de engenharia — a
estrutura que se repete em toda fonte, adaptada aqui para slide técnico (não gerencial):

1. **Resumo no início** — todo slide gerado por esta skill abre com um frame de resumo (1
   frame, poucas frases) descrevendo o que será apresentado a seguir. Não é um índice de
   tópicos — é uma orientação real do que o leitor vai encontrar, escrita depois que o resto do
   slide já existe (resumir é mais fácil de acertar quando o conteúdo já está pronto).
2. **Visão geral do período** — o que estava em escopo, datas/período coberto, estado geral.
3. **Conquistas mensuráveis** (2-5 itens por frame, não uma lista longa) — cada item factual e
   com número real, nunca "trabalhamos em X" sem resultado. Se não há número, não é uma conquista
   ainda, é trabalho em andamento (vai na seção de riscos/pendências).
4. **Decisões tomadas, com o porquê** — não só "decidimos migrar para Y", mas a razão (custo
   medido, ganho medido, ou razão explícita não relacionada a número, ex. consistência
   arquitetural).
5. **Métricas com contexto** — todo número vem acompanhado do que ele significa para o objetivo
   maior, não solto. Nunca uma tabela de números sem uma frase de interpretação ao lado.
6. **Riscos/pendências com indicador de status** — usar um indicador visual (verde=fechado,
   amarelo=em andamento/parcial, vermelho=bloqueado ou esquecido) em vez de listar tudo como
   uma pilha plana de TODOs — permite que quem lê rápido veja o que precisa de atenção.
7. **Próximos passos, com dono e critério de conclusão** — não uma lista aberta, mas o que será
   entregue antes da próxima atualização e como saber que terminou.

**Diferença de audiência a decidir antes de escrever**: audiência técnica quer detalhe de
implementação; audiência executiva quer resultado/trajetória/risco, sem detalhe de código.
Perguntar ao usuário qual é o público antes de decidir o nível de detalhe de cada frame, se não
estiver óbvio pelo contexto do pedido.

## Fundamentação por escrito — o "como" e o "porquê", não só o "o quê"

Cada frame de decisão/resultado deve poder responder, no texto ou nas notas do slide:

- **Como isso foi feito?** Passo a passo verificável (arquivo, comando, script) — não um resumo
  vago tipo "melhoramos o sistema". Se o "como" não está registrado em nenhum lugar acessível
  (commit, memória, plano), voltar e reconstruir antes de escrever o frame — não aproximar.
- **Por que essa abordagem e não outra?** Razão explícita, nunca implícita. Se a decisão foi
  arbitrária (nenhum dado ou princípio a favor, só "pareceu razoável"), isso precisa aparecer
  como tal — não travestir de decisão fundamentada uma escolha que não foi.
- **Existe artigo/survey de estado da arte apoiando essa escolha?** Citado, não só mencionado de
  memória — nunca afirmar "padrão-ouro"/"estado da arte" sem uma fonte real por trás (nome do
  paper/survey, não só "a literatura diz").

## Introdução e motivação (quando o slide introduz um tema, não só reporta progresso)

Para slides que apresentam um tema pela primeira vez (não um update incremental de algo já
conhecido pela audiência), incluir explicitamente:

- **Por que o problema importa** — convencer o leitor de que vale a pena resolver, não assumir
  que é óbvio. Uma frase que situe o custo real de não resolver (tempo perdido, erro que já
  aconteceu, decisão que já foi tomada errada por falta disso).
- **Qual é a lacuna real** — o que falta hoje, defendida com evidência (um número, um exemplo
  concreto de falha), não apenas afirmada como fato.
- **Qual a contribuição concreta** e o que ela tem de diferente do que já existe — se é uma
  técnica da literatura, dizer isso; se é original ao projeto, dizer isso também.
- **Um exemplo de uso concreto** que reforça a proposta, com uma frase acessível para quem não é
  familiarizado com o domínio do projeto — não assumir conhecimento prévio do leitor sobre os
  termos técnicos específicos do que está sendo apresentado.

## Vocabulário técnico internacional

Usar os termos padrão-ouro em inglês quando existirem (ex. "Faithfulness", "nDCG@k", "late
interaction", termos de arquitetura já consagrados — não traduzir/inventar termo em português
para um conceito que já tem nome estabelecido na literatura).

## Passo de autocrítica adversarial (obrigatório, depois de escrever o conteúdo, antes de considerar pronto)

Depois de escrever o slide inteiro, adotar a postura de um revisor cético — de preferência numa
passada separada, relendo como se fosse a primeira vez — e responder por escrito, para cada
frame de decisão/resultado:

- O que eu mudaria para evitar perguntas ou críticas?
- Toda decisão está justificada com dado ou razão explícita, nunca "porque sim"?
- Os benchmarks/números citados são reais e recentes (não inventados, não de memória vaga)?
- Estamos de fato seguindo o padrão-ouro e o estado da arte do tema, com citação — não afirmação
  solta?
- Existe alguma decisão arbitrária que alguém razoavelmente perguntaria "por que assim e não de
  outro jeito"?
- Quais perguntas eu não saberia responder se alguém perguntasse agora, olhando este slide?
- Quais são os pontos cegos — o que eu não estou vendo que uma pessoa de fora enxergaria?

**Se a resposta honesta a qualquer uma dessas é "não" ou "não sei", o slide não está pronto** —
precisa de mais uma rodada de ajuste (buscar a fonte que falta, reescrever a frase vaga, admitir
a limitação em vez de escondê-la) antes de considerar fechado. Não pular esta etapa achando que o
conteúdo "parece bom" — o objetivo é achar o furo antes que a audiência ache.

## Explicar um mecanismo técnico sob um diagrama (texto de apoio em duas camadas)

Quando um frame tem um diagrama (arquitetura, pipeline, fluxo de dados) e o mecanismo por trás de
um bloco é complexo demais para caber numa frase só, resistir à tentação de comprimir tudo numa
única sentença densa — isso produz texto que soa técnico mas não se entende numa leitura. Usar
duas camadas em vez de uma frase só:

1. **Linha-resumo por bloco do diagrama**, com o mesmo nome do bloco (ex. "Ponte de ida.", "Rastreio.")
   — uma frase curta, o essencial de entrada→ação→saída, para quem só quer acompanhar o diagrama.
2. **Parágrafo narrativo menor** (fonte reduzida, uma cor mais discreta), abaixo da lista de
   resumos, que desenvolve cada mecanismo com o espaço que ele precisa. Dentro desse parágrafo,
   seguir sempre a ordem **problema → critério/solução → por que esse critério sozinho não
   basta → critério adicional**, nunca despejar as três ideias na mesma frase. Cada ideia nova
   (um novo "porquê", uma nova condição) começa frase nova — uma frase que tenta carregar duas
   relações causais ao mesmo tempo ("A acontece porque B, o que faz C, então D") é sinal de que
   precisa quebrar em duas.
3. Usar um **exemplo numérico concreto** sempre que o critério envolver uma comparação (ex. "dava
   para andar essa distância nesse tempo? 2 m em 1 s, sim; 20 m, não") — um número de referência
   ancora a explicação muito melhor que só a regra abstrata.
4. Ao escrever sobre um mecanismo que acopla dois sistemas (ex. uma "ponte" que traduz formato
   entre dois pipelines), separar sempre a **mecânica** (o que exatamente é trocado/convertido, e
   como a correspondência é feita) da **consequência** (o que isso permite, por que o outro lado
   não percebe a mudança) — são duas frases, não uma só.
5. Evitar terceira pessoa estranha ao descrever o próprio trabalho do autor do slide dentro de um
   texto narrativo (ex. não escrever "o detector do Yan" quando quem apresenta é o próprio Yan) —
   mas manter a atribuição de autoria nos **rótulos visuais** do diagrama (nome da pessoa na caixa
   ou faixa colorida), que cumprem função diferente (dizer quem fez o quê para a plateia) da do
   texto corrido.
6. Depois de escrever, reler perguntando: "um leitor que nunca viu o diagrama entenderia este
   parágrafo sozinho?" — se a resposta depende de uma referência vaga tipo "essa mesma lista" ou
   "no lugar certo" sem antecedente claro na frase anterior, reescrever com o substantivo explícito
   em vez do pronome.

## Revisão gramatical e de fluência (passo final, separado do de conteúdo)

Depois do conteúdo técnico e da autocrítica estarem resolvidos, uma passada final revisando
linha por linha como um gramático e lógico rigoroso — este passo é de natureza diferente dos
anteriores (forma, não conteúdo) e não deve ser misturado com eles:

- **Coesão**: os conectivos entre frases estão corretos (não repetidos, não faltando, não
  contraditórios com o que a frase realmente diz)?
- **Coerência**: a sequência de ideias faz sentido sozinha, sem depender do que estava na cabeça
  de quem escreveu? Um leitor que não acompanhou o processo consegue seguir o raciocínio só pelo
  texto do slide?
- **Fluidez**: sem construções estranhas ou tradução literal de termo técnico quando existe
  forma natural no idioma do slide (mantendo o vocabulário técnico internacional da seção acima
  só onde ele de fato deve ficar no idioma original).

### Retirar traços de IA (checklist concreto, não só "soa bem")

Validado em sessão real de revisão linha a linha (2026-12, deck CERISE) — o usuário rejeitou
repetidamente frases "corretas" que ainda soavam geradas. Os padrões abaixo são os que mais
vezes precisaram de correção; checar cada frase candidata contra esta lista antes de considerá-la
pronta:

1. **Antítese "não X, mas Y" / "não X — Y"**: `"o YOLO devolve uma caixa delimitadora, não um
   nome"` → reescrever afirmando o que a coisa é, sem o contraste retórico: `"o YOLO detecta
   posições, sem saber os nomes"`. Nem toda contraposição é esse padrão — uma causal comum
   ("funciona para N=3, mas perto de dois robôs a associação pode trocar") é português normal;
   o alvo é a construção retórica usada só para soar mais "inteligente", não todo "mas".
2. **Travessão como conector padrão**: se o rascunho tem mais de ~1 travessão a cada 10 linhas,
   ou qualquer frase com dois ou mais, é densidade de "tom de IA" — trocar por vírgula, ponto, ou
   quebrar em duas frases. Ex.: `"...confunde qual é qual — e a troca não gera erro algum"` →
   `"...confunde qual é qual e a troca não gera erro algum"`.
3. **Substantivação mecânica como sujeito da frase**: `"trocar as identidades corrompe o estado"`
   lê como processo abstrato agindo sozinho. Reescrever com o sistema/sujeito real fazendo a
   ação: `"o sistema pode confundir qual é qual"`.
4. **Jargão de código/paper sem glosa, assumindo que o leitor já sabe**: nomes internos
   (`"alocador guloso"`, `"fila própria"`, `"caminho crítico"`, `"nó"`, `"formato de tarefa"`)
   precisam ser substituídos pelo que fazem na prática na primeira menção de um frame, não pelo
   nome que têm no código. Ex.: `"fica fora do caminho crítico, roda numa fila própria"` →
   `"roda numa tarefa separada, em segundo plano, com um limite de quantas instruções podem
   esperar na vez"`. Só manter o termo técnico se ele já é padrão-ouro estabelecido na área (ver
   seção de vocabulário técnico internacional) — a diferença é "termo que a área usa" vs. "nome
   interno de uma variável/módulo do projeto".
5. **Advérbios de ênfase vazios**: cortar palavras como "efetivamente", "basicamente",
   "essencialmente", "diretamente" quando não mudam o sentido da frase.
6. **Frase que empilha duas relações causais numa só oração** (ver também a seção de diagrama
   acima): se uma frase tenta justificar E narrar consequência ao mesmo tempo, ela tende a sair
   como "X faz Y, o que causa Z, portanto W" — quebrar em frases separadas, uma relação por vez.
7. **Abrir pela conclusão, não pelo detalhe técnico, quando o resultado é o que importa**: um
   leitor que não leu a fonte original entende melhor `"só vence quando recebe [condição]"` do
   que começar pela condição técnica e só depois chegar ao resultado — mas isso é opcional e
   depende do que o frame quer enfatizar, ao contrário dos itens 1-6, que são defeitos a corrigir
   sempre.

Depois de aplicar os itens acima, reler a frase perguntando: "alguém que nunca viu o projeto
entenderia isso sem precisar de uma nota de rodapé mental?" Se a resposta depende de saber o que
é "o guloso" ou "a fila" por fora do slide, ainda falta glosar.

### O padrão de iteração "uma frase de cada vez" (replicar proativamente)

Em sessões de revisão real, o usuário aponta uma frase por vez e refina em rodadas sucessivas —
não um pedido genérico de "revise tudo". Ao aplicar esta skill (ou quando o usuário pedir
revisão de um slide já existente), seguir essa cadência em vez de reescrever o deck inteiro de
uma vez:

1. Usuário (ou a autocrítica adversarial) aponta uma frase problemática.
2. Propor uma reformulação, explicando *qual* defeito concreto da lista acima ela corrige —
   não só entregar o texto novo sem dizer o que mudou e por quê.
3. Se rejeitada, perguntar ou inferir qual constraint específica falta (ex.: "sem travessão",
   "sem advérbio", "sem jargão X") e aplicar só essa constraint, sem reabrir o resto da frase que
   já estava aprovado.
4. Não aplicar a mudança ao arquivo fonte até a frase ser aprovada explicitamente — propor em
   texto primeiro, editar depois.

## Fontes de dado (nunca inventar número, sempre coletar das fontes reais)

Antes de escrever qualquer frame, coletar do estado real do repositório, na ordem — adaptar os
caminhos exatos ao projeto em questão, o princípio é sempre "número vem de fonte persistida, não
de memória da conversa":

1. **Commits do período** (`git log --oneline <desde>..HEAD`) — a lista bruta de trabalho feito;
   filtrar para o que é conquista real (não WIP/typo fix).
2. **Relatórios de replicação/experimento já produzidos** (rollout cards, relatórios de
   benchmark, o que o projeto já usar como formato de relatório de execução) — reusar
   diretamente como fonte de métrica, não recalcular.
3. **Resultados de harness/benchmark persistidos** (CSVs, JSONs de resultado já salvos em
   disco) — números reais já persistidos, nunca de memória.
4. **Checklists de outras skills/planos vivos do projeto** — o que está marcado como concluído
   vs. pendente já é o indicador de status pronto para a seção de riscos/pendências acima.
5. **Memórias de sessão**, se o ambiente de agente usado tiver esse mecanismo — decisões e
   achados já registrados, com o "why" já escrito — reaproveitar a redação, não reescrever do
   zero.
6. **Plano de implementação ativo**, se existir — a fila de trabalho pendente já registrada é a
   fonte direta da seção de riscos/próximos passos.

## Formato de saída

Beamer (.tex, para Overleaf) é o formato de referência desta skill. Se o projeto já tiver um
tema/identidade visual Beamer definido em outro lugar (arquivo `.sty`, paleta de cores já usada
em slides anteriores), reusar/referenciar em vez de recriar — perguntar ao usuário se não
estiver óbvio. Arquivo de saída: perguntar ao usuário o nome/caminho, e não sobrescrever slides
de outra natureza (ex. um slide de decisão técnica isolada já existente) sem confirmar.

## Como usar esta skill

1. Perguntar (se não estiver claro) o período coberto e a audiência (técnica vs. executiva).
2. Coletar dados das fontes reais acima — nunca escrever frame a partir de memória da conversa.
3. Montar um frame por frente de trabalho relevante (cada um podendo usar a estrutura de 3
   batidas quando aplicável, com fundamentação do "como"/"por quê" e, quando aplicável,
   introdução/motivação), um frame de riscos/pendências com indicador, e um frame final de
   próximos passos.
4. Escrever o frame de resumo inicial por último, depois que o resto já existe.
5. Rodar o passo de autocrítica adversarial — corrigir o que ela apontar.
6. Rodar a revisão gramatical/de fluência como passada final e separada.
7. Não incluir mais de 5-7 frames de conteúdo (fora título e resumo) — se há mais frentes de
   trabalho que isso, agrupar por tema ou perguntar ao usuário o que priorizar, não tentar caber
   tudo.
8. Conferir que todo número do slide bate com uma fonte real citada.

## Não fazer

- Não confundir com um slide de decisão técnica isolada — esta skill é para o panorama de várias
  frentes, não para uma decisão só. Se o pedido for sobre uma decisão só, usar o formato
  dedicado a isso em vez desta skill.
- Não listar "trabalho em andamento" como "conquista" — só o que já tem resultado medido entra
  na seção de conquistas; o resto vai em riscos/pendências ou próximos passos.
- Não gerar mais de uma dezena de frames sem antes checar com o usuário se ele quer esse nível de
  detalhe — um panorama que vira changelog completo perde a função de panorama.
- Não pular o passo de autocrítica adversarial achando que "está óbvio que está bom" — é
  exatamente esse tipo de suposição que ela existe para capturar.
- Não misturar a revisão gramatical com a revisão de conteúdo — são passes de natureza diferente,
  fazer os dois ao mesmo tempo faz perder itens de ambas as listas.
