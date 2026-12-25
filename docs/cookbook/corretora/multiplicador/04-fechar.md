# 4 · Fechar — escolher e marcar ganho ou perdido

Depois de comparar, você **escolhe um produto** e registra o **desfecho** da
cotação: **ganho** (o cliente fechou) ou **perdido** (não fechou). Esse fechamento
é o que liga a cotação ao resto do sistema — e é de onde sai o **PDF da proposta**.

!!! note "Um desfecho por cotação"
    Cada cotação tem **um** fechamento ativo. Você pode trocar o produto escolhido
    enquanto estiver **pendente**; ao marcar **ganho** ou **perdido**, o desfecho
    fica registrado.

## A tela — Fechamento

**Onde:** no comparativo, clique **Escolher** numa linha **OK**. Aparece o painel
**Escolhido** logo abaixo da tabela.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 236" role="img"
     aria-label="Painel de fechamento: produto escolhido, botão de PDF, motivo e botões marcar ganho/perdido"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="228" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="280" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one</text>

  <!-- painel escolhido -->
  <rect x="24" y="56" width="712" height="156" rx="9" fill="currentColor" fill-opacity="0.05" stroke="currentColor" stroke-opacity="0.18"/>

  <text x="40" y="86" font-size="12.5" fill="currentColor"><tspan font-weight="700">Escolhido:</tspan> SULAMÉRICA · Direto Nacional · <tspan font-weight="700">R$ 1.712,14</tspan>/mês</text>
  <rect x="470" y="74" width="70" height="16" rx="4" fill="currentColor" fill-opacity="0.12"/><text x="478" y="86" font-size="9" fill="currentColor" fill-opacity="0.7">PENDENTE</text>
  <rect x="566" y="70" width="156" height="26" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="644" y="87" font-size="11" fill="currentColor" fill-opacity="0.85" text-anchor="middle">⊙ Baixar proposta (PDF)</text>

  <line x1="40" y1="108" x2="720" y2="108" stroke="currentColor" stroke-opacity="0.1"/>

  <!-- motivo -->
  <text x="40" y="130" font-size="11" fill="currentColor" fill-opacity="0.6">Motivo (opcional)</text>
  <rect x="40" y="138" width="680" height="28" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="54" y="157" font-size="11.5" fill="currentColor" fill-opacity="0.4">Por que ganhou ou perdeu…</text>

  <!-- ações -->
  <rect x="520" y="176" width="118" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="579" y="196" font-size="12" fill="currentColor" fill-opacity="0.8" text-anchor="middle">Marcar perdido</text>
  <rect x="646" y="176" width="74" height="30" rx="7" fill="currentColor" fill-opacity="0.16"/><text x="683" y="196" font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">Marcar ganho</text>

  <g font-size="11" font-weight="700" text-anchor="middle">
    <circle cx="505" cy="82" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="505" y="86" fill="currentColor">1</text>
    <circle cx="683" cy="153" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="683" y="157" fill="currentColor">3</text>
    <circle cx="683" cy="176" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="683" y="180" fill="currentColor">2</text>
  </g>
</svg>
<figcaption>Painel de <strong>fechamento</strong>: o produto escolhido e sua situação (1), <strong>Marcar ganho/perdido</strong> (2) e <strong>Baixar proposta (PDF)</strong> (3).</figcaption>
</figure>

## Passo a passo

| # | Onde | Ação | Detalhe |
| --- | --- | --- | --- |
| **1** | Botão **Escolher** (no comparativo) | Eleger o produto | O painel **Escolhido** aparece com o produto e o preço, situação **pendente**. Trocou de ideia? **Escolher** em outra linha substitui |
| **2** | **Marcar ganho** / **Marcar perdido** | Registrar o desfecho | Opcionalmente escreva o **Motivo**. **Ganho** = cliente fechou; **Perdido** = não fechou. O selo muda para **ganho**/**perdido** |
| **3** | **Baixar proposta (PDF)** | Gerar o documento | Monta a proposta do produto escolhido e abre o **PDF** numa nova aba (arquivo assinado como gestao.one). Serve para enviar ao cliente |

!!! tip "O PDF é a proposta para o cliente"
    O **Baixar proposta (PDF)** gera um documento com a operadora, o produto, o preço
    e o proponente — pronto para mandar a quem está decidindo. Pode gerar antes
    mesmo de marcar ganho/perdido, como proposta formal.

!!! info "Perdido também é informação"
    Marcar **perdido** (com o motivo) registra a oportunidade que não fechou — útil
    para entender preço, concorrência e o que o cliente procurava. Não suma com a
    cotação: o perdido conta história.

!!! success "Checkpoint"
    A cotação tem um desfecho. Se foi **ganho**, o próximo passo leva a venda para o
    funil de comissão.

→ Próximo: [5 · Ganho → venda — gerar o lead e a proposta](05-gerar-lead.md)
