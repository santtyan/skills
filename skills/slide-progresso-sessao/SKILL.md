---
name: slide-progresso-sessao
description: Gera slides em LaTeX puro (.tex para Overleaf, sem Beamer, 16:9, uma página por slide) de um panorama de tudo que foi produzido num período ou de uma apresentação de estudo (artigos, surveys), com conquistas mensuráveis, decisões com o porquê, métricas com contexto, riscos e pendências, próximos passos. Trabalha em ordem fixa, com o texto aprovado antes de qualquer slide gerado, unidade e elegância entre os slides, autocrítica adversarial e revisão gramatical antes de considerar o slide pronto. Use quando o usuário pedir "um slide de tudo que fizemos", "resumo de progresso para apresentar", "status report", "panorama da sessão/semana", "slides para apresentar esses artigos" ou "texto dos slides" - genérica, não específica de nenhum projeto/domínio.
---

# Slide panorâmico de progresso (status report)

## Diferença central em relação a slides de decisão técnica isolada

Um slide de decisão técnica isolada (formato "3 batidas": o que medimos → o que significou → o
que decidimos) serve para **uma** decisão. Esta skill produz o nível acima: um **panorama de
várias frentes de trabalho** num período — várias decisões, vários números, o estado de cada
uma. Se o projeto já tiver uma skill dedicada a slide de decisão técnica isolada, reusar o
formato de 3 batidas **dentro** de cada frame de frente de trabalho, quando aplicável, em vez de
recriar essa estrutura do zero.

A mesma estrutura serve para uma **apresentação de estudo** (artigos, surveys, documentação): o
"período" vira o conjunto de leituras, as "conquistas" viram o que cada fonte mostra, e os
"riscos/pendências" viram as limitações das fontes e o que ainda não sabemos.

## Ordem de trabalho: texto primeiro, slide depois (economiza tokens)

Gerar o arquivo do slide, compilar, renderizar e reler custa muito mais que revisar texto no
chat, e qualquer mudança de texto depois obriga a refazer tudo. Por isso o slide é a **última**
etapa, e só quando o usuário pedir.

1. **Fio e lista de slides:** a pergunta-guia do conjunto, um slide por pergunta, com o gancho de
   cada um para o seguinte.
2. **Texto de cada slide no chat**, em Markdown: rótulo, título, corpo, rodapé e uma fala de cerca
   de 1 minuto. Sem gerar arquivo.
3. **Refinamento frase a frase** (ver o padrão de iteração mais abaixo), salvando o texto aprovado
   em arquivo de memória ou de notas depois de cada slide aprovado.
4. **Conferência dos números e das citações nas fontes originais** (PDF, CSV, documentação) antes
   da aprovação. Texto errado aprovado vira slide errado.
5. **Autocrítica adversarial** e depois **revisão gramatical**, nessa ordem, sobre o texto de todos
   os slides juntos. Aplicar as correções em lote (um script com substituições e contagem de
   ocorrências), não em dezenas de edições soltas.
6. **Só então gerar o `.tex`**, compilar e olhar o PDF uma vez.

Aprovação de um passo ("aprovado", "não quero reler") não autoriza o passo seguinte. Gerar o slide
só quando o usuário disser que é para gerar. Na dúvida, perguntar.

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

## Erros de lógica que a autocrítica deve procurar (lições de uma sessão de apresentação de artigos, 2026-12)

Cada item abaixo passou por uma primeira versão do texto e só apareceu na autocrítica ou numa
conferência com a fonte. Procurar de propósito:

- **Título conclusivo que a figura não sustenta.** "O RL dá o maior salto" quando a figura mostrava
  que a memória longa dava o maior. Conferir cada título contra o número que ele resume.
- **Superlativo com exceção.** "O melhor de todos" quando em um benchmark outro método vence.
  Qualificar ("a melhor das quatro versões testadas") e dizer o modelo ou ambiente de cada média.
- **Mecanismo ilustrado passo a passo que sugere outra coisa.** Uma tabela que liga cada passo a
  uma parte da recompensa sugere nota por passo, quando a nota é terminal. Dizer como é calculado.
- **Método descrito ao contrário.** "Os autores tiram uma peça de cada vez" quando a figura
  acrescenta peças.
- **Limitação já superada por trabalho posterior.** "Faltava um teste aberto" quando um de 2025
  já existe. Datar a limitação e citar o que veio depois.
