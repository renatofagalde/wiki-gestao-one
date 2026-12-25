# 5 · Atribuir perfil de acesso

Aceitar o convite torna a pessoa **membro** da corretora — mas ainda **sem telas**.
Quem decide o que cada um vê e faz é o **perfil de acesso**. Aqui você coloca a
pessoa no "grupo de permissão" certo, **por unidade**.

!!! note "Dois papéis diferentes — não confunda"
    - **Perfil de acesso** (`admin`, `gerente`, `vendedor`, …) = **o que a pessoa
      vê e faz** nas telas. É o desta página.
    - **Papel de time** (`director`, `manager`, `seller`) = **quanto ela ganha** no
      rateio. É o do [Passo 6](06-time.md).

## Pré-requisito

A pessoa precisa ter **aceitado o convite** (status **ativo** em
[Usuários](03-convidar.md)). Quem está só **convidado** ainda não pode receber
perfil.

## Os perfis são da plataforma

Os perfis de acesso são **definidos pela plataforma** e iguais para todas as
corretoras — você **não cria nem renomeia** perfis, apenas **atribui** pessoas a
eles. A lista completa, com **identificador** e **descrição**, está na própria tela
**Perfis de acesso**. Exemplos comuns:

| Perfil (exemplo) | Para quem | Enxerga, em geral |
| --- | --- | --- |
| `admin` | Dono / administrador | Tudo |
| `gerente` | Gerência | Comercial, planos, recebíveis |
| `financeiro` | Financeiro | Comissões, conta corrente |
| `vendedor` | Vendedor | Seus leads, propostas e recebíveis |

## A tela — Usuários do perfil

**Onde:** menu → **Acessos** → **Perfis de acesso** → abrir um perfil (ex.:
**Vendedor**) → aba **Usuários** (*Usuários do perfil*).

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 420" role="img"
     aria-label="Tela Usuários do perfil com seletor de unidade, busca e listas Com acesso e Sem acesso"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="412" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="280" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one</text>

  <line x1="190" y1="38" x2="190" y2="416" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="22" y="72" font-size="10.5" font-weight="700" fill="currentColor" fill-opacity="0.45">ACESSOS</text>
  <text x="32" y="98" font-size="12.5" fill="currentColor" fill-opacity="0.7">Usuários</text>
  <rect x="8" y="110" width="176" height="26" rx="6" fill="currentColor" fill-opacity="0.08"/><rect x="8" y="110" width="3" height="26" fill="currentColor" fill-opacity="0.55"/>
  <text x="32" y="128" font-size="12.5" font-weight="700" fill="currentColor">Perfis de acesso</text>
  <text x="32" y="154" font-size="12.5" fill="currentColor" fill-opacity="0.7">Unidades</text>

  <text x="210" y="62" font-size="11" fill="currentColor" fill-opacity="0.5">‹ Voltar aos perfis</text>
  <text x="210" y="88" font-size="17" font-weight="700" fill="currentColor">Usuários do perfil</text>
  <text x="210" y="108" font-size="11" fill="currentColor" fill-opacity="0.55">Quem tem o perfil Vendedor em Senna Racing Seguros.</text>

  <text x="210" y="136" font-size="11" fill="currentColor" fill-opacity="0.7">Unidade</text>
  <rect x="210" y="144" width="300" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="224" y="164" font-size="12.5" fill="currentColor" fill-opacity="0.9">BOX SENNA — SEN</text><path d="M494 156 l6 6 l6 -6" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
  <text x="210" y="190" font-size="10" fill="currentColor" fill-opacity="0.5">O acesso é concedido nesta unidade.</text>

  <rect x="210" y="200" width="528" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="224" y="220" font-size="12" fill="currentColor" fill-opacity="0.45">Nome ou e-mail</text>

  <text x="210" y="256" font-size="10.5" font-weight="700" fill="currentColor" fill-opacity="0.6">COM ACESSO (0)</text>
  <rect x="210" y="264" width="528" height="34" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.12" stroke-dasharray="4 4"/><text x="228" y="285" font-size="12" fill="currentColor" fill-opacity="0.45">Ninguém tem este perfil nesta unidade.</text>

  <text x="210" y="330" font-size="10.5" font-weight="700" fill="currentColor" fill-opacity="0.6">SEM ACESSO (1)</text>
  <rect x="210" y="338" width="528" height="40" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.18"/>
  <circle cx="232" cy="358" r="11" fill="none" stroke="currentColor" stroke-opacity="0.35"/><text x="232" y="362" font-size="11" font-weight="700" fill="currentColor" fill-opacity="0.7" text-anchor="middle">M</text>
  <text x="252" y="362" font-size="12.5" fill="currentColor">Massa · massa@f1.test</text>
  <rect x="636" y="345" width="90" height="26" rx="6" fill="currentColor" fill-opacity="0.14"/><text x="681" y="362" font-size="11.5" font-weight="600" fill="currentColor" text-anchor="middle">Dar acesso</text>

  <g font-size="11" font-weight="700" text-anchor="middle">
    <circle cx="210" cy="144" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="210" y="148" fill="currentColor">1</text>
    <circle cx="210" cy="330" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="210" y="334" fill="currentColor">2</text>
    <circle cx="636" cy="345" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="636" y="349" fill="currentColor">3</text>
  </g>
</svg>
<figcaption>Tela <strong>Usuários do perfil</strong> — seletor de unidade, busca e as listas <strong>Com acesso</strong> / <strong>Sem acesso</strong>.</figcaption>
</figure>

## Passo a passo

| # | Onde | Ação | Detalhe |
| --- | --- | --- | --- |
| **1** | Seletor **Unidade** | Escolher a unidade | O acesso é **por unidade** — a pessoa pode ter o perfil numa filial e não em outra |
| **2** | Lista **Sem acesso** | Localizar a pessoa | Use a **Busca** (nome ou e-mail) se a lista for grande |
| **3** | Botão **Dar acesso** | Dar o perfil à pessoa | Ela passa para **Com acesso** na hora |

Para **tirar** o acesso, use **Remover acesso** na lista "Com acesso" (confirma com
*"Remover o perfil de \<pessoa\>?"*).

!!! info "Por que o seletor de unidade importa"
    O vínculo é **por unidade**, não por empresa. Sem prestar atenção na unidade, dá
    para conceder acesso no **site errado** sem perceber. O padrão é a unidade ativa
    no topo.

## O resultado

- A pessoa passa a **ver o menu** correspondente ao perfil (um `vendedor`, por
  exemplo, vê Leads, Propostas e Seus recebíveis — e **não** vê planos nem conta
  corrente da corretora).
- O que ela pode fazer em cada tela (criar, editar, excluir) também vem do RBAC;
  botões sem permissão aparecem **desabilitados**.

!!! tip "Faça o combo certo por pessoa"
    No exemplo: **Barrichello** recebe o perfil **`gerente`**; **Massa**, o
    **`vendedor`**. Isso é **acesso** — o quanto cada um ganha vem depois, no
    [time](06-time.md).

!!! success "Checkpoint"
    Cada pessoa aparece em **Com acesso** no perfil certo, na unidade certa.

→ Próximo: [6 · Montar o time comercial](06-time.md)
