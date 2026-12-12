# SS2 · Painel Web — Pulse (produtividade)

O **Pulse** é a nota que resume a **produtividade** de um colaborador no período.
É o que os [Dashboards](dashboards.md) mostram (painel do gestor, widget da Home)
e a base das [metas por site](dashboards.md#metas-por-site).

---

## O que é

Uma nota de **0 a 100**, onde **50 é neutro**. O Pulse **não** mede *quanto*
tempo a pessoa ficou na máquina — mede a **qualidade** do tempo ativo, pesando-o
pela **categoria do programa** em foco.

- **Acima de 50** — o tempo ativo foi predominantemente em programa produtivo.
- **50** — equilíbrio, ou **sem atividade medida** no período.
- **Abaixo de 50** — predominou programa improdutivo.

!!! tip "Cores por faixa"
    **≥70** ótimo · **≥50** ok · **≥30** atenção · **<30** ruim.

---

## Como é calculado

Cada programa tem um **peso de produtividade de −2 a +2**, definido pela sua
categoria. O Pulse soma o **tempo ativo ponderado** por esse peso e converte num
score de 0 a 100:

!!! quote "Fórmula"
    `pulse = 50 + 25 × (tempo_ativo_ponderado ÷ tempo_ativo)`

    O peso médio por tempo ativo vai de **−2 a +2** — daí o **×25**, que abre 50
    pontos para cada lado — e o resultado é travado entre **0 e 100**. Sem tempo
    ativo → **50**. A mesma fórmula vale para o Pulse do **dia** e do **período**.

Só entra no cálculo o tempo **ativo** (abaixo do limite de ocioso; ver
[Atividades](atividades.md)). Tempo ocioso não conta.

---

## Onde os programas são configurados

O peso de cada programa vem de um **catálogo de produtividade** que associa o
**executável** (ex.: `chrome.exe`, `excel.exe`) a uma **categoria** e a um
**peso de −2 a +2**:

| Peso | Sentido | Exemplos típicos |
| --- | --- | --- |
| **+2** | Muito produtivo | ferramentas centrais do trabalho |
| **+1** | Produtivo | Office (Word/Excel), e-mail, comunicação (Teams) |
| **0** | Neutro | navegador; **todo programa fora do catálogo** |
| **−1** | Distração | mensageiro pessoal, streaming de música |
| **−2** | Muito improdutivo | jogos |

!!! info "Quem controla o catálogo"
    - Há **padrões globais** curados pela equipe **gestao.one** — um ponto de
      partida que já classifica os programas mais comuns.
    - Um **programa que não está no catálogo conta como neutro (peso 0)**: não
      ajuda nem prejudica o Pulse.
    - Cada corretora pode ter **ajustes próprios** (reclassificar um programa
      para o seu contexto), que têm prioridade sobre o padrão global. Hoje esse
      ajuste é aplicado pela **equipe gestao.one** — **não há tela de edição no
      painel**.

!!! note "Por que um programa pode não pontuar"
    Se um colaborador passa o dia num sistema interno que o catálogo ainda não
    conhece, esse tempo entra como **neutro** e o Pulse fica perto de 50. É sinal
    de que vale pedir para **categorizar aquele programa**.