- **Julgamento nosso apresentado como dado da fonte.** "O treino é caro" quando o artigo só
  informa o hardware usado. Separar fato da fonte de interpretação.
- **Afirmar o que um produto faz por dentro além do que a documentação diz.** Escrever "a
  documentação não detalha" em vez de supor.
- **Comando manual e comportamento automático misturados** na mesma frase.
- **Exemplo atribuído à fonte que não está na fonte.** Conferir com o texto original (o exemplo
  "ficção à noite" não existia; o artigo dizia filmes às 21h e nunca terror à noite).
- **Antecedente ambíguo em "que"**: "sem treino por RL, que é mais barato" parece dizer que o RL é
  mais barato.

Fechar a autocrítica com a lista de **perguntas que não sabemos responder** e transformá-la em
lista de preparo (o que ler antes de apresentar).

## Unidade e elegância (entre os slides e dentro de cada slide)

**Entre os slides**

- **Um fio só.** Uma pergunta-guia atravessa o conjunto, e cada slide responde uma pergunta e
  termina com um gancho para o próximo. Variar a fórmula dos ganchos: "Resta ver..." repetido
  quatro vezes soa mecânico.
- **Um vocabulário só.** O mesmo termo para o mesmo conceito em todos os slides. Antes de fechar,
  listar os termos-chave e conferir que cada um tem um nome só ("diálogo persistente" e "diálogo
  longo" eram dois nomes para a mesma coisa; "gerenciar" era uma operação do ciclo e também um
  verbo genérico no título).
- **Exemplo preso ao slide**, um por slide, reaproveitado só onde o slide seguinte precisa dele.
  Marcar "exemplo ilustrativo" quando o exemplo é nosso e não da fonte.
- **Ponte entre fontes marcada como leitura nossa.** Não alinhar duas fontes em colunas paralelas
  se isso sugerir que uma implementa a outra sem prova (um artigo e a documentação de um produto,
  por exemplo). Cada fonte aparece no papel que de fato tem: lente, resposta, limitação.

**Dentro de cada slide**

- **Uma ideia por slide.** O título é a conclusão (sem dois-pontos como conector e sem antítese), e
  o corpo só a prova.
- **Teste do slide inútil.** Perguntar "o que a plateia sabe depois deste slide que não sabia
  antes?". Um slide que só repete o que os anteriores disseram deve ser cortado ou ganhar outro
  papel (limitações, o que ainda não sabemos, o que levamos).
- **Paralelismo.** Itens de lista, células de uma coluna e legendas de painéis com a mesma
  estrutura gramatical (todos substantivos ou todos verbos).
- **Siglas explicadas na primeira menção** (LTM, RL, ablação) e uma ideia por célula de tabela.

**Elegância**

- **Defesa fora do corpo.** Slide que gasta espaço se defendendo, com ressalva em cada célula,
  parece hesitante. Passar a ressalva para um rodapé de uma linha ou para a fala, ou mudar o
  desenho para não precisar dela (três cartões, um por fonte, no lugar de uma comparação linha a
  linha).
- **Tom de hipótese.** "Ideias para testar no nosso harness", não "como fazer". Sem afirmar o que a
  fonte não diz e sem soberba sobre um sistema que ainda não existe.
- **Duas tentativas falhas, trocar o papel do slide.** Se o mesmo desenho foi reescrito duas vezes
  e ainda desagrada, o problema é o papel do slide, não as frases.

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
5. Quando houver mais de uma redação possível, mostrar duas ou três opções numeradas, dizer qual é
   a recomendada e por quê, e deixar o usuário escolher.
6. Quando o usuário disser que não gostou sem dizer por quê, diagnosticar a causa antes de
   reescrever frases: o slide repete o que já foi dito? Gasta espaço se defendendo? Mistura
   fontes? Tem mais de uma ideia?

## Exceção: deck do grupo em .pptx (arquivo de colegas)

Quando a parte do usuário entra num deck .pptx que é dos colegas, o LaTeX deixa de ser o formato:

