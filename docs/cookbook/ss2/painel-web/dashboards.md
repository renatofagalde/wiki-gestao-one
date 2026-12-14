# SS2 · Painel Web — Dashboards (Produtividade)

As telas de **produtividade**: o panorama do gestor, as metas por site e o
relatório de horas. Tudo gira em torno do **pulse**.

!!! abstract "Pulse"
    A nota **0–100** (50 = neutro) de produtividade: pondera o **tempo ativo**
    pela **categoria** dos programas usados. **O que é, como é calculado e onde
    os programas são configurados** → página **[Pulse](pulse.md)**.
    Cores por faixa: **≥70** ótimo · **≥50** ok · **≥30** atenção · **<30** ruim.

---

## Painel do gestor

**Para que serve:** resumo de produtividade por colaborador no período — quem
está ativo, quanto tempo ativo/ocioso, pulse e se está abaixo da meta.

**O que você vê:**

- Filtros: **De / Até / Site / Colaborador**.
- Cards de KPI: **Colaboradores**, **Pulse médio**, **Tempo ativo total**.
- Tabela: **Colaborador · Site · Pulse** (com selo *abaixo* se < meta) **· Meta ·
  Ativo · Ocioso · Dias ativos**.
- Link **Definir metas** (só para quem pode editar metas).

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 430" role="img"
     aria-label="Tela Painel do gestor: filtros, três cards de KPI e tabela de colaboradores com Pulse colorido e selo abaixo da meta"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="422" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="300" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/>
  <text x="94" y="25" font-size="10.5" fill="currentColor" fill-opacity="0.55">web.gestao.one/monitoramento/painel</text>

  <!-- nav -->
  <line x1="190" y1="38" x2="190" y2="426" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="22" y="72"  font-size="12" fill="currentColor" fill-opacity="0.55">Monitoramento</text>
  <rect x="8" y="84" width="176" height="28" rx="6" fill="currentColor" fill-opacity="0.08"/>
  <rect x="8" y="84" width="3" height="28" fill="currentColor" fill-opacity="0.55"/>
  <text x="28" y="103" font-size="12.5" font-weight="700" fill="currentColor">Painel do gestor</text>
  <text x="28" y="129" font-size="12.5" fill="currentColor" fill-opacity="0.7">Classificação de programas</text>
  <text x="28" y="155" font-size="12.5" fill="currentColor" fill-opacity="0.7">Dispositivos</text>

  <!-- título + definir metas -->
  <text x="210" y="66" font-size="16" font-weight="700" fill="currentColor">Painel do gestor</text>
  <rect x="648" y="52" width="84" height="22" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/>
  <text x="690" y="67" font-size="10.5" text-anchor="middle" fill="currentColor" fill-opacity="0.8">Definir metas</text>

  <!-- filtros -->
  <g font-size="10.5" fill="currentColor" fill-opacity="0.75">
    <rect x="210" y="82" width="96"  height="24" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.28"/><text x="220" y="98">De</text>
    <rect x="314" y="82" width="96"  height="24" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.28"/><text x="324" y="98">Até</text>
    <rect x="418" y="82" width="120" height="24" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.28"/><text x="428" y="98">Site</text>
    <rect x="546" y="82" width="120" height="24" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.28"/><text x="556" y="98">Colaborador</text>
    <rect x="674" y="82" width="58"  height="24" rx="6" fill="currentColor" fill-opacity="0.14"/><text x="703" y="98" text-anchor="middle" font-weight="600" fill="currentColor" fill-opacity="1">Aplicar</text>
  </g>

  <!-- KPI cards -->
  <g>
    <rect x="210" y="118" width="168" height="56" rx="8" fill="currentColor" fill-opacity="0.04" stroke="currentColor" stroke-opacity="0.15"/>
    <text x="224" y="138" font-size="10" fill="currentColor" fill-opacity="0.55">Colaboradores</text>
    <text x="224" y="162" font-size="20" font-weight="700" fill="currentColor">8</text>
    <rect x="386" y="118" width="168" height="56" rx="8" fill="currentColor" fill-opacity="0.04" stroke="currentColor" stroke-opacity="0.15"/>
    <text x="400" y="138" font-size="10" fill="currentColor" fill-opacity="0.55">Pulse médio</text>
    <text x="400" y="162" font-size="20" font-weight="700" fill="#22a06b">72</text>
    <rect x="562" y="118" width="170" height="56" rx="8" fill="currentColor" fill-opacity="0.04" stroke="currentColor" stroke-opacity="0.15"/>
    <text x="576" y="138" font-size="10" fill="currentColor" fill-opacity="0.55">Tempo ativo total</text>
    <text x="576" y="162" font-size="20" font-weight="700" fill="currentColor">41h 20m</text>
  </g>

  <!-- tabela -->
  <g font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.6">
    <text x="214" y="202">COLABORADOR</text>
    <text x="360" y="202">SITE</text>
    <text x="498" y="202" text-anchor="end">PULSE</text>
    <text x="560" y="202" text-anchor="end">META</text>
    <text x="628" y="202" text-anchor="end">ATIVO</text>
    <text x="690" y="202" text-anchor="end">OCIOSO</text>
    <text x="732" y="202" text-anchor="end">DIAS</text>
  </g>
  <line x1="210" y1="210" x2="740" y2="210" stroke="currentColor" stroke-opacity="0.2"/>

  <g font-size="11.5" fill="currentColor">
    <!-- Ana -->
    <text x="214" y="234">Ana Prado</text>
    <text x="360" y="234" fill-opacity="0.7">Matriz</text>
    <text x="498" y="234" text-anchor="end" font-weight="700" fill="#22a06b">84</text>
    <text x="560" y="234" text-anchor="end" fill-opacity="0.6">60</text>
    <text x="628" y="234" text-anchor="end" fill-opacity="0.85">6h 10m</text>
    <text x="690" y="234" text-anchor="end" fill-opacity="0.6">42m</text>
    <text x="732" y="234" text-anchor="end" fill-opacity="0.6">5</text>
    <line x1="210" y1="246" x2="740" y2="246" stroke="currentColor" stroke-opacity="0.1"/>
    <!-- Bruno (abaixo) -->
    <text x="214" y="270">Bruno Lima</text>
    <text x="360" y="270" fill-opacity="0.7">Matriz</text>
    <text x="470" y="270" text-anchor="end" font-weight="700" fill="#e05260">41</text>
    <text x="498" y="270" text-anchor="end" font-size="9" fill="#e05260">abaixo</text>
    <text x="560" y="270" text-anchor="end" fill-opacity="0.6">60</text>
    <text x="628" y="270" text-anchor="end" fill-opacity="0.85">5h 30m</text>
    <text x="690" y="270" text-anchor="end" fill-opacity="0.6">1h 05m</text>
    <text x="732" y="270" text-anchor="end" fill-opacity="0.6">5</text>
    <line x1="210" y1="282" x2="740" y2="282" stroke="currentColor" stroke-opacity="0.1"/>
    <!-- Carla -->
    <text x="214" y="306">Carla Souza</text>
    <text x="360" y="306" fill-opacity="0.7">Filial Sul</text>
    <text x="498" y="306" text-anchor="end" font-weight="700" fill="#d98a0b">58</text>
    <text x="560" y="306" text-anchor="end" fill-opacity="0.6">—</text>
    <text x="628" y="306" text-anchor="end" fill-opacity="0.85">4h 48m</text>
    <text x="690" y="306" text-anchor="end" fill-opacity="0.6">55m</text>
    <text x="732" y="306" text-anchor="end" fill-opacity="0.6">4</text>
    <line x1="210" y1="318" x2="740" y2="318" stroke="currentColor" stroke-opacity="0.1"/>
    <!-- Diego -->
    <text x="214" y="342">Diego Alves</text>
    <text x="360" y="342" fill-opacity="0.7">Filial Sul</text>
    <text x="498" y="342" text-anchor="end" font-weight="700" fill="#22a06b">77</text>
    <text x="560" y="342" text-anchor="end" fill-opacity="0.6">—</text>
    <text x="628" y="342" text-anchor="end" fill-opacity="0.85">6h 02m</text>
    <text x="690" y="342" text-anchor="end" fill-opacity="0.6">38m</text>
    <text x="732" y="342" text-anchor="end" fill-opacity="0.6">5</text>
  </g>

  <text x="210" y="384" font-size="10.5" fill="currentColor" fill-opacity="0.55">O número do Pulse é colorido pela faixa; o selo “abaixo” aparece quando o Pulse não atinge a meta do site.</text>
