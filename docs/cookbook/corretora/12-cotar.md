# 12 · Cotar — montar o risco

Cotar é descrever o **risco** e mandar o sistema multiplicar contra os produtos
ligados. O risco de saúde tem quatro partes: **quem é o proponente**, **quantas
vidas por faixa de idade**, a **acomodação** e se é **com coparticipação**.

!!! note "Zero redigitação de preço"
    Você não digita preço nenhum — o preço vem do catálogo. Aqui você só descreve
    **o cliente e as vidas**. O cálculo é **na hora**: ao clicar **Cotar**, o
    comparativo já aparece.

!!! info "Antes de cotar"
    A cotação precisa de um **cliente cadastrado** ([passo 11](11-cliente.md)) e de
    **produtos ligados** ([passo 10](10-produtos-oferecidos.md)) — só os ligados
    entram no comparativo.

## A tela — Nova cotação

**Onde:** menu → **Comissões** → **Multiplicador** → botão **Nova cotação**.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 392" role="img"
     aria-label="Formulário de nova cotação: proponente, vidas por faixa etária, acomodação e coparticipação"
     style="width:100%;height:auto;color:var(--md-default-fg-color);font-family:var(--md-text-font-family,system-ui,sans-serif)">
  <rect x="4" y="4" width="752" height="384" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="4" y1="38" x2="756" y2="38" stroke="currentColor" stroke-opacity="0.2"/>
  <circle cx="24" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="38" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/><circle cx="52" cy="21" r="4" fill="currentColor" fill-opacity="0.4"/>
  <rect x="80" y="11" width="280" height="20" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.25"/><text x="94" y="25" font-size="11" fill="currentColor" fill-opacity="0.55">webd.gestao.one</text>

  <text x="24" y="66" font-size="17" font-weight="700" fill="currentColor">Multiplicador</text>
  <rect x="612" y="52" width="128" height="30" rx="7" fill="currentColor" fill-opacity="0.14"/><text x="626" y="72" font-size="18" fill="currentColor" fill-opacity="0.7">+</text><text x="642" y="71" font-size="12" font-weight="600" fill="currentColor">Nova cotação</text>

  <!-- card do formulário -->
  <rect x="24" y="96" width="716" height="276" rx="9" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.18"/>

  <!-- proponente escolhido (chip) -->
  <text x="40" y="124" font-size="11" fill="currentColor" fill-opacity="0.6">Proponente (cliente)</text>
  <rect x="40" y="132" width="684" height="30" rx="7" fill="currentColor" fill-opacity="0.06"/>
  <text x="54" y="151" font-size="12.5" font-weight="600" fill="currentColor">MARIA OLIVEIRA COSTA</text>
  <text x="704" y="151" font-size="13" fill="currentColor" fill-opacity="0.5">✕</text>

  <!-- vidas por faixa -->
  <text x="40" y="186" font-size="11" fill="currentColor" fill-opacity="0.6">Vidas por faixa etária</text>
  <g font-size="9" fill="currentColor" fill-opacity="0.55">
    <text x="48" y="204">0-18</text><text x="186" y="204">19-23</text><text x="324" y="204">24-28</text><text x="462" y="204">29-33</text><text x="600" y="204">34-38</text>
  </g>
  <g>
    <rect x="40" y="208" width="120" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="52" y="226" font-size="12" fill="currentColor">1</text>
    <rect x="178" y="208" width="120" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="190" y="226" font-size="12" fill="currentColor">0</text>
    <rect x="316" y="208" width="120" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="328" y="226" font-size="12" fill="currentColor">2</text>
    <rect x="454" y="208" width="120" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="466" y="226" font-size="12" fill="currentColor">0</text>
    <rect x="592" y="208" width="120" height="26" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="604" y="226" font-size="12" fill="currentColor">0</text>
  </g>
  <text x="40" y="252" font-size="10" fill="currentColor" fill-opacity="0.55">3 vida(s) no risco — informe ao menos uma.  (faixas 39-43 … 59+ seguem abaixo)</text>

  <!-- acomodação + coparticipação -->
  <text x="40" y="286" font-size="11" fill="currentColor" fill-opacity="0.6">Acomodação</text>
  <rect x="40" y="292" width="330" height="28" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="54" y="311" font-size="12" fill="currentColor">Enfermaria</text><text x="352" y="311" font-size="10" fill="currentColor" fill-opacity="0.5">▾</text>
  <rect x="396" y="298" width="15" height="15" rx="3" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
  <text x="420" y="310" font-size="12" fill="currentColor">Com coparticipação</text>

  <!-- ações -->
  <rect x="566" y="330" width="84" height="30" rx="7" fill="none" stroke="currentColor" stroke-opacity="0.3"/><text x="608" y="350" font-size="12" fill="currentColor" fill-opacity="0.8" text-anchor="middle">Cancelar</text>
  <rect x="658" y="330" width="66" height="30" rx="7" fill="currentColor" fill-opacity="0.16"/><text x="691" y="350" font-size="12.5" font-weight="700" fill="currentColor" text-anchor="middle">Cotar</text>

  <g font-size="11" font-weight="700" text-anchor="middle">
    <circle cx="718" cy="147" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="718" y="151" fill="currentColor">1</text>
    <circle cx="732" cy="221" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="732" y="225" fill="currentColor">2</text>
    <circle cx="360" cy="306" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="360" y="310" fill="currentColor">3</text>
    <circle cx="691" cy="330" r="11" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="691" y="334" fill="currentColor">4</text>
  </g>
</svg>
<figcaption>Formulário de <strong>Nova cotação</strong>: proponente (1), vidas por faixa (2), acomodação e coparticipação (3), botão <strong>Cotar</strong> (4).</figcaption>
</figure>

## Passo a passo

| # | Onde | Ação | Detalhe |
| --- | --- | --- | --- |
| **1** | **Proponente (cliente)** | Escolher o cliente | Busque por **nome ou documento**. Não achou? **Cadastrar nova pessoa** cria na hora, sem sair da cotação |
| **2** | **Vidas por faixa etária** | Quantas pessoas em cada faixa | Dez faixas da ANS (`0-18` … `59+`). Digite a **quantidade** em cada uma. O total aparece embaixo — precisa de **ao menos uma** vida |
| **3** | **Acomodação** e **Com coparticipação** | Ajustar o plano | **Enfermaria** ou **Apartamento** (ou *Qualquer*); marque **coparticipação** se for o caso. Isso muda **qual linha** da tabela casa — e o preço |
| **4** | Botão **Cotar** | Calcular | Fica *Cotando…* por um instante e já abre o **comparativo**. A cotação também entra na lista |

!!! info "Por que faixa, acomodação e coparticipação importam"
    O preço de saúde é por **faixa etária**, e a tabela tem linhas diferentes por
    **acomodação** e por **coparticipação**. O Multiplicador casa a vida de cada
    faixa com a linha certa e **soma**: 2 vidas na faixa `34-38` em enfermaria =
    2 × o preço daquela linha. Mudar acomodação/coparticipação pode trocar o
    vencedor — por isso são parte do risco.

!!! warning "Proponente não encontrado"
    A busca só acha quem **já está cadastrado** no gestao.one. Use **Cadastrar nova
    pessoa** para incluir ali mesmo — a cotação guarda só o vínculo com a pessoa,
    nunca copia CPF/telefone (o dado pessoal fica no cadastro central).

!!! success "Checkpoint"
    A cotação foi criada e o **comparativo** apareceu com os produtos ligados.

→ Próximo: [13 · O comparativo — preços lado a lado](13-comparativo.md)
