# 2 · Sou dono — criar a corretora (onboarding)

Se você **é o dono**, o passo depois de criar a conta é **montar a empresa**. É o
onboarding: uma tela só, com a **razão social**, o **CNPJ** e os **produtos** que
você quer usar. Ao concluir, a empresa é provisionada e **você vira o
administrador**.

No exemplo, é o **Senna** criando a **Senna Racing Seguros** e escolhendo o produto
**Corretora**.

!!! note "Criar conta ≠ ter empresa"
    Criar a conta (passo 1) só cria **você**. A empresa é um vínculo que nasce aqui —
    por isso o onboarding é uma **opção no menu**, nunca algo forçado. Dá até para
    criar **outra** empresa depois pelo mesmo caminho. Quem foi convidado pula este
    passo e vai para [aceitar o convite](04-aceitar-convite.md).

## Pré-requisito

- Ter uma [conta criada](01-criar-conta.md) e estar logado.
- Ter o **CNPJ** da corretora em mãos (o dígito verificador é validado na tela).

## A tela — Criar sua empresa

**Onde:** menu → **Onboarding** (endereço `webd.gestao.one/onboarding`).

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 392" role="img"
     aria-label="Onboarding: razão social, CNPJ e seleção de produtos (Corretora, Monitoramento, WebFlow)"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="384" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="280" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one/onboarding</text>

  <text x="40" y="66" font-size="17" font-weight="700" fill="currentColor">Criar sua empresa</text>
  <text x="40" y="84" font-size="10.5" fill="currentColor" fill-opacity="0.55">Você será o administrador. Escolha os produtos que quer usar — pode mudar depois.</text>

  <rect x="40" y="98" width="680" height="268" rx="9" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.18"/>

  <text x="60" y="126" font-size="11" fill="currentColor" fill-opacity="0.7">Razão social</text>
  <rect x="60" y="134" width="640" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="74" y="154" font-size="12" fill="currentColor" fill-opacity="0.9">SENNA RACING SEGUROS</text>

  <text x="60" y="184" font-size="11" fill="currentColor" fill-opacity="0.7">CNPJ</text>
  <rect x="60" y="192" width="300" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="74" y="212" font-size="12" fill="currentColor" fill-opacity="0.9">11.222.333/0001-81</text>

  <text x="60" y="246" font-size="11" fill="currentColor" fill-opacity="0.7">Produtos</text>
  <!-- card Corretora (selecionado) -->
  <rect x="60" y="256" width="206" height="72" rx="8" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.5"/>
  <text x="74" y="278" font-size="12.5" font-weight="700" fill="currentColor">Corretora</text><text x="248" y="278" font-size="12" fill="currentColor">✓</text>
  <text x="74" y="296" font-size="9" fill="currentColor" fill-opacity="0.6">Comissões, conta corrente e</text><text x="74" y="309" font-size="9" fill="currentColor" fill-opacity="0.6">cadastro de pessoas.</text>
  <!-- card Monitoramento -->
  <rect x="278" y="256" width="206" height="72" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.25"/>
  <text x="292" y="278" font-size="12.5" font-weight="700" fill="currentColor" fill-opacity="0.8">Monitoramento (SS2)</text>
  <text x="292" y="296" font-size="9" fill="currentColor" fill-opacity="0.5">Produtividade das estações:</text><text x="292" y="309" font-size="9" fill="currentColor" fill-opacity="0.5">sessões, capturas, metas.</text>
  <!-- card WebFlow -->
  <rect x="496" y="256" width="204" height="72" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.25"/>
  <text x="510" y="278" font-size="12.5" font-weight="700" fill="currentColor" fill-opacity="0.8">WebFlow</text>
  <text x="510" y="296" font-size="9" fill="currentColor" fill-opacity="0.5">Fluxos de aprovação: grupos,</text><text x="510" y="309" font-size="9" fill="currentColor" fill-opacity="0.5">formulários e solicitações.</text>

  <text x="520" y="356" font-size="12" fill="currentColor" fill-opacity="0.55">Cancelar</text>
  <rect x="582" y="340" width="138" height="30" rx="7" fill="currentColor" fill-opacity="0.16"/><text x="651" y="360" font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">Criar minha Empresa</text>

  <g font-size="11" font-weight="700" text-anchor="middle">
    <circle cx="60" cy="134" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="60" y="138" fill="currentColor">1</text>
    <circle cx="60" cy="192" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="60" y="196" fill="currentColor">2</text>
    <circle cx="163" cy="292" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="163" y="296" fill="currentColor">3</text>
    <circle cx="651" cy="340" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="651" y="344" fill="currentColor">4</text>
  </g>
</svg>
<figcaption>Formulário <strong>Criar sua empresa</strong>: razão social (1), CNPJ (2), produtos (3) e <strong>Criar minha Empresa</strong> (4).</figcaption>
</figure>

## Passo a passo

| # | Campo | O que preencher | Regra |
| --- | --- | --- | --- |
| **1** | **Razão social** | `SENNA RACING SEGUROS` | Gravado em **maiúsculo** |
| **2** | **CNPJ** | `11.222.333/0001-81` | A máscara e o **dígito verificador** são validados na hora — CNPJ inválido bloqueia o botão |
| **3** | **Produtos** | Clique em **Corretora** | Cartões que ligam/desligam; escolha **ao menos um**. Pode mudar depois |
| **4** | Botão **Criar minha Empresa** | — | Fica habilitado só quando tudo é válido. Mostra *"Provisionando sua empresa…"* por alguns segundos |

!!! info "Quais produtos escolher"
    Para gerir comissões (o foco deste cookbook), ligue **Corretora**. Os outros são
    **Monitoramento (SS2)** (produtividade de estações) e **WebFlow** (fluxos de
    aprovação) — ligue se também for usá-los. A escolha não é definitiva: dá para
    ajustar depois.

## O resultado

- A empresa é provisionada com você como **dono/administrador**.
- Ela passa a aparecer no **seletor** no topo da tela, já selecionada.
- O menu de administração aparece conforme os produtos escolhidos (com **Corretora**:
  Acessos, Comissões, Conta corrente, Pessoas…).

!!! warning "CNPJ é validado de verdade"
    O dígito verificador é conferido na tela **e** no servidor. Digitar um CNPJ
    "quase certo" não passa — confira antes de insistir.

!!! success "Checkpoint"
    A **Senna Racing Seguros** aparece no seletor e você vê o menu de dono. Agora é
    hora de trazer a equipe.

→ Próximo: [3 · Convidar a equipe](03-convidar.md)