</svg>
<figcaption>Tela <strong>Painel do gestor</strong> — KPIs no topo e uma linha por colaborador; <strong>Bruno</strong> está <em>abaixo</em> da meta 60.</figcaption>
</figure>

!!! note "Teto de período"
    O intervalo é limitado a **30 dias** por consulta (o backend recusa acima
    disso). Para históricos longos, consulte por partes.

---

## Metas por site

**Para que serve:** define o **pulse mínimo** esperado de cada site. O Painel usa
isso para marcar quem está **abaixo da meta**.

**O que você vê:** tabela com **Site** e **Pulse mínimo** (0–100), com **Salvar**
por linha. **0 = sem meta** (ninguém é marcado como abaixo).

Abre pelo link **Definir metas** no Painel do gestor. Exige permissão de metas;
sem ela: *"Você não tem acesso às metas."* Só aceita sites dentro do seu escopo.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 230" role="img"
     aria-label="Tela Metas por site: tabela com cada site e um campo de Pulse mínimo de 0 a 100 com botão Salvar por linha"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="222" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="300" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/>
  <text x="94" y="25" font-size="10.5" fill="currentColor" fill-opacity="0.55">web.gestao.one/monitoramento/metas</text>

  <text x="28" y="66" font-size="16" font-weight="700" fill="currentColor">Metas por site</text>
  <text x="28" y="85" font-size="11" fill="currentColor" fill-opacity="0.55">Pulse mínimo (0–100) esperado em cada site. 0 = sem meta.</text>

  <g font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.6">
    <text x="32" y="112">SITE</text>
    <text x="560" y="112" text-anchor="end">PULSE MÍNIMO</text>
  </g>
  <line x1="28" y1="120" x2="732" y2="120" stroke="currentColor" stroke-opacity="0.2"/>

  <g font-size="12" fill="currentColor">
    <text x="32" y="146">Matriz</text>
    <rect x="470" y="132" width="90" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/>
    <text x="482" y="150" fill-opacity="0.9">60</text>
    <rect x="576" y="132" width="60" height="26" rx="6" fill="currentColor" fill-opacity="0.16"/>
    <text x="606" y="150" font-size="10.5" font-weight="600" text-anchor="middle" fill="currentColor">Salvar</text>
    <line x1="28" y1="168" x2="732" y2="168" stroke="currentColor" stroke-opacity="0.1"/>

    <text x="32" y="194">Filial Sul</text>
    <rect x="470" y="180" width="90" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/>
    <text x="482" y="198" fill-opacity="0.9">0</text>
    <rect x="576" y="180" width="60" height="26" rx="6" fill="currentColor" fill-opacity="0.16"/>
    <text x="606" y="198" font-size="10.5" font-weight="600" text-anchor="middle" fill="currentColor">Salvar</text>
    <text x="646" y="198" font-size="10" fill="#22a06b">Salvo</text>
  </g>
