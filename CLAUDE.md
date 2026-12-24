# fit-tracker

Página estática de acompanhamento de treino, usada principalmente **no celular, dentro da
academia, entre séries**. Densidade e velocidade de leitura importam mais do que qualquer outra
coisa nesta página.

## Arquitetura e restrições

- **Arquivo único, com quatro exceções nomeadas.** Todo o HTML, CSS e JS da página vivem em
  `index.html`. Sem build, sem dependências, sem framework, sem bundler. Servida pelo GitHub
  Pages a partir de `main`. As exceções, todas obrigatórias e nenhuma delas código de página:
  `sw.js` (um service worker **precisa** ser arquivo próprio, no escopo certo — não dá para
  embutir), `ana/index.html` (três linhas de redirecionamento), `supabase/schema.sql`
  (documentação do banco) e `docs/bike-intervalado.md` (as versões da prescrição da bike que
  **não** estão em vigor — ver "Bike intervalado" abaixo). O Supabase é acessado por `fetch` na API REST, sem SDK, justamente
  para não reintroduzir dependência.
- JS em estilo ES5: templating por concatenação de string dentro de `render()`, e **eventos
  delegados no `document`**: um listener de clique para a página inteira, mais `keydown`,
  `submit`, `change`, `focusin`/`input`/`focusout` e, desde novembro de 2026, `pointerdown`/
  `pointermove`/`pointerup`/`pointercancel` (só para arrastar exercício, ver "Ordem dos exercícios"). A exceção é a caixa de confirmação, que tem
  um segundo listener de clique só dela, também no `document` (ver "Sessão e registro"). Por
  causa da delegação, componentes novos não precisam ser re-ligados depois que `render()`
  reescreve `#treinos`.
- Qualquer markup que precise sobreviver ao re-render (overlays, diálogos) fica **fora** de
  `#treinos`.
- CSS escrito à mão, com design tokens em `:root`. A variável `--accent` é reassociada por
  card (`.treino.a` vermelho, `.treino.b` azul, `.treino.c` verde no Legs do PPL, `.treino.bk`
  amarelo na bike) e pelas mesmas classes na lista do histórico (`ol.hist li.a`/`.b`/`.bk`) —
  componentes novos devem herdá-la em vez de repetir cores.
- Interface toda em pt-BR, incluindo os `aria-label`.

## Planos: uma página, vários

(Desde dezembro de 2026 são quatro: o Ciclo Sup/Inf, descrito logo abaixo, foi o último a entrar. O restante desta seção fala dos três de antes.)

`planos[]` guarda um objeto por plano: o **Ciclo A/B** (em vigor), o **PPL** (anterior, mantido
só para consulta) e a **Bike** (intervalado: prescrição somente leitura, mas registra a sessão
desde setembro de 2026, ver "Bike intervalado"). A aba escolhida fica em `fittracker.plano.v1`.

**O plano é o Ciclo A/B; a FASE é que muda a cada quatro semanas.** Hoje a fase é Adaptação, e
ela aparece em dois textos do cabeçalho: no `eyebrow` ("Central de comando · Fase de adaptação")
e no começo do `lede` ("Quatro semanas de adaptação…"). Quando virar Iniciante, o que muda são
os exercícios dos blocos e esses dois textos — não o nome do plano, não a aba, não o
prefixo de persistência. Foi decisão explícita do Felipe, para não renomear tudo de quatro em
quatro semanas.

A chave é `fittracker.ab.v2.`. O `v1` era outro conjunto de exercícios, de antes desta
prescrição; as chaves `fittracker.ab.v1.*` continuam gravadas, órfãs, e ficam assim (ver
abaixo).

- Cada plano traz o próprio cabeçalho (`doc`, que vira o `document.title`, mais `eyebrow`,
  `titulo` e `lede`), o rótulo da aba (`aba`, e `abaTag` opcional, como o "V1" da bike) e os
  próprios treinos (ou `sessao`, na bike). `renderCabecalho()` reescreve o cabeçalho e as abas,
  que vivem **fora** de `#treinos`; `render()` cuida dos cards.
- **Não existe mais faixa da semana (o calendário Seg a Dom).** Ela saiu de todos os planos, a
  pedido do Felipe, junto com `renderSemana()`, o CSS de `.week`/`.day`/`.legend` e o campo
  `semana[]` dos dados (a última regra órfã, `.day .what`, saiu em novembro de 2026). O treino
  virou três sessões por semana em rotação A-B-A-B, sem dia fixo,
  então um calendário desenhado mentiria sobre qual treino é o de hoje. Não confundir com a
  faixa de **semana do ciclo** (`.semanas`), que é outra coisa e está viva.
- **A preferência `fittracker.prefs.v1.semana` morreu junto**, porque existia só para ligar e
  desligar esse calendário. Com ela saíram `mostrarSemana()`, o `[data-pref]` do handler de
  `change` e o bloco `.login-prefs` do diálogo de conta, que agora só tem e-mail e senha. O
  namespace `fittracker.prefs.v1.` continua reservado para preferência **de conta** (sincroniza,
  ao contrário de `fittracker.plano.v1`), mas hoje não tem nenhum membro.
- **Não existe mais caixa de nota por plano.** As duas que havia saíram na revisão da aba da
  bike: a de retorno lombar repetia o que o botão de fase dizia na época (a fase também já
  saiu, ver abaixo), e a de rotação do PPL descrevia um plano que não está em vigor. Com isso
  `#planoNota` e o CSS de `.note` também saíram — não sobrou caminho de render sem conteúdo. As
  notas **por exercício** (`ex[].nota`, classe `.ex-note`) são outra coisa e continuam. A borda
  delas é amarela; `notaOk:1` no exercício pinta de verde (hoje só o cardio usa).
- **Nenhum exercício tem `flag` hoje**, e por isso a legenda AJUSTE/LOMBAR saiu do `<footer>`:
  ela explicava tarjas que não existiam mais em lugar nenhum da página. O mecanismo (`ex[].flag`,
  `flagOk`, o CSS de `.flag`) continua no lugar, porque uma prescrição nova pode trazer um ponto
  a confirmar com a personal. Quem reintroduzir uma `flag` precisa devolver a legenda junto,
  senão a tarja fica sem explicação.
- **Cada plano tem o seu prefixo de persistência** (`key`): `fittracker.ab.v2.`,
  `fittracker.ppl.v1.` e `fittracker.bike.v1.`. Trocar de aba nunca mistura séries nem cargas.
  Trocar um prefixo deixa para trás tudo o que já está salvo com ele, no navegador e no
  Supabase. No A/B isso aconteceu uma vez, de `v1` para `v2`, quando a prescrição mudou
  inteira (ver acima); fora isso, o prefixo fica.
- **O Ciclo A/B tem `semanas[]` no lugar de `treinos[]`.** É o primeiro plano assim. Cada bloco
  (`Semana 1`, `Semana 2`, `Semanas 3-4`) traz os próprios `treinos[]`, com os próprios
  exercícios e o próprio número de séries: a semana 1 e a 2 têm 3, as semanas 3 e 4 têm 4 e
  ganham exercícios novos. `blocoAtual()` resolve qual vale, e `render()` desenha o bloco.
  Plano sem `semanas[]` (PPL, Bike) segue lendo `plano.treinos` (ou `plano.sessao`) direto:
  `render()` não desenha o seletor de semana neles (só entra no card quando há `semanas[]`).
- **A semana escolhida (`fittracker.ab.v2.semana`) SINCRONIZA.** Não é preferência de
  aparelho: é em que ponto do ciclo a pessoa está, e isso é o mesmo no celular e no tablet.
  Fora as chaves de controle da própria sincronização (`fittracker.sync.*`), a única que não
  sincroniza continua sendo `fittracker.plano.v1`, a aba.
- **O seletor de semana vive só dentro de cada card** (`.sem-card`), a pedido do Felipe. Houve
  uma faixa global no topo (`#semanas`, `renderSemanas()`); ela coexistiu com a do card por um
  tempo e saiu em dezembro de 2026, porque com o treino na tela o seletor do topo ficava fora de
  vista e repetido. É `semanasHtml()` com `data-semana` no clique delegado; trocar de semana em
  um card repinta todos no `render()`, então A e B andam juntos.
- **A variação por semana é prescrição escrita, não regra aplicada por cima.** Cada bloco lista
  os exercícios por extenso, inclusive os repetidos. Derivar a semana 2 da semana 1 pouparia
  linhas e esconderia a troca do Tríceps Corda pelo Tríceps na Polia, que é justamente o tipo de
  detalhe que se confere em cima do aparelho. É por isso também que a fase antiga não volta: ela
  era um corte global de séries, e isto aqui é a prescrição real.
- **`r` e `rs` são exclusivos.** `r` é a repetição quando é igual em todas as séries; `rs` é a
  lista quando ela cai no fim (semana 2 e semanas 3-4 do Treino A). `prescDe()` resume em
  `4 × 12-15 → 10-12` em vez de listar as quatro, e a repetição exata de cada série vai no
  `aria-label` da bolinha, que é onde ela é perguntada.
- **O aquecimento é regra do treino, não propriedade de um exercício.** Ele vive numa `.t-nota`
  acima da lista, com texto fixo, e não num campo dos dados. Já esteve pendurado no primeiro
  exercício e o Felipe apontou o erro: a regra vale para qualquer treino, e lida dentro do
  "Crucifixo" ela parecia uma instrução daquele exercício. É nota e não bolinha porque, como
  série, inflaria a contagem do treino com trabalho que não é o prescrito.
- **Além da nota, cada exercício com carga tem uma bolinha de aquecimento (`.aq`)**, desde
  outubro de 2026, a pedido do Felipe: ele faz uma série leve antes das valendo na maioria dos
  exercícios ("1 alongamento + 3 séries"). Ela resolve a objeção acima por outro caminho: é
  classe própria, não `.set`, então **não entra na contagem do treino** nem no "exercício
  concluído", e `seriesDaSessao()` ignora o sufixo `.aq`. Chave `atual.<treino>.<ex>.aq`, valor
  `'1'`, levada ao log pelo Finalizar como as séries. Tracejada quando vazia e amarela
  (`--yellow15`, a cor do que não é série valendo) quando marcada; não herda o `--accent`.
  Exercício `semKg` (abdominal sem carga, cardio) não ganha; o abdominal na máquina, que tem
  carga, ganha (ver a variante `maquina` abaixo). O histórico mostra "aq" e o Copiar,
  "aquec."
