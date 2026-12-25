# Conta corrente — o caixa

Recebíveis mostra o **direito** (quanto cada pessoa tem a receber). A **conta
corrente** mostra o **caixa**: o que **efetivamente entrou e saiu** da corretora.
Quando uma comissão é confirmada, ela vira **crédito** na conta; o aluguel, a
energia e os repasses são **débitos**. É o extrato do dinheiro de verdade.

São **quatro telas**, na seção **Conta corrente** do menu:

| Tela | Quem vê | Para quê |
| --- | --- | --- |
| **Meu extrato** | todos | os lançamentos da **própria pessoa** |
| **Saldo e movimentos** | gestão | saldo e extrato **da unidade** (site) |
| **Saldo consolidado** | gestão | saldo **por unidade** + total da empresa |
| **Novo lançamento** | admin · gerente · financeiro | registrar uma entrada/saída **manual** |

!!! info "O menu vem do servidor (RBAC)"
    "Meu extrato" aparece para **todos**. "Saldo e movimentos" e "Saldo
    consolidado" só aparecem para quem tem permissão de leitura na conta
    (`admin`, `gerente`, `financeiro`). **Vendedor e operacional não veem** a
    visão da corretora — e o botão **Novo lançamento** fica **desabilitado** para
    quem não pode lançar. Não é bug: é o acesso.

## 15.1 · Crédito ou débito vem do **tipo**, não do sinal

Um ponto que confunde: no extrato **o valor nunca é negativo**. Quem decide se o
lançamento é **entrada (crédito)** ou **saída (débito)** é o **tipo do movimento**
(sua *natureza*), não o sinal do número. As **saídas aparecem em vermelho**; as
entradas, em cor neutra.

!!! warning "Valor sempre positivo"
    Digite `150,00` tanto para uma despesa quanto para uma receita. O **tipo**
    (ex.: *Aluguel* = débito; *Comissão confirmada* = crédito) é que define o lado.
    Como no resto do sistema, **dinheiro é decimal de 4 casas** — digite
    `1500,00`, o sistema guarda o valor exato.

## 15.2 · Meu extrato — o que é meu

**Onde:** menu → **Conta corrente** → **Meu extrato**.

Qualquer pessoa vê aqui os **seus** lançamentos: data, tipo, descrição e valor —
tipicamente as **comissões confirmadas** creditadas a ela (o espelho, no caixa,
do que Recebíveis mostra como direito). O vendedor **nunca** vê o agregado da
corretora, só o próprio.

## 15.3 · Saldo e movimentos — o caixa da unidade

**Onde:** menu → **Conta corrente** → **Saldo e movimentos** (gestão).