</svg>
<figcaption>Tela <strong>Metas por site</strong> — um Pulse mínimo por site; <strong>0</strong> em <em>Filial Sul</em> significa sem meta.</figcaption>
</figure>

---

## Horas trabalhadas

**Para que serve:** tempo **ativo × ocioso** por colaborador e por dia.

**O que você vê:** filtros (**De / Até / Colaborador**) e tabela **Colaborador ·
Dia · Ativo · Ocioso**.

---

## Widget da Home ("Visão geral")

Na **Visão geral** do console há um widget de produtividade dos **últimos 7
dias**: KPIs (Colaboradores / Pulse médio / Tempo ativo) e um gráfico dos
**maiores pulses**. O link **Abrir painel** leva ao Painel do gestor. Se você não
tiver acesso ao monitoramento, o widget simplesmente não aparece (não quebra a
Home).

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 300" role="img"
     aria-label="Widget Produtividade da Visão geral: três KPIs e um gráfico de barras dos maiores Pulses, com link Abrir painel"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="292" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.3"/>

  <text x="24" y="38" font-size="15" font-weight="700" fill="currentColor">Produtividade</text>
  <text x="732" y="38" font-size="11" text-anchor="end" fill="#2f74c0">Abrir painel ›</text>
  <text x="24" y="58" font-size="10.5" fill="currentColor" fill-opacity="0.55">Últimos 7 dias · pulse 0–100 (50 = neutro).</text>

  <!-- KPIs -->
  <rect x="24" y="72" width="226" height="54" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="38" y="92" font-size="10" fill="currentColor" fill-opacity="0.55">Colaboradores</text>
  <text x="38" y="116" font-size="18" font-weight="700" fill="currentColor">8</text>
  <rect x="266" y="72" width="226" height="54" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="280" y="92" font-size="10" fill="currentColor" fill-opacity="0.55">Pulse médio</text>
  <text x="280" y="116" font-size="18" font-weight="700" fill="#22a06b">72</text>
  <rect x="508" y="72" width="224" height="54" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="522" y="92" font-size="10" fill="currentColor" fill-opacity="0.55">Tempo ativo</text>
  <text x="522" y="116" font-size="18" font-weight="700" fill="currentColor">41h 20m</text>

  <!-- maiores pulses (barras) -->
  <rect x="24" y="140" width="708" height="140" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="38" y="162" font-size="9.5" font-weight="700" fill="currentColor" fill-opacity="0.6">MAIORES PULSES</text>

  <g font-size="11" fill="currentColor">
    <text x="38" y="186">Ana Prado</text>
    <rect x="150" y="177" width="486" height="12" rx="6" fill="#22a06b" fill-opacity="0.85"/>
    <text x="646" y="186" fill-opacity="0.8">84</text>

    <text x="38" y="212">Diego Alves</text>
    <rect x="150" y="203" width="446" height="12" rx="6" fill="#22a06b" fill-opacity="0.85"/>
    <text x="606" y="212" fill-opacity="0.8">77</text>

    <text x="38" y="238">Carla Souza</text>
    <rect x="150" y="229" width="336" height="12" rx="6" fill="#d98a0b" fill-opacity="0.85"/>
    <text x="496" y="238" fill-opacity="0.8">58</text>

    <text x="38" y="264">Bruno Lima</text>
    <rect x="150" y="255" width="238" height="12" rx="6" fill="#e05260" fill-opacity="0.85"/>
    <text x="398" y="264" fill-opacity="0.8">41</text>
  </g>
</svg>
<figcaption>Widget <strong>Produtividade</strong> na Visão geral — panorama de 7 dias e ranking de Pulse.</figcaption>
</figure>

---

!!! quote "Sob o capô"
    Painel e widget usam `GET /ss2/reports/productivity-summary`; horas usam
    `GET /ss2/reports/worked-hours`; metas usam `GET/PATCH /ss2/goals`.