- **`eq` é a lista de equipamentos aceitos, e fica fora do `n`.** "Crucifixo" é o que se varre na
  lista; "halter · cabo · máquina" é o que se lê uma vez e depois vira ruído. Separado, o nome
  fica com a primeira linha inteira e o ícone de vídeo para de cair numa linha sozinha.
- **`eq` é lista de ids (`['halter','cabo','maquina']`), e com duas opções ou mais vira chips
  de escolha.** Pedido do Felipe: em academia diferente nem sempre há o mesmo aparelho, e 10 kg
  no halter e 10 kg na máquina são cargas diferentes de sentir. Por isso **a carga é guardada
  por equipamento** (`kg.<treino>.<exercício>.<equipamento>`), e trocar o chip troca qual número
  o campo mostra. Marcar só o equipamento, sem separar a carga, faria a carga da máquina ser
  sobrescrita pela do halter. A escolha fica em `eq.<treino>.<exercício>` e sincroniza; sem
  escolha vale o primeiro da lista. Exercício com uma opção ou nenhuma usa a chave de carga de
  sempre, sem sufixo. Os rótulos com acento vivem em `EQUIP`, porque o id entra na chave.
  - O Finalizar grava `eq.<exercício>` no log, e o detalhe e o Copiar mostram o equipamento.
  - A carga de antes dos chips (sem sufixo) ficou órfã nos exercícios com escolha, e de
    propósito: o Felipe pediu para não migrar, é evolução para as próximas sessões.
  - **O halter é o reserva de quando falta aparelho.** Onde ele não era opção da personal,
    entrou como último da lista: Rosca Direta, Panturrilha em Pé e, desde outubro de 2026, os
    três tríceps (Corda e Polia ganharam `máquina · halter`, o Francês ganhou `máquina`). Os
    tríceps foram pedido do Felipe, com o critério dele: "o importante é ter mais opções para
    cada músculo trabalhado". Leg press, cadeiras e puxada continuam sem chips. A Flexora tem
    chips desde outubro de 2026, mas só `mesa · cadeira`, que já vinha na prescrição; o
    halter não entrou nela.
    Pelo mesmo critério, Corda e Polia passaram a se chamar só "Tríceps": "polia é um dos
    tipos apenas", e o nome dizendo polia com o chip no halter se contradizia. Os ids
    continuam `triceps-corda` e `triceps-polia`, e a troca da semana 1 para a 2 continua
    visível no chip que abre escolhido (corda numa, polia na outra).
  - **`eqBase` preserva a carga de quem já tinha carga antes dos chips.** O equipamento
    nomeado ali lê a chave sem sufixo (`kg.A.triceps-polia`), então os 15 kg anotados antes
    continuam no campo quando o chip é o da polia. Só vale para exercício que ganhou chips
    depois de ter carga; os que nasceram com chips gravam com sufixo desde o início, e pôr
    `eqBase` neles esconderia a carga já gravada com sufixo.
  - **`eqRot` renomeia uma opção num exercício só, sem mexer no id.** Na Rosca Direta o id
    `corda` aparece como "máquina": o Felipe anotava a máquina como corda e pediu para trocar
    só o nome, mantendo a carga. Trocar o id zeraria a carga, pelo mesmo contrato do `id` de
    exercício. Consequência: se a corda de verdade voltar para a rosca, ela precisa de outro id.
    Vale também para a Ana: o que ela anotou como corda na rosca passou a aparecer como máquina.
  - **Os chips também trocam de exercício quando só a prescrição muda: o abdominal.** Nos dois
    treinos ele é `prancha · crunch` (o Treino A começa na prancha, o B no crunch), e o nome
    virou só "Abdominal". A primeira opção é o próprio exercício; a outra vem em `variante`,
    com o `r` dela e o `vid` (id do vídeo). `comVariante()` devolve uma cópia com isso
    aplicado, e é o que `render()` e o texto do histórico usam: crunch pede repetições (meta
    12-15, decisão do Felipe), prancha só marca a série. A variante da prancha no Treino B
    copia o tempo do bloco (30s-1min, e 45s-1min nas semanas 3-4).
    Desde outubro de 2026 há uma terceira opção nos dois treinos, `pernas` ("elevação de
    pernas", suspenso), meta 12-15 como o crunch, pedido do Felipe. O `vid` dela aponta para
    um id sem entrada em `VIDEOS` de propósito: vazio cairia no id do exercício e abriria o
    vídeo da prancha ou do crunch.
    Desde novembro de 2026 há uma quarta, `maquina`, nos dois treinos, pedido do Felipe
    ("com peso em kg"). É a única opção do abdominal com carga: a variante traz `semKg:0`,
    que desliga o `semKg:1` do exercício e devolve o campo de carga, a bolinha de
    aquecimento e a seta de sugestão. A carga usa a chave por equipamento de sempre
    (`kg.A.prancha.maquina`, `kg.B.abdominal-crunch.maquina`), sem chave nova. Meta 12-15,
    como o crunch e a elevação de pernas (suposição do agente, a confirmar com o Felipe). O
    `vid` (`abdominal-maquina`) também aponta para id sem entrada em `VIDEOS`.
  - **O cardio também tem variante: `moderado · intenso`.** Moderado é o de sempre (30 min,
    conversa fácil); intenso é 10 min em intensidade alta, que o Felipe passou a fazer em
    outubro de 2026. A variante troca o `r` e a `nota`, que descreve o ritmo e por isso não
    podia continuar dizendo "conversa fácil" com o intenso escolhido.
  - Chip escolhido é contorno no `--accent`, não preenchido: cheio é a linguagem da série
    feita, e o equipamento é contexto, não progresso.
- **O cardio é uma entrada do treino, com `semKg:1`.** 30 minutos, marcável como qualquer série.
  **30 é o número do Felipe, não o do PDF**, que para ganho de massa pede 25-30 e reserva 30-45
  para recomposição corporal. Está escrito no código para ninguém "corrigir" depois.
- **Não existe mais fase.** A prescrição desenhada é sempre a cheia, o número de séries vem
  direto de `ex[].s`, e não há mais `KEY_MODO`, `seriesDe()`, `RETORNO`, `semFase`, a faixa de
  botões `.phase` nem a tarja `.goal` ("alvo N"). A fase de retorno saiu primeiro do PPL (plano
  de consulta, cortá-lo mostrava prescrição que nunca foi prescrita) e depois do A/B, a pedido
  do Felipe: o retorno lombar acabou, e um seletor cuja única posição útil é "completa" é
  escolha falsa ocupando a primeira tela. Não reintroduzir sem prescrição nova da personal.
  Quem precisar de uma redução temporária mexe em `ex[].s`, que é um deploy e fica registrado —
  a fase era estado de aparelho fazendo o papel de prescrição.
- **As chaves `fittracker.ab.v1.*` continuam gravadas, órfãs, e ficam assim de propósito.**
  Nenhum código as lê desde que a prescrição mudou e o prefixo virou `ab.v2.`. Apagá-las seria
  escrever lápide e propagá-la a todos os aparelhos para limpar bytes inertes.
- As abas seguem o padrão `tablist`, com `aria-selected`, tabindex móvel e navegação por
  setas. O `keydown` é delegado no `document` pelo mesmo motivo do clique: `renderAbas()`
  reescreve os botões a cada troca.
- Os macros do bloco Nutricional não dependem do plano: o bloco é o mesmo nas três abas, então
  fica fora da alternância.
- `semKg:1` no exercício esconde o campo de carga e a bolinha de aquecimento (abdominal,
  cardio, a barra fixa de aquecimento do PPL: trabalho por tempo ou sem carga). Uma
  `variante` pode desligar isso com `semKg:0`, e hoje só a `maquina` do abdominal faz isso.
- **O cabeçalho "Treinamento" não tem mais contador de séries à direita** (`#totalMeta`, que lia
  "57 séries no ciclo A-B" e, na bike, "V1 · sessão de 35 a 40 min"). Saiu a pedido do Felipe:
  o número que importa entre séries é o do card que está na mão, e esse continua no `t-prog` e
  no rodapé de cada treino. Um total de ciclo no topo é contabilidade, não prescrição. O `.meta`
  que o bloco Nutricional tinha ("Proteína e gordura fixas") também já saiu, com o card de
  Recarga (ver "Nutrição"), e a regra `.sec-head .meta`, que ficou sem uso, saiu do CSS em
  novembro de 2026.

## Ciclo Sup/Inf (quarto plano)

Evolução do A/B, criada em dezembro de 2026 a pedido do Felipe: superiores e inferiores
ganham duas versões cada. Aba `Sup/Inf`, `id:'si'`, prefixo `fittracker.si.v1.`. Quatro treinos
(`id` `'1'` a `'4'`: Superiores A, Inferiores A, Superiores B, Inferiores B) em rotação
1-2-3-4, qualquer que seja o dia da semana. Sem `semanas[]`: 3 séries em todo exercício, e
sem fase. A aba padrão continua `ab`; o Sup/Inf só abre quando escolhido.

- **Descanso e tempo de execução da prescrição ficaram de fora**, a pedido do Felipe (são
  estimativa dele). A prancha é `r:'40s'`, tempo de sustentação.
- **Quatro chaves de plano, e só este usa:** `aqPorEx`, `regraCarga:'folga'`, `clsPorTreino` e `rotacao`.
  O A/B e o PPL não mudam de comportamento.
- **`aqPorEx`: aquecimento só onde o exercício traz `aq` (1 ou 2 séries leves).** A bolinha
  `.aq` deixa de ser uma por exercício com carga. A 2ª série leve grava em `.aq2` (a 1ª segue em
  `.aq`). Na tela, quando são duas, os rótulos são AQL (leve, 1ª) e AQM (média, 2ª), a pedido
  do Felipe; o histórico e o Copiar seguem (`aqRotulos()`), e nos outros planos continuam "aq" e "aq ×2", e `seriesDaSessao()` ignora `.aq` e `.aq2`. A nota fixa do topo do card foi removida
  a pedido do Felipe (`notaTreino:''` desliga; as regras das séries leves e os 5 min de bike ou
  esteira estão só na prescrição dele, não na tela). Com `aq:1` não há como saber, na tela, se
  a série leve é a de carga bem baixa ou a intermediária: a confirmar com o Felipe.
- **`regraCarga:'folga'` troca a regra da seta, e só a seta** (`sugestaoFolga()`, ao lado de
  `sugestaoCarga()`, que desvia para ela). **Subir:** na última sessão com esta carga, todas as
  séries prescritas feitas e cada uma com `FOLGA` (1) rep acima do topo da faixa (10-12 →
  13 em todas). Bater o topo sem folga (3 × 12) não sobe. **Baixar:** 3 sessões seguidas com a
  mesma carga, nenhuma com o topo atingido em todas as séries, e o total de repetições da
  última não maior que o da primeira. "Atingir a meta" foi lido como bom, então só baixa quem
  não progrediu nem atingiu: leitura do texto do Felipe, a confirmar. Qual o próximo peso é com
  ele, fora da página. Sessão em que o exercício não foi feito não conta, como na regra do A/B.
- **`clsPorTreino`: o histórico pinta a sessão pela cor do treino** (`clsDoTreino()`).
  Superiores vermelho, Inferiores azul. Sem a chave vale a regra antiga (B azul, o resto
  vermelho), e o histórico do PPL segue como estava.
- **`rotacao:1`: faixa de dia no topo, e só o treino da vez é desenhado** (`diasHtml()`,
  `ultimoEProximo()`, `diaAtual()`). O próximo é o seguinte ao da última sessão finalizada
  (`log[0].meta.treino`; depois do 4 volta ao 1; sem histórico, o 1). A faixa marca "próximo"
  (contorno no `--accent` do treino) e "último". Prioridade do card mostrado: o que a pessoa
  tocou na faixa, depois o que já tem série ou aquecimento marcado (a rotação não pula no meio
  de uma sessão), depois o próximo. A escolha manual (`diaEscolhido`) vive só em memória e é
  zerada no Finalizar, então fechar uma sessão devolve o destaque ao próximo; recarregar a
  página também. Pedido do Felipe, dezembro de 2026. Pode ficar em dia fora de ordem sem
  quebrar a rotação: ela segue o log, não a escolha.
- Sem chips de equipamento além do que a prescrição diz (`eq` de opção única é só texto). Sem
  vídeo para os exercícios novos (`agachamento-hack`, `supino-inclinado`, `remada-sentada-cabo`,
  `rosca-martelo`, `stiff`, `elevacao-pelvica`): não há link conferido, e link errado é pior que
  nenhum. Os ids que já existiam no A/B reaproveitam o vídeo.

## O contrato do `id`

Cada exercício em `treinos[].ex[]` (no A/B, dentro de cada bloco de `semanas[]`) tem um `id`
estável que serve para **duas** coisas: chave no `localStorage` e nome do arquivo da ilustração
em `assets/ex/`. O mesmo id se repete entre blocos quando o exercício é o mesmo, e é isso que
faz a carga atravessar a troca de semana. As etapas da bike seguem o mesmo contrato (ver "Bike
intervalado").

- Renomear `n` (o nome exibido) é livre e não quebra nada.
- Renomear `id` zera a carga e as séries salvas daquele exercício, e quebra o caminho da
  ilustração.
- **Nunca voltar a chavear persistência por índice de array.** Era assim antes: reordenar ou
  inserir um exercício reatribuía séries e cargas ao exercício errado, em silêncio.

## Sincronização e contas

A fonte de verdade continua sendo o `localStorage`: **a página renderiza dele na hora e nunca
espera rede**. O Supabase é uma cópia durável por cima disso.

- **`store` é a única costura de persistência.** `bruto` fala direto com o `localStorage`;
  `store` grava igual e ainda marca a chave como suja. O pull grava por `bruto` de propósito —
  usar `store` ali sujaria de novo o que acabou de chegar, e a fila nunca esvaziaria.
- **Push antes de pull, sempre.** Chave ainda na fila nunca é sobrescrita pelo remoto. Quem
  decide o vencedor é o `now()` do Postgres (gatilho `estado_toca`), nunca o relógio do
  aparelho — relógio de cliente erra.
- **`valor = null` é lápide, não `DELETE`.** Sem isso, desmarcar uma série no celular seria
  ressuscitado pela linha velha do tablet.
- **A aba escolhida (`fittracker.plano.v1`) não sincroniza.** É preferência de aparelho;
  sincronizar faria o celular pular de aba porque o tablet foi aberto. Quem decide é
  `sincronizavel()`.
- **Entrar é opcional e nunca bloqueia.** Sem login a página funciona inteira, só local. Isso é
  deliberado: um erro de autenticação não pode deixar ninguém sem treino no meio da série.
- **O botão de sincronização diz o estado; o diálogo de conta diz a razão.** O botão tem largura
  para uma palavra, e "erro" sozinho é beco sem saída: não dá para saber se o treino subiu, se a
  rede caiu ou se o servidor recusou a linha. A mensagem real sempre existiu em `ultimoErro` e
  nunca aparecia em lugar nenhum. Agora `diagSync()` monta um bloco dentro do diálogo com ela,
  com quantas chaves estão na fila e com a frase que importa — está tudo salvo neste aparelho —,
  e `push`/`pull` carregam o corpo da resposta do PostgREST no erro (`push 404 · relation ... does
  not exist`), porque 404 de projeto que sumiu, 401 de token vencido e 42501 de RLS recusando são
  três números e três causas diferentes.
- **Existe um "Tentar agora" nesse bloco, e ele não é redundante.** A nova tentativa automática
  está pendurada no `visibilitychange`, no `online` e na próxima chave suja; com a fila cheia e
  nada mais mudando na página, o erro fica na tela sem nada que o resolva. O botão repinta só o
  bloco (`pintarDiagSync()`), nunca o diálogo inteiro: refazer o diálogo trocaria o botão por
  baixo do dedo.
- **A chave anônima no fonte é segura, e só por causa do RLS.** O repositório é público. Toda
  tabela precisa de RLS ligado e política explícita; uma tabela sem RLS é lida por qualquer
  pessoa com a chave. Nunca colocar a `service_role` na página — ela ignora o RLS.
- A Ana usa os mesmos `planos[]`, com dados separados por conta. `ana/index.html` só redireciona
  com `?u=`, que pré-preenche o e-mail. A separação real vem do RLS, não da URL.
- **O `localStorage` tem dono, e `fittracker.sync.dono` é quem diz qual.** Ele sobrevive ao
  logout de propósito. Sem isso, sair e entrar com outra conta no mesmo aparelho fazia
  `migrar()` re-enfileirar o `localStorage` de quem saiu, e o push (que vem antes do pull)
  gravava aquilo na conta de quem entrou, com hora nova — sobrescrevendo os dados dela no
  servidor, não só vazando. O RLS não protege contra isso: a escrita é autenticada como quem
  entrou. Por isso `sair()` **não** zera o `migrado`, e `migrar()` só roda em aparelho sem dono
  gravado. Fica uma janela conhecida: aparelho deslogado *antes* desta versão não tem dono, e é
  indistinguível de um que nunca teve conta — fechar por heurística quebraria o primeiro login
  de verdade, que é o caso comum. Fecha sozinha no primeiro login já com esta versão.
- **Resposta em voo é da conta que a pediu.** `geracao` sobe a cada saída e a cada troca; push e
  pull carregam a geração de quando saíram e descartam o resultado se ela mudou. Sem isso um
  pull lento que aterrissa depois da troca reescreve o localStorage com o dado de quem saiu e
  ainda adianta o cursor `desde` — e a conta nova nunca mais recebe as próprias linhas naquele
  aparelho, porque todas são anteriores ao cursor.
- **Troca de conta com a fila suja não passa.** Se sobrou chave sem enviar, o login da outra
  conta é recusado com aviso, em vez de escolher sozinho entre gravar na conta errada e
  descartar treino. Fila vazia: as chaves da conta anterior são apagadas e a tela é repintada
  ali mesmo — o pull não redesenha quando volta vazio, e a tela ficaria mostrando o treino de
  quem saiu.
- **Um handler para todo campo que guarda valor.** Carga dos exercícios, repetições feitas,
  observações da sessão, tempo da bike e macros da nutrição usam o mesmo `data-campo`, que
  carrega a própria chave — não existe tabela de correspondência para manter em sincronia.
  Campo esvaziado apaga a chave, e é isso que vira lápide. As exceções a essa regra são as
  repetições (ver "Sessão e registro") e o efeito do esvaziar no toque sobre o tempo da bike
  (ver "Bike intervalado").
- **A carga é `type="text"` de propósito, com `data-dec="1"`.** `type="number"` só reconhece o
  ponto como separador decimal, em qualquer idioma, e **rejeita a tecla da vírgula**: o
  caractere não chega a ser inserido, então a tela não muda e nada indica que algo foi recusado.
  O teclado decimal do iPhone mostra o separador da região — em pt-BR, a vírgula — então quem
  digitava "10,5" acabava com **"105" salvo em silêncio**. O defeito não era perder a carga: era
  gravar a carga errada, dez vezes maior, sem aviso. (Um valor com vírgula que chegasse pelo
  `value=` do render viraria `""` de fato, e aí sim o handler apagaria a chave — mas pelo
  `type="number"` esse valor nunca conseguia ser salvo, então o caminho não era alcançado.
  Registrado aqui porque ele volta a existir se alguém trouxer `type="number"` de volta.)
  Com `text` o que foi digitado chega inteiro ao handler e `normDec()` troca vírgula por ponto,
  junta ponto repetido, descarta o que não é dígito (sem `type="number"` não há mais
  `min`/`step` para segurar sinal e letra) e devolve o valor normalizado ao campo — ver o
  número mudar de "10,5" para "10.5" é o retorno de que entrou. **Gravar sempre com ponto** é o
  que mantém o número legível igual nos dois aparelhos e no Supabase. As kcal e as macros da
  nutrição continuam `type="number"`: são inteiros, e sem casa decimal a vírgula não aparece no
  caminho. A Fibra é a exceção, `type="text"` com `texto:1` em `NUTRI`, porque guarda uma
  faixa ("25 a 35"), não um número.

## Bike intervalado

A **prescrição** da bike é somente leitura: as etapas são conferidas em cima do aparelho e não
recebem input. O que recebe input é o **pé do card**, e só ele.

- **`leitura:1` separa a prescrição.** `render()` desvia para `renderLeitura()`, que desenha
  etapas em vez de cards — a bike não tem `treinos[]`, porque não tem exercício, carga nem
  repetição.
- **A bike REGISTRA sessão desde setembro de 2026, e por isso ganhou `key`
  (`fittracker.bike.v1.`).** Foi pedido do Felipe: ele já registrava as sessões de bike no
  Garmin e no GymRats, e queria os três tipos de treino num banco só. Tempo detalhado e métrica
  fina seguem no Garmin; aqui fica o que serve para lembrar que a sessão aconteceu.
  A entrada anterior dizia que "nada nesta aba encosta no `localStorage`". **Isso não vale
  mais.**
- **A sessão registra três coisas e mais nada**: tiros por etapa, tempo total em minutos e
  nível de esforço (o mesmo componente `.sens` dos cards de força). Escopo definido pelo Felipe,
  e vale respeitar: sem carga, sem repetição, sem observações. Se um dia entrar observação, é
  decisão nova.
- **O contador de tiros passou a persistir, e isto reverte uma decisão registrada.** Ele vivia
  só em memória porque, sem um jeito de fechar a sessão, gravar faria a de segunda abrir com os
  oito tiros já marcados. **Com o Finalizar existindo, essa razão caiu** — e ficar em memória
  virou o problema, porque o número que a sessão precisa registrar é justamente este. Um campo
  guarda as duas coisas, o "em qual eu estou" e o "quantos fiz", em vez de um contador volátil
  mais um campo de registro que poderiam divergir. É o mesmo princípio das repetições feitas nos
  cards de força.
- **Os tiros são chaveados pelo `id` da etapa, nunca pelo índice.** O contrato do `id` vale aqui
  como vale para exercício: reordenar as etapas com chave por índice reatribuiria a contagem à
  etapa errada, em silêncio. Só etapa com `reps` ≥ `MIN_TIROS` **e** com `id` conta tiro
  (`temTiros()`), e é a mesma função que decide se a etapa aparece no detalhe do histórico — uma
  etapa que nunca conta (a ativação, com 3) não pode aparecer lá com um traço eterno fingindo
  que faltou algo. Prescrição nova que dê 4 ou mais tiros a uma etapa precisa dar `id` a ela.
- **`finalizarLeitura()` é o `finalizar()` dos planos sem exercício.** Mesma forma (varre
  `atual.`, move para `log.<id>.`, apaga a origem, com a mesma volta para o navegador que recusa
  enumerar o `localStorage`), sem o retrato de carga, que não existe aqui. A meta guarda
  `versao` e não `semana`: o que muda a prescrição da bike é a versão, e é ela que dá sentido ao
  número de tiros de uma sessão antiga.
- **A sessão inteira não cabe mais numa tela.** A prescrição quase cabe: em novembro de 2026,
  numa tela de 390×844, do topo até o critério de avanço são ~880px, o pé de registro fecha o
  card em ~1140px e a página inteira, com o bloco Nutricional, dá ~1630px (medido no Chromium
  sem as fontes do Google, que estavam bloqueadas na medição; com elas o número muda um pouco).
  É o preço de registrar, e é aceitável porque o pé é lido no fim, não entre os tiros. Ao mexer no cabeçalho
  desta aba, o que se confere agora é que a **prescrição** continua perto de uma tela.
- **A intensidade é descrita em palavras, não em número.** "Resistência baixa", "forte",
  "fácil" — no `det` da etapa, como na especificação. Não há campo de velocidade nem de PSE, e
  isso é decisão: km/h no marcador de bike é função da calibração daquele aparelho e não
  transfere entre bikes, e uma escala subjetiva não ajuda quem já tem marcador. Número
  estimado aqui seria precisão falsa. `docs/bike-intervalado.md` guarda o argumento inteiro e
  o que faria funcionar (calibrar na bike de verdade e fixar o medido).
- **Bloco com `reps` ≥ `MIN_TIROS` (4) ganha a fileira de bolinhas.** Abaixo disso dá para
  guardar de cabeça e a fileira só ocuparia tela — a ativação, com 3 tiros, fica sem. A bolinha
  `.tiro` divide o CSS com a `.set` dos cards de força, porque são a mesma bolinha; o que não se
  divide é o comportamento, e por isso são classes distintas com ramos distintos no handler de
  clique. A marcação é **cumulativa** (tocar no 5 marca do 1 ao 5, tocar de novo volta um): tiro
  é sequência, e a pergunta em cima da bike é "em qual eu estou". Ao lado da contagem há um
  "Zerar" por etapa, que apaga a chave daquela etapa sem confirmação. Não confundir com o
  "Zerar treino" dos cards de força, que não existe mais.
- **O tempo total é campo inteiro (`data-int`) e esvazia no toque**, porque o seletor do gesto
  (`SELETOR_LIMPA`) pega todo `input[data-int]`, não só as repetições. Efeito colateral: o
  tempo não tem `data-dec` nem `data-meta`, então apagar o número e sair devolve o número de
  antes, e não há como deixar o tempo vazio por ali (dá para gravar 0; tirar a chave, só
  finalizando a sessão). Conferido no Chromium em novembro de 2026; no Safari não foi testado.
  **Fica assim por decisão do Felipe** (novembro de 2026): não vale o esforço de corrigir. Não
  "consertar" sem pedido novo.
- **Só a versão vigente é renderizada.** A V2, a V3, a V4 e o critério de avanço estão em
  `docs/bike-intervalado.md`, que também traz o passo a passo de trocar de versão. Prescrição
  que ainda não vale não pode ficar a um descuido de distância de ser desenhada.
  Trocar de versão é um deploy, não uma edição de dados. Na troca, o `id` das etapas fica (ele
  chaveia os tiros no registro). Lacuna conhecida, registrada no mesmo arquivo: o histórico lê
  `reps` e o texto da etapa da prescrição de hoje, então depois da troca uma sessão da V1
  aparece com o total de tiros da versão nova (o selo da versão continua certo).
- **O componente é desenhado para ser lido de longe**, com o corpo em movimento: número grande
  sempre na mesma coluna à direita, uma etapa por linha, e o bloco principal destacado com o
  `--accent` do card. O critério de avanço fica no **pé** da prescrição, que é quando ele é
  lido: no fim da sessão, logo antes do registro.
- O amarelo (`--yellow15`) é a cor do que não é musculação; o comentário dele no `:root` diz
  "15 kg · futebol / bike" (a recarga, que também usava, saiu da Nutrição). A bike herda ele
  no card, no `h1 .slash.bk` e na lista do histórico. A bolinha `.aq` usa o mesmo amarelo,
  pelo mesmo motivo: não é série valendo.
- Os macros do bloco Nutricional continuam fora da alternância, como nos outros dois planos.

## Nutrição

A **estrutura** (quais cards, quais linhas, os rótulos, as dicas de placeholder) é template e
continua no código, em `NUTRI`. O que pertence a cada pessoa são só os **valores**, e esses
vivem no `localStorage` e sobem para o Supabase como qualquer outra chave:
`fittracker.nutri.v1.<card>.<campo>`.

- Nenhuma sincronização nova foi preciso: as chaves começam com `fittracker.`, então já entram
  na fila, na lápide e no RLS que já existiam.
- **Não existe semente automática.** Quem entra sem valor nenhum vê o mesmo componente com os
  campos vazios, para preencher. Semear com os números de outra pessoa mostraria dieta alheia
  como se fosse a própria — em macro, isso é pior que campo vazio.
- Os valores que ficaram hardcoded até agosto de 2026 (2460/154/301/71/25 a 35 e
  3100/154/460/71) foram migrados para a conta do Felipe, não para o código. Estão registrados
  aqui só para poderem ser reconstruídos se a conta se perder.
- **Desde novembro de 2026 é um card só** (`padrao`, exibido como "Diário"). O card de
  Recarga (dia de personal mais futebol) saiu, junto com a tarja "fixa" e a legenda
  "Proteína e gordura fixas", que só existiam por causa dele. O `id` `padrao` ficou
  de propósito: trocar zeraria os valores já salvos. As chaves
  `fittracker.nutri.v1.recarga.*` que já existiam ficam órfãs no `localStorage` e no
  Supabase — inofensivas, ninguém mais lê.
- O número grande de kcal é o próprio campo. Não há valor derivado para redesenhar, então
  digitar nunca dispara re-render — que é o que faria o foco pular no meio da edição.

## Sessão e registro

O personal pediu para registrar peso, repetições feitas, como a sessão foi e observações. Isso
virou um **log por sessão**, e **nenhuma migração de banco foi preciso**: a tabela `estado` do
Supabase é chave/valor genérica, então o histórico é só um conjunto de chaves novas que já entra
na fila, na lápide e no RLS que existiam. Quem for mexer nisso não precisa tocar em SQL.

- **`atual.` é a sessão em andamento; `log.<id>.` é a sessão fechada.** Tudo sob
  `<key>atual.<treino>.` (no A/B, `fittracker.ab.v2.atual.<treino>.`) é o que está sendo
  preenchido agora. `finalizar()` move para `<key>log.<id>.` e apaga a origem, e a lápide faz a
  sessão sumir do card nos outros aparelhos também. A bike usa o mesmo esquema sem o
  `<treino>` (`fittracker.bike.v1.atual.tiros.<etapa>`, `.tempo`, `.esforco`).
- **A CARGA NÃO MORA NA SESSÃO.** Ela fica em `fittracker.ab.v2.kg.<treino>.<exercício>` (com
  `.<equipamento>` no fim quando o exercício tem chips, ver "`eq` é lista de ids"), fora
  de `atual.`, porque é o valor corrente daquele exercício e não um dado de uma sessão só. O
  Finalizar **copia** para o log e **deixa o campo preenchido**: voltar na quinta e reencontrar
  a barra vazia seria perder exatamente o número que o personal mandou anotar. Zerar é apagar o
  campo à mão. O retrato copiado para o log é dos exercícios do bloco desenhado.
- **O `<id>` da sessão é `Date.now()`.** Não colide entre aparelhos sem contador combinado e
  ordena o histórico sozinho. Relógio de cliente erra, e é exatamente por isso que ele **não**
  decide conflito em lugar nenhum desta página; aqui é só ordenação de leitura, o único uso em
  que errar não corrompe nada. Data não é pedida: o Felipe não quer preencher data. Ela é
  mostrada no histórico, derivada do próprio `<id>` (ver "Histórico"), e por isso é a hora do
  Finalizar, não a do treino.
- **A presença da chave da série é o que marca a bolinha, e o valor dela são as repetições
  feitas.** Um campo guarda as duas coisas em vez de um `'1'` e um número que poderiam divergir.
  Exercício sem repetição contável (prancha, cardio) grava `'1'`: continua marcável, só não tem
  número a pedir. Quem decide é `metaDe()`, que extrai o primeiro número da prescrição e devolve
  vazio em `30s-1min`.
- **O campo de repetições só aparece depois que a série é marcada, já preenchido** (com a
  meta, ou com o que foi feito na série anterior, ver abaixo). Card
  de treino que ainda não começou tem exatamente a densidade de antes: nenhuma linha extra,
  nenhum campo pedindo atenção. Bateu a meta, não se digita nada.
- **Esvaziar o campo de repetições NÃO desmarca a série** (`data-meta` no input, tratado no
  handler de `change`). A regra geral da página é "campo vazio apaga a chave", e aqui a chave é
  o que marca a bolinha: seguir a regra desmarcaria a série só porque a pessoa limpou o número
  para redigitar. Pior, em silêncio — a bolinha continuava pintada até o próximo render, e aí a
  série sumia sem ninguém encostar nela. Selecionar tudo e apagar antes de digitar é o gesto
  normal num teclado de celular. Vazio volta para a meta. O campo de **carga** segue a regra
  geral e apaga, porque ali vazio significa mesmo "não tem carga".
- **Tocar no campo de repetições esvazia o campo**, com o número de antes no placeholder.
  Pedido do Felipe e da Ana: corrigir obrigava a apagar à mão. Selecionar tudo no foco seria o
  gesto clássico, mas o Safari do iPhone ignora seleção feita no `focus`. Sair sem digitar
  devolve o número de antes no `focusout`, sem gravar nada (campo esvaziado por código não
  dispara `change`); esvaziar e confirmar também volta para o de antes.
- **O campo de carga também esvazia no toque**, desde outubro de 2026, a pedido do Felipe.
  Diferença: na carga, apagar o que se digitou continua zerando (é o único jeito de zerar).
  Como esvaziar por código faz o navegador não disparar `change` quando se digita e apaga
  tudo, quem decide é o `focusout`, com `data-mexeu` marcado pelo `input`: mexeu e deixou
  vazio apaga a chave; não mexeu volta o número de antes.
- **Marcar uma série pré-preenche o que foi feito na anterior**, não a meta: quem fez 15 na
  primeira faz perto de 15 na segunda. **Sempre a anterior, mesmo quando a faixa cai**
  (12-15 → 10-12): a primeira versão voltava para a meta nova nessa série, e o Felipe pediu
  para mudar, porque o que cada pessoa aguenta de fato diz mais que a meta, e a Ana usa a mesma
  página. A meta só entra na série 1 ou quando a anterior não foi marcada. A anterior é lida **na hora
  do toque** (`data-ant` guarda a chave, não o valor): o número pode ter sido corrigido depois
  do último render, e lido no render a série 2 nascia com a meta mesmo depois de digitar 15.
- **O campo de repetições é inteiro, e trunca no primeiro caractere que não é dígito**
  (`data-int="1"`). Descartar os não-dígitos em vez de truncar faria "12,5" virar 125: uma
  contagem dez vezes maior, gravada em silêncio, exatamente o formato do defeito que o campo de
  carga tinha com `type="number"`. Truncando vira 12.
- **`finalizar()` varre por prefixo, não reconstrói as chaves a partir do bloco.** Assim uma
  sessão começada numa semana e finalizada depois de trocar de bloco leva tudo junto. Há uma
  volta para o navegador que recusa enumerar o `localStorage` (aba privada do Safari), em que as
  chaves são reconstruídas a partir do bloco desenhado: sem ela o Finalizar virava botão morto e
  a sessão se perdia em silêncio, que é pior que a lacuna que a varredura cobre.
- **Não existe mais "Zerar treino".** A sessão é fechada pelo Finalizar, que guarda em vez de
  descartar, e desmarcar uma série é tocar nela de novo. O Finalizar é um botão de largura cheia
  porque é o último toque da sessão, dado em pé; ele herda o `--accent` do card, então o A é
  vermelho, o B é azul e o "Finalizar sessão" da bike é amarelo.
- **Existe UMA caixa de confirmação para toda a página** (`#confirmaBox`, um `<dialog>` fora de
  `#treinos` como manda a arquitetura). `pedirConfirmacao(titulo, texto, rotulo, acao)` preenche
  o texto e guarda o que fazer no "sim". Usam ela os dois Finalizar (cards de força e bike) e
  o apagar do histórico; duas caixas quase iguais seriam uma para manter em sincronia com a
  outra. Os botões dela são tratados por um listener de clique próprio, também no `document`,
  separado do listener principal da página.
- **`confirmaAcao` guarda a ação em memória, não no DOM.** `render()` reescreve `#treinos` e o
  diálogo vive fora dele, então um `data-` no card não sobreviveria. O handler de `cancel` (o
  ESC do `<dialog>`) zera a variável: sem isso a ação ficaria pendurada e o próximo "sim"
  executaria a anterior.
- **ESC e toque no backdrop caem no lado do "não".** Quem esbarrou no botão não pode perder a
  sessão por não achar o cancelar.
- **Tocar numa bolinha chama `render()` inteiro**, e não só `updateProg()`, porque a linha de
  repetições aparece e some com a marcação. É barato: a delegação no `document` não religa nada,
  e não há campo em foco quando se toca numa bolinha (o `change` do campo dispara antes, no
  blur).

### Ordem dos exercícios (arrastar)

Desde novembro de 2026, a pedido do Felipe: nem sempre o aparelho está livre, e o treino às vezes
é feito fora da ordem da prescrição. Cada exercício tem uma alça (`.arrasta`, seis pontos) à
esquerda do nome; arrastar por ela reordena o card, e as setas para cima e para baixo fazem o
mesmo no teclado.

- **A ordem é dado da sessão**: chave `<key>atual.<treino>.ordem`, lista de `id` separada por
  vírgula. O Finalizar a leva ao log como qualquer campo de `atual.`, e `ordemDaSessao()` a usa
  primeiro, então o detalhe e o Copiar mostram os exercícios na ordem em que foram feitos.
- **Só existe quando a pessoa arrastou.** Voltar à ordem da prescrição apaga a chave. Sem ela,
  `render()` desenha na ordem dos dados, como sempre.
- **Chaveada por `id`, nunca por posição** (contrato do `id`). `exNaOrdem()` ignora id que saiu
  do bloco e põe no fim o exercício que não está na lista, então trocar de semana no meio da
  sessão não perde exercício.
- **O arrasto reordena o DOM ao vivo e grava só ao soltar, sem `render()`**: refazer a lista no
  meio do gesto soltaria o dedo do item. A alça tem `touch-action:none`, então o resto do card
  continua rolando. É código próprio com eventos de ponteiro, sem biblioteca, o que mantém a
  decisão de não ter lib de swipe. [Não verificado] no Safari do iPhone: o teste foi só no
  Chromium.
- Só a ordem arrastada, sem série, carga ou nota, não vira sessão no Finalizar.
- Não existe a ordem no plano da bike (sem exercício) e o card da bike não tem alça.

### Exercícios extras da sessão (+ Exercício)

Desde dezembro de 2026, a pedido do Felipe: fazer junto o que faltou de outro treino (os do A
dentro do B) e registrar uma substituição (flexão no lugar do supino) sem misturar com o histórico
do exercício prescrito. Um botão `+ Exercício` no fim de cada card abre `#extraBox` (`<dialog>` fora
de `#treinos`, sem `<form>`, tratado no listener de clique principal) com dois caminhos.

- **A lista mora em `<key>atual.<treino>.extras`** (JSON: `id`, e `org` (mais `orn`, o rótulo curto do treino de origem, para o Sup/Inf não mostrar "do 2"), `n`, `s`, `r`, `sub`
  conforme o caminho). O Finalizar a leva ao log por varredura de prefixo, como a ordem, e o
  histórico e o Copiar a leem (`extrasDaSessao()`). A sessão continua sendo do treino do card:
  um extra do A feito no B é uma sessão B, decisão do Felipe (sem sessão parcial do A).
- **"Do plano"**: exercício de outro treino do mesmo bloco, com bolinhas, aquecimento e chips.
  Guarda só `id` e `org` (treino de origem). `org` faz `chaveKg()` e `chaveEq()` lerem
  `kg.<org>.<id>`, então a carga é a mesma do treino de origem e não nasce chave nova. O objeto
  vem do bloco atual (`exDoCard()`); se a semana trocar e o exercício sair do bloco, ele some da
  tela, e as chaves de série continuam na sessão.
- **"Outro"**: exercício livre (nome, séries, repetições opcionais), id `x<base36>`, só desta
  sessão. Sem vídeo e sem seta. A carga vai para o log no Finalizar e a chave `kg.` é apagada na
  hora, para não ficar órfã sincronizando. Repetição vazia vira marcador, como a prancha.
- **`sub` é só rótulo ("no lugar de X")**, escolhido num select opcional. Não marca o exercício
  substituído como pulado: sem série ele já aparece como não feito.
- **Extra nunca ganha seta de sugestão**, e a sessão B com exercício do A não entra na conta do
  A (`meta.treino` é B). Decisão de segurança, a rever com o Felipe se ele quiser que conte.
- **`finalizar()` lê `exDoCard()` antes da varredura**, porque a varredura move a lista de extras
  para o log e depois disso o card já não os conhece. Só a lista de extras, sem série, carga ou
  nota, não vira sessão.
- Extra marcado com série pede confirmação para remover; sem série, remove direto.
- **No Ciclo Sup/Inf o extra do plano leva o aquecimento do exercício de origem**, inclusive os
  rótulos AQL e AQM (`aqPorEx`), porque `exDoCard()` copia o exercício inteiro. A chave `.aq2`
  entra na limpeza do Remover e no Finalizar. Exercício livre não tem aquecimento.
- **Uso previsto para o abdominal (decisão do Felipe, dezembro de 2026):** feito pela metade ou
  com duas variações na mesma sessão (crunch e prancha, por exemplo), o abdominal continua com a
  variação do chip e a outra entra como extra livre. Não existe campo de tempo da prancha: sem
  repetição, o extra é só marcador de série.
- [Não verificado] no Safari do iPhone: o teste foi só no Chromium.

### Sugestão de carga (a seta ao lado do KG)

Desde novembro de 2026, a pedido do Felipe: seta verde quando a sugestão é subir a carga,
laranja quando é baixar, nenhuma no resto. Ele escolheu a sugestão **automática**, calculada
pelo histórico, em vez de uma marcação manual feita no fim da sessão.

- **A regra é provisória e é do app, não do personal.** Até a regra de progressão do personal
  chegar, vale esta, decidida com o Felipe para andar de forma independente. Quando a do
  personal vier, ela entra no lugar desta em `sugestaoCarga()`, e no analista de treino junto.
- **Os critérios são os mesmos que o analista usa para apontar sinais**, para o app e a análise
  falarem a mesma língua: as 2 últimas sessões finalizadas do mesmo treino em que o exercício
  foi feito, com o mesmo equipamento e a mesma carga, e essa carga tem que ser a que está no
  campo agora. **Subir:** nas duas, todas as séries prescritas feitas, cada uma no topo da faixa
  ou acima. **Baixar:** nas duas, mais da metade das séries feitas abaixo do mínimo.
- **A faixa de cada série é a do bloco daquela sessão** (`exDaSessao()`), não a de hoje. A
  semana 2 pede 10-12 na terceira série; julgar uma sessão dela pela semana 1 nunca daria seta
  verde.
- **Sessão em que o exercício não foi feito não conta**, nem para um lado nem para o outro. O
  Finalizar copia a carga de todo exercício do card, feito ou não, então ter `kg.` no log não
  quer dizer que o exercício aconteceu: quem decide é ter pelo menos uma série gravada.
- **Mudar a carga apaga a seta na hora.** A carga não dispara `render()` (o foco não pode pular),
  então `atualizarSeta()` refaz só a seta daquele exercício, no `change` e no `focusout` (apagar a
  carga inteira passa só pelo segundo). Voltar à carga antiga traz a seta de volta.
- Exercício `semKg` ou sem repetição contável (prancha, crunch, elevação de pernas, cardio) não
  ganha seta. Equipamento diferente não se compara, pelo mesmo motivo da carga por equipamento.
- **O abdominal na máquina ganha seta, e cada sessão é julgada pela faixa da variante.**
  `sugestaoCarga()` aplica `comVariante()` sobre `exDaSessao()`: no Treino A o abdominal base
  é a prancha, em tempo ("30s-1min"), e sem isso nenhuma sessão na máquina contaria.
- **Laranja é token próprio (`--laranja`)**, fora da paleta das anilhas: o vermelho já é o
  `--accent` do Treino A, e uma seta vermelha nele sumiria. A seta não herda o `--accent`: o
  significado é o mesmo nos dois cards.
- É só ícone, sem texto na tela: densidade primeiro. O motivo vai no `aria-label`. A seta é de
  traço, sem preenchimento, como os ícones de vídeo e de mídia; a primeira versão era cheia e o
  Felipe pediu linhas mais simples.
- Vale também para a Ana, que usa a mesma página: o cálculo é sobre o histórico de quem está
  usando, sem nada de específico do Felipe.

### Preferências de conta

`fittracker.prefs.v1.*` é o namespace reservado para preferência **de conta**, não de aparelho:
sincroniza, ao contrário de `fittracker.plano.v1` (a aba escolhida), que é a única chave de
dado ou preferência que `sincronizavel()` exclui (as `fittracker.sync.*` também ficam de fora,
mas são o controle da própria sincronização: fila, cursor, sessão, `migrado` e dono). **Hoje
não tem nenhum membro**: a única preferência
que existiu ligava a faixa da semana, e saiu com ela. Se voltar a haver uma, ela vai no diálogo
de conta, que já existe — não abrir uma tela de configurações para isso.

## Histórico

É uma **vista**, não um arquivo: mora no hash (`#historico` para a lista, `#historico/<id>` para
a sessão), e `vistaAtual()` é o roteador. O `hashchange` chama `renderCabecalho()` e `render()`,
porque o título, o eyebrow e o link mudam com a vista e os três vivem fora de `#treinos`.

- **Por que hash e não arquivo separado, já que o Felipe pediu uma página.** O hash entrega o
  que ele queria: endereço de verdade (o botão voltar do celular funciona, dá para favoritar),
  a vista já sai filtrada pelo plano de onde se entrou, e não é aba. Um `.html` separado
  custaria o CSS inteiro (passa de mil linhas, em novembro de 2026) e, pior, a camada de
  sincronização (perto de 300 linhas, sem contar o diálogo de conta), cujas
  sutilezas esta documentação inteira descreve: duas cópias significam uma correção que chega só
  numa metade, e o sintoma disso é dado errado, não erro. Se um dia valer o arquivo separado,
  ele pode ler o `localStorage` direto (mesma origem) e enfileirar a lápide sem duplicar o push
  e o pull — mas aí uma página passa a gravar numa fila que outra esvazia, e esse acoplamento é
  o que se está comprando.
- **NÃO HÁ GATE DE LOGIN, e não é esquecimento.** O histórico é o `localStorage` do próprio
  aparelho: quem abre o endereço público vê o `localStorage` dele, vazio, e quem chega nos dados
  é quem está com o celular destravado — e essa pessoa já podia marcar série e apagar carga sem
  login nenhum. Quem protege o dado no servidor é o RLS, no Postgres. Esconder tela não
  protegeria nada e criaria um jeito novo de ficar sem o próprio treino (sessão expirada =
  histórico vazio com os dados intactos no aparelho), que é a mesma armadilha que a decisão da
  aba da bike já recusou. Sem login, uma linha diz que está mostrando só as sessões daquele
  aparelho: entrar muda o que **vem** dos outros, não o que já está ali.
- **A data sai de graça do `id` da sessão.** Ela nunca foi pedida ao Felipe, mas o `Date.now()`
  do Finalizar estava guardado desde sempre para ordenar. "hoje" e "ontem" por extenso, porque é
  assim que se pensa numa lista curta.
- **`lerLog()` devolve `null` quando não dá para enumerar o `localStorage`**, e a tela avisa.
  Uma lista vazia ali mentiria dizendo que não há sessão nenhuma.
- **O detalhe lê o histórico, não a prescrição de hoje.** Os exercícios saem na ordem do bloco
  daquela sessão, e o que já saiu do plano entra no fim pelo id cru em vez de sumir: o registro
  precisa continuar legível depois que a fase mudar.
- **Apagar escreve lápide em cada chave da sessão**, nunca `DELETE`, que é o que faz a sessão
  sumir também nos outros aparelhos. Vai atrás da confirmação, como o Finalizar.
- **`pintarLinkHistorico()` é chamado por `render()` e por `renderCabecalho()`.** A contagem
  muda a cada sessão finalizada e apagada, e esses caminhos redesenham os cards sem passar pelo
  cabeçalho; só no cabeçalho, o número ficava um passo atrás do que a pessoa acabou de fazer.
- **Trocar de aba sai do histórico.** O histórico é de um plano, e continuar nele depois de
  trocar mostraria a lista de um com o cabeçalho do outro. Plano sem `key` não registra
  sessão, então o link não aparece e um `#historico` forçado na URL cai de volta no treino.
  Hoje os três planos têm `key` (a bike desde setembro de 2026), então essa guarda está lá para
  plano futuro, não para nenhum dos atuais.
- **O PPL ganhou histórico de graça, e foi ele que revelou dois defeitos.** Nada no registro é
  específico do A/B: `plano.key` é o que decide, então qualquer plano com `key` e `treinos[]` já
  marca série, grava carga, finaliza e lista. Mas o PPL não tem `semanas[]`, e dois pontos do
  código tratavam o bloco como se sempre houvesse um:
  - `bloco.descanso` é campo do bloco de semana. Sem bloco, o rodapé do PPL lia
    "18 séries · 6 itens · **undefined**". Agora o trecho só entra quando existe.
  - `finalizar()` gravava `semana: bloco.id`, e sem `semanas[]` o bloco é o próprio plano: o
    registro do PPL saía com `semana: "ppl"` e a lista mostrava "semana ppl". Agora `semana` só
    é gravada quando o plano tem blocos, e **`rotuloSemana()` resolve o rótulo pelos blocos do
    plano em vez de imprimir o valor cru** — sessão antiga com um valor que não corresponde a
    bloco nenhum simplesmente não mostra semana, em vez de inventar uma.

  A lição para quem adicionar plano novo: `semanas[]` é opcional, e todo código que lê `bloco`
  precisa aguentar o bloco ser o próprio plano.
- **O detalhe tem um botão Copiar, e ele existe por uma limitação real.** Quem escreve esta
  página não tem como ver o que o Felipe vê: o histórico mora no `localStorage` do aparelho
  dele, e o Supabase só devolve linha para quem está autenticado (política `dono lê`, em
  `supabase/schema.sql`). Print resolve problema visual; para número, texto é melhor, porque o
  valor chega exato e dá para comparar sessões. `textoDaSessao()` monta o texto, e
  `ordemDaSessao()` é compartilhada com o detalhe para os dois lerem a sessão na mesma ordem.
  **Sem diálogo, a pedido do Felipe**: o retorno é o próprio botão virando "Copiado" ou "Não
  deu" por um instante. A área de transferência pede contexto seguro e tem manias no Safari,
  então o "Não deu" importa — o caminho de sempre (selecionar o texto da tela) continua valendo,
  e botão que às vezes não faz nada é que não pode.
  No texto, exercício sem repetição contável (prancha, cardio) sai como "2 séries" em vez de
  "1/1": o `'1'` guardado ali é marcador de série feita, não contagem.
- **A bike também tem histórico**, desde que passou a registrar sessão (ver "Bike intervalado").
  Como ela não tem exercício nem carga, `renderSessao()` desvia para `renderSessaoLeitura()` no
  detalhe, e `resumoDaSessao()` é o único lugar que decide o que resume uma sessão: força conta
  série, bike conta tiro e minuto. Um lugar só, para a lista e o detalhe não divergirem.

## Service worker

`sw.js` existe para a página abrir na rede da academia, ou sem rede nenhuma — o GitHub Pages
serve com `max-age=600`, então sem ele um retorno depois de 10 minutos trava no sinal ruim.

- **Subir `VERSAO` em `sw.js` a cada deploy que mexa na página.** É isso que faz o aparelho
  largar a cópia velha. Esquecer significa publicar uma correção que não chega no celular.
- Cache primeiro, atualização por baixo: a cópia nova entra na abertura seguinte. É o preço de
  abrir instantâneo.
- O SW ignora tudo que não é da mesma origem. Supabase e Google Fonts vão direto para a rede:
  resposta velha de API seria pior que erro.

## Convenção de mídia

> **Desligada por ora.** `MIDIA_ATIVA = false` no topo do bloco de mídia. Enquanto for
> `false`, nenhum ícone é renderizado e nenhuma imagem é requisitada — mas o CSS, o
> `<dialog>`, o handler de clique e o `assets/ex/` continuam todos no lugar. A decisão foi
> desligar em vez de remover justamente para não conflitar com o trabalho de ilustrações ainda
> em aberto. O resto desta seção descreve o comportamento com a chave ligada.
>
> **Nenhum exercício tem `img:1` hoje.** O único que tinha era o Agachamento Hack do Ciclo A/B
> antigo, que saiu dos dados em setembro de 2026, quando a prescrição mudou. O PPL tem um
> Agachamento Hack com o mesmo id, sem `img:1`. Por isso virar `MIDIA_ATIVA` para `true`
> sozinho não mostra nada: é preciso também marcar `img:1` nos exercícios que têm arquivo em
> `assets/ex/`.

- `img:1` no objeto do exercício significa que existe `assets/ex/<id>.webp`, e faz aparecer um
  ícone discreto ao lado do nome. Sem `img`, nenhum ícone e nenhuma requisição.
- WebP, ~800–1000px de largura, menos de 120KB.
- O `src` da imagem só é atribuído **na abertura** do `<dialog>` — zero requisição de imagem
  no carregamento da página. Preservar esse comportamento: é o que mantém a página utilizável
  na rede da academia.
- Arquivo ausente mostra "Ilustração ainda não adicionada", nunca o ícone de imagem quebrada.
  O acervo é preenchido aos poucos, então esse estado é normal e não é bug.

## Decisões deliberadas — não são omissões

Estas ausências foram escolhidas. Reintroduzi-las é regressão, não melhoria.

- **Sem upload de imagem em runtime** (câmera → `localStorage`/base64). Cota de ~5MB, dado
  preso a um único browser de um único aparelho, e o wrapper `store.set` engole
  `QuotaExceededError` em silêncio — o usuário perderia mídia sem aviso. A fonte de verdade
  são arquivos commitados no repo.
- **Sem vídeo, GIF ou embed de YouTube.** Iframe de terceiros é pesado, depende de rede e
  destoa do tom da página. **Link comum para o YouTube é outra coisa e existe** (ver
  "Demonstração em vídeo" abaixo): um `<a target="_blank">` não baixa nada, não roda nada e não
  atrasa a primeira pintura. A proibição é de embed, não de link.
- **Sem biblioteca de lightbox, carrossel, swipe ou zoom customizado.** O `<dialog>` nativo já
  entrega ESC, backdrop e trap de foco.
- **A aba da bike não é escondida de quem não entrou.** A especificação pedia "visível apenas
  para sessão autenticada, coerente com o comportamento das demais" — mas as demais não são
  gated, e entrar nunca bloqueia nada nesta página. Esconder também não protegeria coisa
  alguma: a prescrição é hardcoded e o repositório é público, então ela vai no fonte do
  `index.html` para qualquer visitante de qualquer jeito. O que sobraria era o risco de um erro
  de autenticação deixar alguém sem o treino em cima da bike. Decidido com o Felipe.
- **Sem cadastro, magic link ou recuperação de senha na página.** O único endpoint de auth em
  uso é `token?grant_type=…`; conta é criada na mão no painel do Supabase. São poucas contas
  (as duas pessoas que usam a página, mais as de serviço dos agentes, como a conta de teste
  dos previews), e cada tela dessas é rede a mais no caminho de quem só quer marcar uma série. Isto é uma
  ausência conhecida, não um esquecimento — se um dia houver mais gente, reavaliar.

(A antiga entrada sobre offline / service worker saiu: `sw.js` existe desde então, e a seção
"Service worker" acima descreve o que ficou.)

## Plataforma: por que continua Supabase + GitHub Pages

Migrar para **Vercel + Turso** (com Better-Auth ou Clerk) foi avaliado em agosto de 2026 e
recusado. As três razões, para não reabrir do zero:

- **Não há segredo a esconder.** A `sb_publishable_…` no fonte é pública por design; quem
  protege os dados é o RLS. "Esconder a chave num `.env` no servidor" resolve um problema que
  esta página não tem.
- **Turso não tem RLS, e o token dele é acesso total de leitura e escrita.** Ele não pode ir ao
  browser, então a function no servidor deixaria de ser escolha e viraria obrigação — e a
  separação Felipe/Ana sairia do Postgres para virar um `WHERE user_id = ?` escrito à mão em
  cada rota. Errar isso não dá erro, dá dado errado. É downgrade de segurança, não upgrade.
- **O Supabase pausar é problema de pinger, não de plataforma.** Ver a seção abaixo.

Storage nunca foi o gargalo: os dados são alguns KB, e o free do Supabase dá 500MB.

### Se a migração voltar à mesa

Cinco armadilhas, todas silenciosas — nenhuma delas dá erro, todas dão dado errado:

1. **`sw.js` ignora cross-origin, e é só por isso que ele não cacheia o Supabase.** Uma API em
   `/api/*` na Vercel seria **same-origin** e passaria a ser cacheada: resposta velha de sync,
   que é exatamente o que o comentário no `fetch` handler existe para evitar. Exigiria excluir
   `/api/` explicitamente.
2. **`estado_toca` precisa de equivalente.** Sem carimbo de servidor no UPDATE, o cursor delta
   nunca avança e todo aparelho fica permanentemente desatualizado naquela chave.
3. **O cursor `desde` é comparação lexicográfica de string** sobre o formato de timestamp que o
   servidor devolve. SQLite não tem `timestamptz`; mudar o formato (`Z` vs `+00:00`, com ou sem
   fração) para a sincronização sem avisar.
4. **`valor: null` é lápide, não `DELETE`.** Middleware que limpe nulls do JSON faz desmarcar
   série parar de propagar.
5. **`user_id` nunca é enviado pelo cliente** — vem do `default auth.uid()`. Qualquer backend
   novo tem que derivar o dono do token no servidor, ou o upsert perde a coluna de dono.

## Keepalive: o banco não pode pausar

O plano gratuito do Supabase pausa o projeto após 7 dias sem atividade, e religar é manual no
painel. Treinar já mantém vivo; o risco é férias ou lesão.

- **São dois pingers, de propósito, e os dois são diários.** O
  `.github/workflows/supabase-keepalive.yml` rodava a cada 3 dias e passou a rodar todo dia; o
  segundo é externo, no cron-job.org, em horário deslocado. O agendador do GitHub atrasa (todas
  as rodadas deste workflow saíram horas depois do horário pedido) e pula rodada com a fila
  cheia: com cadência de 3 dias, duas rodadas perdidas já comem a janela de 7. Diário custa o
  mesmo. No cron-job.org é diário também, mas por outra razão: a grade de lá é dia-do-mês, não
  expressão cron, então "a cada 3 dias" sairia marcando 1, 4, 7… e desalinharia na virada do mês.
- **O que confirma que o ping vale é `CF-Cache-Status: DYNAMIC` na resposta.** `HIT` seria um
  200 idêntico servido pelo Cloudflare sem tocar no Postgres — um pinger que parece saudável e
  não marca atividade nenhuma. Ao mexer no endereço ou nos headers, conferir isso, e não só o
  código de status. `Content-Length: 2` (o `[]`) mostra que o RLS fez o seu papel.
- **SÓ HTTP 200 PASSA, e isto mudou depois da pausa de outubro de 2026.** Antes qualquer 2xx ou
  4xx era aceito como atividade, com o argumento de que o que importava era a requisição ter
  chegado. O argumento está errado: 401 de chave trocada e 404 de rota que mudou são recusados
  no gateway, **antes** do Postgres, e o timer de inatividade segue correndo com o histórico do
  workflow todo verde. Pinger que não pode falhar não informa nada.
- **O passo publica o diagnóstico como `::notice::`, e não como `echo`.** Anotação sai pela API
  do check-run; o log do job é servido por outro host, que nem toda ferramenta alcança. Quando
  este workflow falhar, o que diagnostica (código HTTP, `CF-Cache-Status`, começo do corpo)
  precisa estar legível sem baixar arquivo nenhum. A rodada que falhou em 4 de outubro de 2026
  morreu com um `exit code 6` e nada mais — o 6 é "não consegui resolver o host" do curl, mas
  quem abre a aba Actions vê um número. Agora o código do curl vira frase.
- **ATENÇÃO: o ping REST não impediu a pausa, e isso contradiz a premissa desta seção inteira.**
  Em outubro de 2026 o projeto foi pausado por inatividade e a reconstrução ficou assim:
  o keepalive rodou **verde em 1 de outubro às 13:13 UTC**, e o e-mail do Supabase pausando o
  projeto chegou **em 2 de outubro às 17:40 UTC**, vinte e oito horas depois, dizendo
  textualmente "we automatically pause free-tier projects after 7 days of inactivity". Havia
  três rodadas verdes dentro da janela de 7 dias (25 e 28 de setembro, 1 de outubro). Depois de
  religar o projeto, a mesma rodada disparada à mão devolveu
  `HTTP 200 · CF-Cache-Status: DYNAMIC · corpo: []`, que é o ping tecnicamente perfeito:
  chave válida, rota válida, resposta do PostgREST carimbada como vinda do banco.
  **Ou seja: um SELECT do PostgREST filtrado pelo RLS não conta como atividade para o timer**,
  ou não conta sozinho. O que vinha mantendo o projeto vivo era o Felipe treinando; a pausa veio
  de uma semana sem treino, com os dois pingers verdes o tempo todo.
  Duas hipóteses continuam abertas e **nenhuma está verificada**: que só escrita conte (o SELECT
  não gera WAL nem toca disco), ou que a métrica seja outra coisa (conexões, CPU, egress) que um
  request leve não move. Quem for mexer nisso **pergunta ao suporte antes de escrever código**,
  em supabase.help: já houve uma rodada inteira de trabalho gasta em cima de uma premissa que
  ninguém tinha confirmado.
- **As travas acima continuam valendo, só não são a solução.** Só 200 passar, falhar no `HIT` e
  publicar o diagnóstico como anotação são boas por si: elas transformam um pinger que não podia
  falhar num que informa. O que elas não fazem é manter o projeto de pé, porque o problema não
  era a qualidade do ping.
- **Por isso o ping passou a ESCREVER, e a escrita é o experimento em curso desde 6 de outubro
  de 2026.** O workflow faz duas requisições, nesta ordem: um `POST rpc/keepalive_toca`, que é a
  escrita, e o `GET estado?select=chave&limit=1` de sempre. A leitura não virou redundante — é
  ela que confere que a chave publicável vale, que a rota existe e que o RLS continua filtrando
  (corpo `[]`). A escrita passa por uma função `security definer`, que por definição ignora o
  RLS e por isso não prova nada sobre ele. **Se o projeto pausar de novo com as duas verdes, a
  hipótese "só escrita conta" está morta e a métrica é outra coisa** (conexões, CPU, egress).
  Registrar aqui quando acontecer, com a data, em vez de tentar um terceiro palpite.
- **A escrita não abre política de UPDATE para `anon`, e isso foi decisão.** O caminho óbvio
  seria uma tabela de uma linha com `for update to anon using (true)`. Recusado: o repositório é
  público e a chave publicável está no fonte da página, então aquilo seria escrita aberta a
  qualquer pessoa da internet. O que está no `supabase/schema.sql` é a tabela `keepalive` com
  **RLS ligado e zero políticas** (inalcançável pela API) mais a função `keepalive_toca()`, que
  é `security definer` e escreve por dentro. O que o `anon` ganha é um verbo só: carimbar um
  timestamp. Não lê nada, não insere, não apaga, e não encosta em `estado`.
- **`security definer` é a parte afiada, e as travas dela são de propósito.** A função roda com
  os privilégios da dona e passa por cima do RLS. Por isso ela **não recebe argumento nenhum**,
  toca uma linha de uma tabela só, tem corpo fixo e `set search_path = public` (que fecha o
  truque de plantar um objeto homônimo num schema anterior no caminho de busca). Nunca dar
  parâmetro a ela, e nunca deixar ela encostar em `estado`.
- **A função devolve o carimbo ANTERIOR, não o novo.** Assim a resposta do ping diz quando foi o
  ping passado, e isso vai para o `::notice::`: carimbo de poucas horas atrás significa que o
  pinger do cron-job.org continua vivo; carimbo de dias atrás significa que só o do GitHub está
  de pé. É o único jeito de saber isso sem dar permissão de leitura na tabela.
- **Rodar a função é um deploy manual, uma vez.** O `supabase/schema.sql` é documentação: quem
  precisar recriar isso roda o arquivo inteiro no SQL Editor do painel, que é idempotente.
- **O pinger do cron-job.org também escreve, e a configuração dele mora só lá.** Como o painel
  não é versionado, fica registrado aqui: `POST` em
  `https://<projeto>.supabase.co/rest/v1/rpc/keepalive_toca`, com os headers `apikey` (a chave
  publicável) e `Content-Type: application/json`, corpo `{}`, diário às 15:30 em
  `America/Sao_Paulo`. O `POST` não é preferência: o PostgREST só aceita `GET` em função
  declarada `stable` ou `immutable`, e esta escreve. O corpo `{}` também não: a função não
  recebe argumento, mas o PostgREST exige JSON válido, e corpo vazio dá 400.
- **Os dois horários são deslocados de propósito, e o deslocamento real não é o pedido.** O
  workflow pede 06:17 UTC e o agendador do GitHub entrega por volta das 13:20; o cron-job.org
  cai às 18:30 UTC. Ao mexer no horário de um, conferir onde o outro está **de fato** caindo, e
  não o que está escrito no cron.
- **Um ping lê o carimbo que o outro deixou, e é assim que se confere a dupla sem abrir dois
  painéis.** Em 6 de outubro de 2026 a rodada do GitHub escreveu às 13:20:59 UTC e o teste do
  cron-job.org, às 13:49, devolveu `2026-10-06T13:21:04` como anterior. Carimbo de poucas horas
  atrás significa que os dois estão de pé; carimbo de 24 horas significa que sobrou um.
- **Um só não basta**, e não é redundância paranoica: o GitHub desativa workflow agendado após
  60 dias sem commits no repositório. Ou seja, "parei de treinar e parei de commitar" derruba o
  workflow e o banco junto — que é precisamente o cenário que ele deveria cobrir. Os dois
  pingers falham por motivos não correlacionados.
- **Não trocar por `pg_cron` dentro do próprio Supabase.** A razão escrita aqui antes era que "a
  atividade que conta é requisição externa", e essa afirmação vinha da mesma premissa não
  verificada que outubro de 2026 derrubou. A razão que continua de pé é outra e não depende de
  saber o que conta: `pg_cron` roda **dentro** do projeto, então no instante em que ele pausa o
  agendador pausa junto e não tem como se acordar. Um pinger precisa estar fora do que ele
  protege.
- A página não depende disso para funcionar. Banco pausado significa sync parado, não treino
  perdido — o `localStorage` continua sendo a fonte de verdade.

## Demonstração em vídeo

`VIDEOS` mapeia `id` do exercício para um endereço do YouTube, e faz aparecer um ícone discreto
de play ao lado do nome. Chaveado pelo `id`, como `assets/ex/<id>.webp`: **uma entrada por
exercício**, e não uma cópia em cada bloco de semana. Exercício sem entrada não ganha ícone.

- É um `<a href target="_blank" rel="noopener noreferrer">`, não um botão: abre fora e nem passa
  pelo handler de clique delegado. Nada é embutido na página.
- **Procedência, e por que ela importa aqui.** Os endereços vieram das anotações de link do PDF
  da personal, extraídos por posição na página. **A coluna de links do PDF está deslocada**: na
  primeira tabela de cada treino ela bate, e nas demais o link da linha N está na linha N-1. O
  mapa foi montado cruzando as cinco tabelas e ficando com o que a maioria diz; o Felipe
  conferiu três títulos (crucifixo, puxada e supino reto) e os três caem onde o modelo prevê.
- **`triceps-corda` fica de fora de propósito.** O PDF repete nele o link da rosca direta, que
  duas tabelas confirmam ser da rosca. Link errado numa fase que é sobre técnica é pior que link
  nenhum.
- Cinco entradas vêm de uma tabela só (`remada-unilateral`, `elevacao-lateral`,
  `triceps-frances`, `agachamento`, `abdominal-crunch`). Estão marcadas no código. Se alguma
  abrir o vídeo errado, é uma delas.
- Ao receber uma prescrição nova, **não confiar na ordem dos links do PDF**. Extrair, cruzar as
  tabelas e conferir pelo menos um título antes de publicar.

## Ilustrações: origem e licença

O repositório é **público**, então a procedência das imagens importa.

- **Fonte primária: [wger](https://wger.de)** — CC-BY-SA 4.0, com `license` e `licenseAuthor`
  em cada registro da API, o que torna a atribuição rastreável imagem a imagem.
- Lacunas: Wikimedia Commons, verificando a licença arquivo a arquivo.
- **Não usar `free-exercise-db`.** Declara Unlicense, mas a proveniência das imagens é
  questionada em issues abertas do próprio repositório e nunca foi esclarecida. Um repo
  declarar domínio público não transfere esse status a imagens de terceiros.
- CC-BY-SA exige atribuição — vai no `<footer>`. Imagem recortada ou editada é obra derivada
  e continua CC-BY-SA. A data de atualização que ficava no rodapé saiu em novembro de 2026:
  ninguém lembrava de mexer nela.
- **O favicon também exige crédito.** É o ícone
  [Gym](https://www.svgrepo.com/svg/475554/gym), de Howieart, coleção Everyday Living Tritone
  Icons, sob CC BY (o SVG Repo não diz a versão; o crédito aponta para a 4.0). Fica embutido
  como data URI no `<head>`, com as coordenadas arredondadas, e por isso o crédito diz
  "Adaptado". Trocar o ícone é trocar o crédito junto.

`assets/ex/agachamento-hack.webp` é um **placeholder autoral**, feito só para o mecanismo ser
verificável ponta a ponta. Substituir pela ilustração real.

## Preview dos PRs (Cloudflare Workers)

Produção é o GitHub Pages, a partir de `main`, e continua sendo (ver "Plataforma"). O
Cloudflare Workers existe só para dar a cada PR um endereço de preview, no formato
`<branch>-fit-tracker.<subdomínio>.workers.dev`, que o bot do Cloudflare comenta no próprio PR.
É ali que a mudança é testada antes de chegar ao celular.

- **`wrangler.jsonc` e `.assetsignore` são configuração do preview, não código de página**,
  como o workflow do keepalive. Não contam como exceção ao arquivo único.
- **O bloco `previews` é obrigatório, mesmo vazio.** Em branch que não é de produção o
  Cloudflare roda `npx wrangler preview`, que recusa configuração sem ele. Antes deste arquivo o
  build do `main` passava e o de PR falhava: o `wrangler deploy` do `main` gera configuração
  sozinho quando não acha arquivo, e o `wrangler preview` não gera. O primeiro build de PR, em
  novembro de 2026, falhou exatamente com "Your Wrangler configuration is missing a `previews`
  block". O bloco fica vazio porque a página não tem binding nenhum: o Supabase é chamado pelo
  navegador, não pelo Worker.
- **A raiz do repositório é o diretório de assets**, porque a página não tem build. O
  `.assetsignore` tira o `.git` e os arquivos de ambiente; o resto do repositório sobe junto, e
  não há problema nisso porque ele já é público.
- **`workers_dev: false` é o que mantém desligado o endereço workers.dev de produção.** Sem a
  linha, cada build do `main` religaria esse endereço: quando a configuração não diz nada e não
  há rota, o padrão do `wrangler deploy` é ligar. `preview_urls: true` fica explícito pelo
  mesmo motivo, para o build do `main` não mexer no que está ligado no painel.
- **O preview é outra origem, então tem service worker e `localStorage` próprios.** A primeira
  abertura de um preview pode mostrar a versão anterior do branch, e recarregar resolve. Os
  dados de quem entrar lá são os da conta, pelo Supabase, como em qualquer aparelho.
- `compatibility_date` só importa para código de Worker, que esta página não tem. Não precisa
  acompanhar o calendário.
