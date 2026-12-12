# SS2 · Painel Web — Dashboards (Produtividade)

As telas de **produtividade**: o panorama do gestor, as metas por site e o
relatório de horas. Tudo gira em torno do **pulse**.

!!! abstract "O que é o Pulse"
    O **Pulse** é a **nota de produtividade** de um colaborador num período: um
    número de **0 a 100**, onde **50 é neutro**. Ele **não** mede *quanto* tempo
    a pessoa ficou na máquina — mede a **qualidade** do tempo ativo, pesando-o
    pela **categoria** dos programas usados (produtivo puxa pra cima,
    improdutivo puxa pra baixo, neutro não mexe).

    - **Acima de 50** — o tempo ativo foi predominantemente em programa produtivo.
    - **50** — equilíbrio, ou **sem atividade medida** no período.
    - **Abaixo de 50** — predominou programa improdutivo.

    **Cores por faixa:** **≥70** ótimo · **≥50** ok · **≥30** atenção · **<30** ruim.

!!! quote "Sob o capô"
    `pulse = 50 + 25 × (tempo_ativo_ponderado ÷ tempo_ativo)`. O peso médio por
    tempo ativo vai de **−2 a +2** — daí o **×25**, que abre 50 pontos para cada
    lado — e o resultado é travado entre **0 e 100**. Sem tempo ativo → **50**.
    A mesma fórmula vale para o pulse do **dia** e para o do **período** (não
    divergem).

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

---

!!! quote "Sob o capô"
    Painel e widget usam `GET /ss2/reports/productivity-summary`; horas usam
    `GET /ss2/reports/worked-hours`; metas usam `GET/PATCH /ss2/goals`.