O **saldo atual** da unidade fica no topo, com **tiles de resumo por categoria**.
Abaixo, o extrato do **período** — por padrão os **últimos 31 dias** — com filtro
por **categoria** e botão **Exportar CSV**.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 360" role="img"
     aria-label="Tela Saldo e movimentos: saldo, resumo por categoria, filtro de período e extrato"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="352" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="300" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one — Senna (dono/admin)</text>
  <text x="520" y="25" font-size="11" fill="currentColor" fill-opacity="0.75">+ Novo lançamento</text><rect x="505" y="10" width="130" height="22" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/>

  <text x="22" y="66" font-size="17" font-weight="700" fill="currentColor">Conta corrente</text>
  <!-- tiles -->
  <rect x="22" y="80" width="150" height="56" rx="8" fill="currentColor" fill-opacity="0.06"/>
  <text x="34" y="100" font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.5">SALDO ATUAL</text>
  <text x="34" y="122" font-size="18" font-weight="700" fill="currentColor">R$ 1.350,00</text>
  <rect x="182" y="80" width="150" height="56" rx="8" fill="currentColor" fill-opacity="0.04"/>
  <text x="194" y="100" font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.5">COMISSÕES</text>
  <text x="194" y="122" font-size="15" font-weight="600" fill="currentColor">R$ 1.890,00</text>
  <rect x="342" y="80" width="150" height="56" rx="8" fill="currentColor" fill-opacity="0.04"/>
  <text x="354" y="100" font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.5">OCUPAÇÃO</text>
  <text x="354" y="122" font-size="15" font-weight="600" fill="currentColor">R$ 540,00</text>

  <!-- filtros -->
  <text x="22" y="162" font-size="10" fill="currentColor" fill-opacity="0.55">Início</text><rect x="22" y="168" width="110" height="24" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="32" y="184" font-size="11" fill="currentColor">01/11/2026</text>
  <text x="146" y="162" font-size="10" fill="currentColor" fill-opacity="0.55">Fim</text><rect x="146" y="168" width="110" height="24" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="156" y="184" font-size="11" fill="currentColor">01/12/2026</text>
  <text x="270" y="162" font-size="10" fill="currentColor" fill-opacity="0.55">Categoria</text><rect x="270" y="168" width="150" height="24" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="280" y="184" font-size="11" fill="currentColor">Todas ▾</text>
  <rect x="636" y="168" width="100" height="24" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="686" y="184" font-size="11" text-anchor="middle" fill="currentColor" fill-opacity="0.75">Exportar CSV</text>

  <!-- tabela -->
  <line x1="22" y1="210" x2="738" y2="210" stroke="currentColor" stroke-opacity="0.2"/>
  <g font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.5"><text x="22" y="224">TIPO</text><text x="250" y="224">DATA</text><text x="360" y="224">CATEGORIA</text><text x="520" y="224">DESCRIÇÃO</text><text x="736" y="224" text-anchor="end">VALOR</text></g>
  <g font-size="12">
    <text x="22" y="250" fill="currentColor">Comissão confirmada</text><text x="250" y="250" fill="currentColor" fill-opacity="0.7">28/11/2026</text><text x="360" y="250" fill="currentColor" fill-opacity="0.7">COMISSÕES</text><text x="520" y="250" fill="currentColor" fill-opacity="0.7">APÓLICE #1024</text><text x="736" y="250" text-anchor="end" font-weight="600" fill="currentColor">R$ 1.890,00</text>
    <text x="22" y="276" fill="currentColor">Aluguel</text><text x="250" y="276" fill="currentColor" fill-opacity="0.7">25/11/2026</text><text x="360" y="276" fill="currentColor" fill-opacity="0.7">OCUPAÇÃO</text><text x="520" y="276" fill="currentColor" fill-opacity="0.7">SALA 302</text><text x="736" y="276" text-anchor="end" font-weight="600" fill="#d4504a">−R$ 500,00</text>
    <text x="22" y="302" fill="currentColor">Energia elétrica</text><text x="250" y="302" fill="currentColor" fill-opacity="0.7">22/11/2026</text><text x="360" y="302" fill="currentColor" fill-opacity="0.7">OCUPAÇÃO</text><text x="520" y="302" fill="currentColor" fill-opacity="0.7">NOV/2026</text><text x="736" y="302" text-anchor="end" font-weight="600" fill="#d4504a">−R$ 40,00</text>
    <text x="22" y="328" fill="currentColor">Repasse ao vendedor</text><text x="250" y="328" fill="currentColor" fill-opacity="0.7">20/11/2026</text><text x="360" y="328" fill="currentColor" fill-opacity="0.7">COMISSIONAMENTO</text><text x="520" y="328" fill="currentColor" fill-opacity="0.7">MASSA</text><text x="736" y="328" text-anchor="end" font-weight="600" fill="#d4504a">−R$ 135,00</text>
  </g>
</svg>
<figcaption>Tela <strong>Saldo e movimentos</strong> — saldo, resumo por categoria e extrato do período (saídas em vermelho).</figcaption>
</figure>

!!! note "Por que o período é de até 31 dias"
    O extrato trabalha em **janelas de no máximo 31 dias** — mantém a tela rápida
    e o relatório legível. Escolheu um intervalo maior? O sistema avisa e pede para
    ajustar as datas. Para outro mês, é só mover a janela. O **Exportar CSV** leva
    exatamente o recorte na tela — abre no Excel para conferência ou relatório.

## 15.4 · Novo lançamento — registrar na mão

**Quem:** `admin`, `gerente` ou `financeiro`. **Onde:** botão **Novo lançamento**,
no topo de *Saldo e movimentos*.

Nem tudo vem de comissão: aluguel, energia, tarifas, um repasse. Esses entram
**manualmente**. Você **não escolhe a conta** — o lançamento cai na conta da
**unidade ativa** (o sistema resolve pelo contexto). Preencha:

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 330" role="img"
     aria-label="Diálogo Novo lançamento com tipo, valor, data, categoria e descrição"
     style="width:100%;height:auto;max-width:460px;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="512" height="322" rx="12" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <text x="28" y="40" font-size="16" font-weight="700" fill="currentColor">Novo lançamento</text>
  <text x="488" y="40" font-size="16" text-anchor="end" fill="currentColor" fill-opacity="0.5">✕</text>
  <g font-size="10.5" font-weight="700" fill="currentColor" fill-opacity="0.55">
    <text x="28" y="74">TIPO</text><text x="28" y="134">VALOR</text><text x="270" y="134">DATA DE COMPETÊNCIA</text><text x="28" y="194">CATEGORIA (OPCIONAL)</text><text x="28" y="254">DESCRIÇÃO (OPCIONAL)</text>
  </g>
  <rect x="28" y="80" width="460" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="40" y="98" font-size="12" fill="currentColor">Aluguel · saída ▾</text>
  <rect x="28" y="140" width="220" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="238" y="158" font-size="12" text-anchor="end" fill="currentColor">500,00</text>
  <rect x="270" y="140" width="218" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="282" y="158" font-size="12" fill="currentColor">25/11/2026</text>
  <rect x="28" y="200" width="460" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="40" y="218" font-size="12" fill="currentColor">OCUPAÇÃO</text>
  <rect x="28" y="260" width="460" height="30" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="40" y="279" font-size="12" fill="currentColor">ALUGUEL SALA 302 — NOV/2026</text>
  <rect x="300" y="300" width="90" height="22" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="345" y="315" font-size="11" text-anchor="middle" fill="currentColor" fill-opacity="0.7">Cancelar</text>
  <rect x="398" y="300" width="90" height="22" rx="6" fill="currentColor" fill-opacity="0.85"/><text x="443" y="315" font-size="11" text-anchor="middle" fill="var(--md-default-bg-color)">Lançar</text>
