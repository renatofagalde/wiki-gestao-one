# 6 · Montar o time comercial

O **time** é o que permite pagar comissão para **grupos de pessoas** por papel
(diretor, gerente, vendedor). Aqui você cria o time e coloca cada membro no seu
papel.

!!! note "Papel de time ≠ perfil de acesso"
    Aqui é **quanto a pessoa ganha** (`director`, `manager`, `seller`). O que ela
    **vê** foi definido no [Passo 5](05-perfil-acesso.md).

## Pré-requisito

Só entra no time quem já é **usuário da corretora** e **aceitou o convite**. Se a
pessoa ainda não aceitou, o sistema recusa com *"Este usuário ainda não aceitou o
convite. Envie em Acessos → Usuários antes de adicioná-lo ao time."*

## A tela — Times

**Onde:** menu → **Comissões** → **Times**. Clique num **time** para abrir seus
**membros**.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 372" role="img"
     aria-label="Tela Times com um time aberto, seus membros e a linha de adicionar membro"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="364" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="280" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one</text>

  <line x1="190" y1="38" x2="190" y2="368" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="22" y="70" font-size="10.5" font-weight="700" fill="currentColor" fill-opacity="0.45">COMISSÕES</text>
  <rect x="8" y="80" width="176" height="26" rx="6" fill="currentColor" fill-opacity="0.08"/><rect x="8" y="80" width="3" height="26" fill="currentColor" fill-opacity="0.55"/>
  <text x="32" y="98" font-size="12.5" font-weight="700" fill="currentColor">Times</text>
  <text x="32" y="124" font-size="12.5" fill="currentColor" fill-opacity="0.7">Planos de comissão</text>
  <text x="32" y="150" font-size="12.5" fill="currentColor" fill-opacity="0.7">Multiplicador</text>
  <text x="32" y="176" font-size="12.5" fill="currentColor" fill-opacity="0.7">Leads</text>

  <text x="210" y="64" font-size="17" font-weight="700" fill="currentColor">Times</text>
  <text x="210" y="82" font-size="10.5" fill="currentColor" fill-opacity="0.55">Equipes comerciais da corretora.</text>
  <rect x="628" y="50" width="112" height="30" rx="7" fill="currentColor" fill-opacity="0.14"/><text x="642" y="70" font-size="18" fill="currentColor" fill-opacity="0.7">+</text><text x="658" y="69" font-size="12.5" font-weight="600" fill="currentColor">Novo time</text>

  <rect x="210" y="96" width="530" height="258" rx="9" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.2"/>
  <text x="228" y="122" font-size="14" font-weight="700" fill="currentColor">TIME SENNA</text>
  <text x="228" y="140" font-size="10.5" fill="currentColor" fill-opacity="0.55">Membros do time</text>
  <text x="690" y="122" font-size="11" fill="currentColor" fill-opacity="0.55" text-anchor="end">Fechar</text>

  <g font-size="12.5">
    <text x="228" y="168" fill="currentColor">Senna</text>
    <rect x="600" y="156" width="118" height="20" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="659" y="170" fill="currentColor" fill-opacity="0.8" text-anchor="middle">director</text>
    <text x="228" y="196" fill="currentColor">Barrichello</text>
    <rect x="600" y="184" width="118" height="20" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="659" y="198" fill="currentColor" fill-opacity="0.8" text-anchor="middle">manager</text>
    <text x="228" y="224" fill="currentColor">Massa</text>
    <rect x="600" y="212" width="118" height="20" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="659" y="226" fill="currentColor" fill-opacity="0.8" text-anchor="middle">seller</text>
  </g>

  <line x1="228" y1="252" x2="722" y2="252" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="228" y="278" font-size="11" fill="currentColor" fill-opacity="0.6">Adicionar membro</text>
  <rect x="228" y="288" width="240" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="242" y="308" font-size="12" fill="currentColor" fill-opacity="0.5">Usuário…</text>
  <rect x="478" y="288" width="120" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="492" y="308" font-size="12" fill="currentColor" fill-opacity="0.5">director</text>
  <rect x="608" y="288" width="110" height="30" rx="7" fill="currentColor" fill-opacity="0.14"/><text x="663" y="308" font-size="12" font-weight="600" fill="currentColor" text-anchor="middle">Adicionar</text>

  <g font-size="11" font-weight="700" text-anchor="middle">
    <circle cx="628" cy="50" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="628" y="54" fill="currentColor">1</text>
    <circle cx="348" cy="303" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="348" y="307" fill="currentColor">2</text>
    <circle cx="608" cy="288" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="608" y="292" fill="currentColor">3</text>
  </g>
</svg>
<figcaption>Tela <strong>Times</strong> com um time aberto, seus membros e a linha de adicionar membro.</figcaption>
</figure>

## Passo a passo

| # | Onde | Ação | Detalhe |
| --- | --- | --- | --- |
| **1** | Botão **Novo time** | Criar o time | **Nome** (ex.: `Time comercial`) + **Descrição** opcional → **Criar time** |
| **—** | A linha do time | **Abrir** o time | Clique no time na lista para ver e gerenciar os **membros** |
| **2** | **Usuário** + **Papel** | Selecionar a pessoa e o papel | Papel: `director`, `manager`, `seller`, … |
| **3** | Botão **Adicionar** | Incluir no time | A pessoa aparece na lista com o papel |

Repita o passo 2–3 para cada membro:

| Membro | Papel |
| --- | --- |
| Senna | `director` |
| Barrichello | `manager` |
| Massa | `seller` |

## Por que o dono e o gerente entram no time?

O plano só sabe pagar **três tipos de destinatário**:

| Destinatário | Quem recebe |
| --- | --- |
| **Vendedor** | o vendedor **daquela venda** (quem fechou) |
| **Corretora (casa)** | fica com a empresa |
| **Papel de time** | todos que têm aquele papel no time |

Para pagar **uma pessoa específica**, ela precisa de um **papel que só ela tem** —
o `director` é o "grupo de um" do dono (Senna); o `manager`, o da gerente
(Barrichello).

!!! warning "Pegadinha silenciosa"
    Se o plano tem uma linha para `director` e **ninguém** no time tem esse papel,
    aquele pedaço **distribui zero, sem erro**. Monte o time **antes** do plano.

!!! info "Remover membro congela no aceite"
    Tirar alguém do time só afeta **rateios futuros** — *"a composição do time é
    congelada no aceite"*. Apólices já aceitas não mudam.

!!! success "Checkpoint"
    O time mostra os 3 membros, com os 3 papéis preenchidos.

→ Próximo: [7 · Catálogo — operadoras e produtos](07-operadoras.md)
