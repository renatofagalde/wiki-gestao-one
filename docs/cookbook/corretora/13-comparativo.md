# 13 · O comparativo — preços lado a lado

Assim que você cota, o sistema mostra o **comparativo**: cada produto oferecido
com o **preço mensal** daquele risco e uma **situação**. A ordem já ajuda a
decidir — **os com preço vêm primeiro, do mais barato ao mais caro**; os sem preço
vão para o fim.

## A tela — Comparativo

**Onde:** aparece logo após **Cotar**, e também ao clicar numa cotação da lista.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 326" role="img"
     aria-label="Comparativo: tabela de produtos com operadora, produto, mensal, situação e botão Escolher"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="318" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="280" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one</text>

  <text x="24" y="64" font-size="15" font-weight="700" fill="currentColor">Comparativo — MARIA OLIVEIRA COSTA</text>
  <text x="24" y="82" font-size="10.5" fill="currentColor" fill-opacity="0.55">3 vida(s) · Enfermaria · sem coparticipação · 24/12/2026</text>
  <rect x="614" y="52" width="100" height="26" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="664" y="69" font-size="11" fill="currentColor" fill-opacity="0.8" text-anchor="middle">↻ Recalcular</text>
  <text x="730" y="69" font-size="14" fill="currentColor" fill-opacity="0.5">✕</text>

  <!-- cabeçalho tabela -->
  <line x1="24" y1="98" x2="736" y2="98" stroke="currentColor" stroke-opacity="0.2"/>
  <g font-size="10" font-weight="700" fill="currentColor" fill-opacity="0.5">
    <text x="30" y="116">OPERADORA</text><text x="210" y="116">PRODUTO</text>
    <text x="470" y="116" text-anchor="end">MENSAL</text><text x="500" y="116">SITUAÇÃO</text>
  </g>
  <line x1="24" y1="124" x2="736" y2="124" stroke="currentColor" stroke-opacity="0.12"/>

  <!-- linha 1: mais barato -->
  <g font-size="12">
    <text x="30" y="146" fill="currentColor" font-weight="600">SULAMÉRICA</text>
    <text x="210" y="146" fill="currentColor">Direto Nacional <tspan font-size="9" fill-opacity="0.5">v1</tspan></text>
    <text x="470" y="146" text-anchor="end" font-weight="700" fill="currentColor">R$ 1.712,14</text>
    <rect x="500" y="136" width="34" height="15" rx="4" fill="currentColor" fill-opacity="0.14"/><text x="507" y="147" font-size="9" fill="currentColor" fill-opacity="0.8">OK</text>
    <rect x="648" y="134" width="72" height="22" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="684" y="149" font-size="10.5" fill="currentColor" fill-opacity="0.85" text-anchor="middle">Escolher</text>
  </g>
  <line x1="24" y1="162" x2="736" y2="162" stroke="currentColor" stroke-opacity="0.1"/>

  <!-- linha 2 -->
  <g font-size="12">
    <text x="30" y="184" fill="currentColor" font-weight="600">HAPVIDA NOTREDAME</text>
    <text x="210" y="184" fill="currentColor">Advance 600 <tspan font-size="9" fill-opacity="0.5">v2</tspan></text>
    <text x="470" y="184" text-anchor="end" font-weight="700" fill="currentColor">R$ 1.980,00</text>
    <rect x="500" y="174" width="34" height="15" rx="4" fill="currentColor" fill-opacity="0.14"/><text x="507" y="185" font-size="9" fill="currentColor" fill-opacity="0.8">OK</text>
    <rect x="648" y="172" width="72" height="22" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="684" y="187" font-size="10.5" fill="currentColor" fill-opacity="0.85" text-anchor="middle">Escolher</text>
  </g>
  <line x1="24" y1="200" x2="736" y2="200" stroke="currentColor" stroke-opacity="0.1"/>

  <!-- linha 3: sem tabela -->
  <g font-size="12">
    <text x="30" y="222" fill="currentColor" font-weight="600">BRADESCO</text>
    <text x="210" y="222" fill="currentColor">Efetivo</text>
    <text x="470" y="222" text-anchor="end" fill="currentColor" fill-opacity="0.45">—</text>
    <rect x="500" y="212" width="66" height="15" rx="4" fill="currentColor" fill-opacity="0.08"/><text x="507" y="223" font-size="9" fill="currentColor" fill-opacity="0.6">SEM TABELA</text>
  </g>

  <g font-size="11" font-weight="700" text-anchor="middle">
    <circle cx="664" cy="65" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="664" y="69" fill="currentColor">3</text>
    <circle cx="451" cy="142" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="451" y="146" fill="currentColor">1</text>
    <circle cx="517" cy="221" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="517" y="225" fill="currentColor">2</text>
  </g>
</svg>
<figcaption>O <strong>comparativo</strong>: preço mensal por produto (1), a situação de cada um (2) e o botão <strong>Recalcular</strong> (3).</figcaption>
</figure>

## O que a tela mostra

| Coluna | O que é |
| --- | --- |
| **Operadora** / **Produto** | O plano. O `v1`/`v2` ao lado do produto é a **versão da tabela** de preço usada |
| **Mensal** | O **preço mensal** do risco inteiro (a soma de todas as vidas). Só aparece quando a situação é **OK** |
| **Situação** | **OK** (preço encontrado), **sem tabela** ou **sem faixa** — veja abaixo |

### As três situações

| Situação | Significa | O que fazer |
| --- | --- | --- |
| **OK** | Achou preço na tabela vigente | Comparar e, se for o caso, **Escolher** |
| **sem tabela** | O produto está **oferecido**, mas não há **tabela de preço vigente** na data | Falar com a gestao.one sobre a tabela, ou tirar o produto de [Produtos oferecidos](10-produtos-oferecidos.md) |
| **sem faixa** | Há tabela, mas **falta a linha** para alguma faixa de idade do risco | A tabela está incompleta para esse perfil — reportar; outras faixas podem ter sido cotadas |

## Passo a passo

| # | Onde | Ação | Detalhe |
| --- | --- | --- | --- |
| **1** | Coluna **Mensal** | Comparar os preços | A lista já vem **do mais barato ao mais caro**; os **sem preço** ficam por último |
| **2** | Coluna **Situação** | Entender cada produto | Um selo por linha. **Sem tabela**/**sem faixa** não é erro seu — é o catálogo |
| **3** | Botão **Recalcular** | Refazer contra o catálogo de hoje | Use quando a tabela de preço mudou e você quer o comparativo atualizado |

!!! info "Nenhum produto no comparativo?"
    Se a tabela aparece vazia com *"Habilite produtos do ramo para a corretora antes
    de cotar"*, volte a [Produtos oferecidos](10-produtos-oferecidos.md) e ligue ao
    menos um produto de saúde.

!!! success "Checkpoint"
    Você vê os planos lado a lado, com preço e situação, prontos para escolher o
    vencedor com o cliente.

→ Próximo: [14 · Fechar — escolher e marcar ganho ou perdido](14-fechar.md)
