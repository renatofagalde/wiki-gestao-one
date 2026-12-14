# SS2 · Painel Web — Pulse (produtividade)

O **Pulse** é a nota que resume a **produtividade** de um colaborador no período.
É o que os [Dashboards](dashboards.md) mostram (painel do gestor, widget da Home)
e a base das [metas por site](dashboards.md#metas-por-site).

---

## O que é

Uma nota de **0 a 100**, onde **50 é neutro**. O Pulse **não** mede *quanto*
tempo a pessoa ficou na máquina — mede a **qualidade** do tempo ativo, pesando-o
pela **categoria do programa** em foco.

- **Acima de 50** — o tempo ativo foi predominantemente em programa produtivo.
- **50** — equilíbrio, ou **sem atividade medida** no período.
- **Abaixo de 50** — predominou programa improdutivo.

!!! info "Pulse ≠ tempo logado"
    Duas pessoas podem ter o **mesmo tempo ativo** e Pulses bem diferentes: o que
    separa é **em quê** o tempo foi gasto. É por isso que o Pulse sozinho não
    "pune" quem trabalhou pouco num dia — para volume, olhe **Tempo ativo** e
    **Dias** ao lado dele no [painel](dashboards.md#painel-do-gestor).

---

## Como é calculado

Cada programa tem um **peso de produtividade de −2 a +2**, definido pela sua
categoria. O Pulse soma o **tempo ativo ponderado** por esse peso e converte num
score de 0 a 100:

!!! quote "Fórmula"
    `pulse = 50 + 25 × (tempo_ativo_ponderado ÷ tempo_ativo)`

    O peso médio por tempo ativo vai de **−2 a +2** — daí o **×25**, que abre 50
    pontos para cada lado — e o resultado é travado entre **0 e 100**. Sem tempo
    ativo → **50**. A mesma fórmula vale para o Pulse do **dia** e do **período**.

Só entra no cálculo o tempo **ativo** — intervalos em que o colaborador está
mexendo no computador (teclado/mouse). Intervalo **ocioso** (parado por mais de
~1 minuto) **não conta** nem a favor nem contra: fica de fora da conta do Pulse.

!!! note "Ocioso do Pulse × ocioso vermelho"
    O corte de ocioso do **Pulse** é fixo (~1 min) e só serve para **tirar o tempo
    parado da conta**. É diferente do **ocioso vermelho** (`idle_red_seconds`), que
    é configurável e só **pinta a célula** em [Atividades](atividades.md) — esse
    não muda o Pulse.

---

## Como interpretar os valores

A régua é sempre a mesma, e o painel **colore** o número pela faixa:

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 150" role="img"
     aria-label="Régua do Pulse de 0 a 100 dividida em faixas: abaixo de 30 ruim, 30 a 50 atenção, 50 a 70 ok, 70 ou mais ótimo, com o 50 marcado como neutro"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <!-- faixas: 0-30 ruim, 30-50 atenção, 50-70 ok, 70-100 ótimo (escala x: 40..720 = 0..100) -->
  <rect x="40"  y="52" width="204" height="30" rx="4" fill="#e05260" fill-opacity="0.85"/>
  <rect x="244" y="52" width="136" height="30"       fill="#d98a0b" fill-opacity="0.85"/>
  <rect x="380" y="52" width="136" height="30"       fill="currentColor" fill-opacity="0.18"/>
  <rect x="516" y="52" width="204" height="30" rx="4" fill="#22a06b" fill-opacity="0.85"/>

  <!-- rótulos das faixas -->
  <g font-size="12" font-weight="700" text-anchor="middle" fill="currentColor">
    <text x="142" y="43">ruim</text>
    <text x="312" y="43">atenção</text>
    <text x="448" y="43">ok</text>
    <text x="618" y="43">ótimo</text>
  </g>

  <!-- marca do 50 (neutro) -->
  <line x1="380" y1="46" x2="380" y2="96" stroke="currentColor" stroke-width="1.5"/>
  <text x="380" y="112" font-size="11" font-weight="700" text-anchor="middle" fill="currentColor">50 · neutro</text>

  <!-- ticks -->
  <g font-size="11" text-anchor="middle" fill="currentColor" fill-opacity="0.7">
    <text x="40"  y="112">0</text>
    <text x="244" y="112">30</text>
    <text x="516" y="112">70</text>
    <text x="720" y="112">100</text>
  </g>
  <text x="380" y="138" font-size="11" text-anchor="middle" fill="currentColor" fill-opacity="0.6">Quanto mais à direita, mais tempo ativo em programa produtivo.</text>
</svg>
<figcaption>Faixas do Pulse: <strong>&lt;30</strong> ruim · <strong>≥30</strong> atenção · <strong>≥50</strong> ok · <strong>≥70</strong> ótimo.</figcaption>
</figure>

**Como ler na prática:**

- **Perto de 50 o tempo todo** → sinal de **programa sem categoria**: o tempo
  está contando como **neutro** (peso 0). Classifique esses programas (abaixo)
  para o Pulse passar a refletir o trabalho real.
- **Abaixo da meta** → se o site tem [meta](dashboards.md#metas-por-site), o
  painel marca com o selo **abaixo** quem fica sob o mínimo. Meta **0** = sem
  meta, ninguém é marcado.
- **Pulse baixo + muito tempo ativo** → tempo foi gasto em programa improdutivo.
  **Pulse ~50 + pouco tempo ativo** → quase não houve atividade medida; o número
  diz pouco — olhe **Ativo** e **Dias**.
- **Pulse médio** (cards e widget) é a **média simples** dos colaboradores do
  recorte — serve de termômetro do time, não de nota individual.

---

## Como configurar o Pulse

O Pulse se ajusta em **duas telas** do menu **Monitoramento**, cada uma conforme
o seu perfil de acesso:

1. **Classificação de programas** — que peso cada programa tem (o que mexe no
   cálculo).
2. **[Metas por site](dashboards.md#metas-por-site)** — o Pulse mínimo esperado
   (o que define quem aparece como *abaixo*).

### 1 · Classificação de programas

É aqui que a corretora decide o que é produtivo. Cada **regra** liga um
**programa** (o executável, ex.: `chrome.exe`) — e, opcionalmente, um **trecho do
título da janela** — a uma **categoria** e a um **peso de −2 a +2**.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 420" role="img"
     aria-label="Tela Classificação de programas: formulário de nova regra com programa, título, categoria e peso, e tabela de regras abaixo"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="412" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="320" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/>
  <text x="94" y="25" font-size="10.5" fill="currentColor" fill-opacity="0.55">web.gestao.one/monitoramento/categorias-programa</text>

  <!-- nav -->
  <line x1="190" y1="38" x2="190" y2="416" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="22" y="72"  font-size="12" fill="currentColor" fill-opacity="0.55">Monitoramento</text>
  <text x="28" y="98"  font-size="12.5" fill="currentColor" fill-opacity="0.7">Painel do gestor</text>
  <text x="28" y="124" font-size="12.5" fill="currentColor" fill-opacity="0.7">Perfis de captura</text>
  <rect x="8" y="136" width="176" height="28" rx="6" fill="currentColor" fill-opacity="0.08"/>
  <rect x="8" y="136" width="3" height="28" fill="currentColor" fill-opacity="0.55"/>
  <text x="28" y="155" font-size="12" font-weight="700" fill="currentColor">Classificação de programas</text>
  <text x="28" y="181" font-size="12.5" fill="currentColor" fill-opacity="0.7">Palavras-chave</text>

  <!-- título -->
  <text x="210" y="66" font-size="16" font-weight="700" fill="currentColor">Classificação de programas</text>
  <text x="210" y="85" font-size="11" fill="currentColor" fill-opacity="0.55">Define o peso de produtividade que alimenta o Pulse.</text>

  <!-- form nova regra -->
  <rect x="210" y="96" width="530" height="84" rx="8" fill="currentColor" fill-opacity="0.04" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="224" y="115" font-size="11" font-weight="700" fill="currentColor">Nova regra</text>
  <g font-size="9.5" fill="currentColor" fill-opacity="0.55">
    <text x="224" y="132">Programa (exe)</text>
    <text x="358" y="132">Título contém (opcional)</text>
    <text x="520" y="132">Categoria</text>
    <text x="612" y="132">Peso</text>
  </g>
  <rect x="224" y="138" width="126" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/>
  <text x="234" y="155" font-size="11" fill="currentColor" fill-opacity="0.45">chrome.exe</text>
  <rect x="358" y="138" width="150" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/>
  <text x="368" y="155" font-size="11" fill="currentColor" fill-opacity="0.45">uol</text>
  <rect x="516" y="138" width="86" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/>
  <text x="526" y="155" font-size="11" fill="currentColor" fill-opacity="0.45">Distração</text>
  <rect x="610" y="138" width="56" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/>
  <text x="620" y="155" font-size="11" fill="currentColor" fill-opacity="0.7">−1 ▾</text>
  <rect x="676" y="138" width="56" height="26" rx="6" fill="currentColor" fill-opacity="0.16"/>
  <text x="704" y="155" font-size="10" font-weight="600" text-anchor="middle" fill="currentColor">Adicionar</text>

  <!-- tabela -->
  <g font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.6">
    <text x="224" y="206">PROGRAMA</text>
    <text x="358" y="206">TÍTULO CONTÉM</text>
    <text x="520" y="206">CATEGORIA</text>
    <text x="636" y="206">PESO</text>
    <text x="732" y="206" text-anchor="end">AÇÕES</text>
  </g>
  <line x1="210" y1="214" x2="740" y2="214" stroke="currentColor" stroke-opacity="0.2"/>

  <g font-size="11.5" fill="currentColor">
    <!-- linha 1 -->
    <text x="224" y="238" font-weight="600">chrome.exe</text>
    <text x="358" y="238" fill-opacity="0.75">uol</text>
    <text x="520" y="238" fill-opacity="0.85">Distração</text>
    <text x="636" y="238" fill="#e05260" font-weight="700">−1</text>
    <text x="732" y="238" text-anchor="end" fill-opacity="0.5" font-size="10">editar · remover</text>
    <line x1="210" y1="250" x2="740" y2="250" stroke="currentColor" stroke-opacity="0.1"/>
    <!-- linha 2 -->
    <text x="224" y="274" font-weight="600">excel.exe</text>
    <text x="358" y="274" fill-opacity="0.4">— (programa todo)</text>
    <text x="520" y="274" fill-opacity="0.85">Planilhas</text>
    <text x="636" y="274" fill="#22a06b" font-weight="700">+1</text>
    <text x="732" y="274" text-anchor="end" fill-opacity="0.5" font-size="10">editar · remover</text>
    <line x1="210" y1="286" x2="740" y2="286" stroke="currentColor" stroke-opacity="0.1"/>
    <!-- linha 3 -->
    <text x="224" y="310" font-weight="600">crm.exe</text>
    <text x="358" y="310" fill-opacity="0.4">— (programa todo)</text>
    <text x="520" y="310" fill-opacity="0.85">Sistema da corretora</text>
    <text x="636" y="310" fill="#22a06b" font-weight="700">+2</text>
    <text x="732" y="310" text-anchor="end" fill-opacity="0.5" font-size="10">editar · remover</text>
    <line x1="210" y1="322" x2="740" y2="322" stroke="currentColor" stroke-opacity="0.1"/>
    <!-- linha 4 -->
    <text x="224" y="346" font-weight="600">steam.exe</text>
    <text x="358" y="346" fill-opacity="0.4">— (programa todo)</text>
    <text x="520" y="346" fill-opacity="0.85">Jogos</text>
    <text x="636" y="346" fill="#e05260" font-weight="700">−2</text>
    <text x="732" y="346" text-anchor="end" fill-opacity="0.5" font-size="10">editar · remover</text>
  </g>

  <text x="210" y="386" font-size="10.5" fill="currentColor" fill-opacity="0.55">A regra com título vence a regra só-programa. Programa fora da lista conta como neutro (0).</text>
</svg>
<figcaption>Tela <strong>Classificação de programas</strong> — uma regra por linha; o peso (−2 a +2) é o que entra no Pulse.</figcaption>
</figure>

**A escala de peso** (é a mesma do seletor da tela):

| Peso | Sentido | Exemplos típicos |
| --- | --- | --- |
| **+2** | Muito produtivo | sistema central da corretora, CRM |
| **+1** | Produtivo | Office (Word/Excel), e-mail, comunicação (Teams) |
| **0** | Neutro | navegador genérico; **todo programa fora da lista** |
| **−1** | Distração | mensageiro pessoal, streaming de música, sites pessoais |
| **−2** | Muito improdutivo | jogos |

**Regra = programa + título (opcional):**

- **Sem título** → vale para o programa inteiro (ex.: um sistema desktop que é
  sempre trabalho).
- **Com título** → vale só quando o **título da janela contém** o termo (sem ligar
  para maiúsculas/minúsculas e acentos). Ex.: no `chrome.exe`, `uol` é distração,
  mas o sistema da corretora é trabalho. **A regra com título vence** a regra
  só-programa.
- Salvar sobre um par (programa + título) já existente **atualiza** a categoria e
  o peso. **Remover** uma regra devolve o programa ao **peso padrão** (ou a neutro,
  se não houver padrão).

!!! info "Padrões do sistema × ajustes da corretora"
    - Já existe um conjunto de **padrões globais** curado pela equipe
      **gestao.one**, que classifica os programas mais comuns — é o ponto de
      partida, sem você configurar nada.
    - As regras que **você** cria são **ajustes da corretora** e têm **prioridade**
      sobre o padrão global para o seu contexto.
    - **Programa que ninguém classificou conta como neutro (peso 0)**: não ajuda
      nem prejudica. Por isso, se a equipe vive num sistema interno ainda não
      classificado, o Pulse fica perto de 50 — é o sinal para cadastrar aquele
      `exe` aqui.

### 2 · Metas por site

A meta é o **Pulse mínimo** esperado em cada site; quem fica abaixo é destacado no
painel. É configuração de **leitura** do Pulse (não muda o cálculo) — detalhes e
desenho da tela em **[Dashboards → Metas por site](dashboards.md#metas-por-site)**.

!!! quote "Sob o capô"
    A classificação usa `GET/POST/DELETE /ss2/program-categories` (escopo da
    empresa); as metas usam `GET/PATCH /ss2/goals`.