- **Nunca alterar o arquivo dos colegas.** Gerar um arquivo novo (Área de Trabalho) e conferir, por hash de `slide.part.blob`, que os demais slides ficaram idênticos.
- **Imitar a estética:** clonar o XML das formas do deck (rótulo, título, cartão, tabela) com python-pptx e lxml, em vez de desenhar formas novas; copiar fontes, cores e medidas.
- **Títulos de uma linha** (cerca de 46 caracteres a 30 pt): encurtar e avisar o usuário.
- **Figuras de artigos:** recortar do PDF com PyMuPDF (`get_pixmap(dpi=300, clip=...)`) e colocar como imagem dentro de um cartão do deck; guardar as coordenadas do recorte.
- **Notas do orador** no formato que o deck já usa ("Cerca de 1 min. Pontos a cobrir: ...").
- **Windows:** `soffice.exe --headless --convert-to pdf` direto (o `soffice.py` da skill pptx falha) e `pdftoppm` do MiKTeX; `pptxgenjs` pode exigir `npm install`. Rodar `validate.py --original` no fim.
- Avisar o impacto no tempo total do deck (a capa dos colegas pode dizer "20 slides").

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

LaTeX puro (`.tex`, para Overleaf), **sem Beamer**: documento `article` com página 16:9
(13,333 × 7,5 pol., margem zero), uma página por slide, compilado com LuaLaTeX ou XeLaTeX (no
Overleaf, Menu > Compiler). O Beamer impõe estrutura de frames, temas e margens próprios; em
LaTeX puro, com TikZ e tcolorbox, o layout de figuras, cartões e tabelas é controlado slide a
slide, e o PDF resultante projeta em tela cheia.

Usar `references/modelo_slide_latex.tex` como ponto de partida (ambiente `slide`, cartões `cartao`
e `cartaoazul`, tamanhos fixos: corpo 14 pt, título 28 pt, rótulo e fonte 12 pt). O modelo foi
compilado e conferido. Trocar a paleta pela identidade visual do projeto, se houver (arquivo
`.sty`, cores de slides anteriores), perguntando ao usuário se não estiver óbvio. Não reinventar o
estilo a cada vez.

O que o LaTeX puro perde em relação ao Beamer, avisar o usuário no começo: sem notas do orador no
PDF (guardar as falas em arquivo à parte, uma por slide), sem overlays (revelar passo a passo vira
vários slides) e sem barra de navegação.

Controle de qualidade barato: o log de compilação mostra `Overfull \hbox` e `Overfull \vbox`
quando algo estoura a caixa. Tratar cada aviso antes de olhar o PDF, e depois renderizar o PDF em
PNG de baixa resolução e olhar uma vez.

Arquivo de saída: perguntar ao usuário o nome e o caminho, e não sobrescrever slides de outra
natureza (ex. um slide de decisão técnica isolada já existente) sem confirmar. Se o usuário já
tem um deck em outro formato (um `.pptx` montado pelo grupo, por exemplo), não alterar esse
arquivo: gerar em arquivo separado.

## Como usar esta skill

1. Perguntar (se não estiver claro) o período coberto ou o conjunto de fontes, a audiência e o
   tempo disponível.
2. Coletar dados das fontes reais acima — nunca escrever a partir de memória da conversa.
3. Definir o fio narrativo e a lista de slides, com uma pergunta por slide.
4. Escrever o texto de cada slide no chat (cada um podendo usar a estrutura de 3 batidas quando
   aplicável, com fundamentação do "como" e do "porquê" e, quando aplicável, introdução e
   motivação), refinar frase a frase e salvar o texto aprovado.
5. Escrever o slide de resumo inicial por último, depois que o resto já existe.
6. Conferir os números e as citações nas fontes originais.
7. Rodar o passo de autocrítica adversarial e corrigir o que ela apontar.
8. Rodar a revisão gramatical e de fluência como passada final e separada.
9. Só quando o usuário pedir: gerar o `.tex`, compilar, tratar os avisos de Overfull e olhar o
   PDF uma vez.
10. Não incluir mais de 5-7 slides de conteúdo (fora título e resumo). Se há mais frentes que
    isso, agrupar por tema ou perguntar ao usuário o que priorizar.
11. Conferir que todo número do slide bate com uma fonte real citada.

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
- Não gerar o `.tex` nem compilar antes de o texto estar aprovado e de o usuário pedir. Aprovar um
  passo não autoriza o seguinte.
- Não manter um slide que só repete o que os anteriores já disseram.
- Não encher o corpo do slide de ressalvas. Mudar o desenho ou mover a ressalva para o rodapé.
- Não alinhar duas fontes lado a lado se isso sugerir que uma implementa a outra sem prova.
