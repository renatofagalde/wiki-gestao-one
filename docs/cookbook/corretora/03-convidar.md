# 3 · Convidar a equipe

Com a corretora criada, o primeiro passo é **colocar as pessoas dentro dela**. A
equipe precisa existir como **usuário da corretora** antes de qualquer coisa — sem
isso, ninguém entra num time nem recebe comissão.

No exemplo: o **Senna** convida **Barrichello** e **Massa**.

## Pré-requisitos

- Você é **dono/administrador** da corretora (perfil com permissão de convidar).
- A pessoa convidada **já tem conta** no sistema, com um e-mail conhecido.

!!! warning "Convidar só funciona para quem já tem conta"
    O convite é amarrado a uma **conta existente**. A resposta é sempre a mesma,
    tenha o e-mail conta ou não (anti-enumeração): *"Convite enviado. Se o e-mail
    estiver cadastrado, a pessoa recebe o acesso."* Peça para a pessoa
    [criar a conta](01-criar-conta.md) antes, e confirme o e-mail exato.

## A tela — Usuários

**Onde:** menu → **Acessos** → **Usuários** → botão **Convidar**.

!!! note "Aqui só se convida — perfil vem depois"
    O convite tem um **único campo: o e-mail**. Não se escolhe perfil nem papel
    aqui. O acesso (o que a pessoa enxerga) é dado no [Passo 5](05-perfil-acesso.md),
    por perfil e por unidade — depois que ela aceitar.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 400" role="img"
     aria-label="Tela Usuários com o formulário de convite aberto e a lista de usuários"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="392" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="280" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one</text>

  <line x1="190" y1="38" x2="190" y2="396" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="22" y="72" font-size="10.5" font-weight="700" fill="currentColor" fill-opacity="0.45">ACESSOS</text>
  <rect x="8" y="82" width="176" height="26" rx="6" fill="currentColor" fill-opacity="0.08"/><rect x="8" y="82" width="3" height="26" fill="currentColor" fill-opacity="0.55"/>
  <text x="32" y="100" font-size="12.5" font-weight="700" fill="currentColor">Usuários</text>
  <text x="32" y="126" font-size="12.5" fill="currentColor" fill-opacity="0.7">Perfis de acesso</text>
  <text x="32" y="152" font-size="12.5" fill="currentColor" fill-opacity="0.7">Unidades</text>

  <text x="210" y="66" font-size="17" font-weight="700" fill="currentColor">Usuários</text>
  <rect x="624" y="52" width="114" height="30" rx="7" fill="currentColor" fill-opacity="0.14"/><text x="681" y="71" font-size="12.5" font-weight="600" fill="currentColor" text-anchor="middle">✉ Convidar</text>

  <!-- painel convite -->
  <rect x="210" y="92" width="528" height="118" rx="9" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="228" y="118" font-size="11" fill="currentColor" fill-opacity="0.7">E-mail do convidado</text>
  <rect x="228" y="126" width="492" height="32" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="242" y="147" font-size="12.5" fill="currentColor" fill-opacity="0.9">barrichello@f1.test</text>
  <rect x="228" y="168" width="140" height="30" rx="7" fill="currentColor" fill-opacity="0.14"/><text x="298" y="188" font-size="12" font-weight="600" fill="currentColor" text-anchor="middle">Enviar convite</text>
  <rect x="380" y="168" width="78" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="419" y="188" font-size="12" fill="currentColor" fill-opacity="0.65" text-anchor="middle">Fechar</text>

  <!-- lista usuários -->
  <line x1="210" y1="230" x2="738" y2="230" stroke="currentColor" stroke-opacity="0.2"/>
  <g font-size="10" font-weight="700" fill="currentColor" fill-opacity="0.5"><text x="216" y="248">USUÁRIO</text><text x="430" y="248">E-MAIL</text><text x="732" y="248" text-anchor="end">STATUS</text></g>
  <text x="216" y="276" font-size="12" fill="currentColor">Barrichello</text><text x="430" y="276" font-size="12" fill="currentColor" fill-opacity="0.7">barrichello@f1.test</text>
  <rect x="676" y="266" width="56" height="15" rx="4" fill="currentColor" fill-opacity="0.14"/><text x="704" y="277" font-size="9" fill="currentColor" fill-opacity="0.8" text-anchor="middle">ATIVO</text>

  <text x="210" y="320" font-size="11" font-weight="700" fill="currentColor" fill-opacity="0.6">Convidados sem conta</text>
  <text x="210" y="342" font-size="11" fill="currentColor" fill-opacity="0.5">massa@f1.test · convidado em 10/01 · aguardando conta</text>

  <g font-size="11" font-weight="700" text-anchor="middle">
    <circle cx="624" cy="52" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="624" y="56" fill="currentColor">1</text>
    <circle cx="710" cy="141" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="710" y="145" fill="currentColor">2</text>
    <circle cx="298" cy="168" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="298" y="172" fill="currentColor">3</text>
  </g>
</svg>
<figcaption>Tela <strong>Usuários</strong> com o formulário de convite, a lista de usuários e a seção <strong>Convidados sem conta</strong>.</figcaption>
</figure>

## Passo a passo

| # | Onde clicar | O que preencher | Regra |
| --- | --- | --- | --- |
| **1** | Botão **Convidar** (topo direito) | — | Abre o formulário |
| **2** | Campo **E-mail do convidado** | E-mail **exato** da conta. Ex.: `barrichello@f1.test` | Precisa ter `@` e domínio válido |
| **3** | Botão **Enviar convite** | — | Fica **desabilitado** até o e-mail ser válido. Depois, **Fechar** |

Repita para cada pessoa (**Barrichello** e **Massa**).

## O resultado

- Quem **tem conta** passa a aparecer na lista de **Usuários**, com o **Status** da
  pessoa (ex.: **ativo**).
- Quem **ainda não tem conta** cai na seção **Convidados sem conta** — o convite
  fica guardado e vira acesso assim que a pessoa criar a conta com aquele e-mail.

!!! danger "O erro nº 1 — e-mail com typo"
    Convidar um e-mail **sem conta não retorna erro** na tela (é anti-enumeração) —
    ele só vai parar em **Convidados sem conta**. Se a pessoa diz que o convite "não
    apareceu", quase sempre é a grafia — inclusive **pontos** (`joao.silva@` ≠
    `joaosilva@` para o sistema). Confirme o endereço e reenvie.

!!! success "Checkpoint"
    Barrichello e Massa aparecem em **Usuários** (ou em **Convidados sem conta**, até
    criarem a conta). Antes de montar o time, confirme que eles **aceitaram** — os
    próximos passos dependem disso.

→ Próximo: [4 · Aceitar o convite](04-aceitar-convite.md)