</svg>
<figcaption>Diálogo <strong>Novo lançamento</strong> — o tipo define entrada/saída; o valor é sempre positivo.</figcaption>
</figure>

- **Tipo** — define a natureza (entrada/saída). Ex.: *Aluguel* (saída), *Ajuste de crédito* (entrada).
- **Valor** — decimal, **sempre positivo** (`500,00`).
- **Data de competência** — a que dia o lançamento pertence (padrão: hoje).
- **Categoria** e **descrição** — opcionais; gravadas em **MAIÚSCULO**. A categoria
  alimenta os **tiles de resumo** e o **filtro** do extrato.

!!! tip "Clicar duas vezes não duplica"
    O lançamento é protegido contra **duplo-clique e reenvio**: se a rede oscilar e
    você clicar de novo, o sistema reconhece e **não cria um movimento repetido**.

## 15.5 · Saldo consolidado — todas as unidades

**Onde:** menu → **Conta corrente** → **Saldo consolidado** (gestão).

Corretora com mais de uma **unidade** (site)? Esta tela traz **um cartão por
unidade** com o saldo de cada conta e o **total somado** no topo. Clicar numa
unidade **abre o extrato** dela.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 240" role="img"
     aria-label="Tela Saldo consolidado com um cartão por unidade e total da empresa"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="232" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="300" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one — Senna (dono/admin)</text>
  <text x="22" y="66" font-size="17" font-weight="700" fill="currentColor">Saldo consolidado</text>
  <rect x="22" y="80" width="716" height="44" rx="8" fill="currentColor" fill-opacity="0.06"/>
  <text x="34" y="98" font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.5">TOTAL CONSOLIDADO</text><text x="34" y="117" font-size="18" font-weight="700" fill="currentColor">R$ 2.100,00</text>
  <text x="726" y="108" font-size="11" text-anchor="end" fill="currentColor" fill-opacity="0.55">2 unidades</text>
  <!-- cards -->
  <rect x="22" y="138" width="350" height="78" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.2"/>
  <text x="38" y="166" font-size="13" font-weight="600" fill="currentColor">Matriz — São Paulo</text><text x="38" y="186" font-size="10.5" fill="currentColor" fill-opacity="0.5">conta ativa</text><text x="356" y="178" font-size="15" text-anchor="end" font-weight="700" fill="currentColor">R$ 1.350,00</text><text x="356" y="198" font-size="11" text-anchor="end" fill="currentColor" fill-opacity="0.4">abrir extrato →</text>
  <rect x="388" y="138" width="350" height="78" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.2"/>
  <text x="404" y="166" font-size="13" font-weight="600" fill="currentColor">Filial — Campinas</text><text x="404" y="186" font-size="10.5" fill="currentColor" fill-opacity="0.5">conta ativa</text><text x="722" y="178" font-size="15" text-anchor="end" font-weight="700" fill="currentColor">R$ 750,00</text><text x="722" y="198" font-size="11" text-anchor="end" fill="currentColor" fill-opacity="0.4">abrir extrato →</text>
</svg>
<figcaption>Tela <strong>Saldo consolidado</strong> — saldo por unidade e total da empresa.</figcaption>
</figure>

!!! info "Só as unidades que você pode ver"
    A lista traz **apenas as unidades que o seu acesso alcança** — o total é a soma
    dessas. Se faltar uma unidade, é permissão: fale com o administrador. Ao clicar,
    o sistema **troca a unidade ativa** e abre *Saldo e movimentos* dela.

## Recebíveis × conta corrente

Anda junto com os [Recebíveis](corretora/19-recebiveis.md): fecham o ciclo, mas
respondem a perguntas diferentes:

| | Recebíveis | Conta corrente |
| --- | --- | --- |
| Pergunta | Quanto cada um **tem a receber**? | O que **entrou e saiu** do caixa? |
| Origem | rateio das comissões confirmadas | comissões **+ lançamentos manuais** |
| Visão da pessoa | o seu direito | o seu extrato |

!!! success "O caixa fecha o ciclo"
    Do **zero** (uma conta) à **comissão distribuída** (Recebíveis) e ao **caixa**
    (conta corrente). Recebíveis é o **direito**; a conta corrente é o **dinheiro**.
