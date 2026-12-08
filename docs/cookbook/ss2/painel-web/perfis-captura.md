# SS2 · Painel Web — Perfis de captura

!!! tip "É aqui que ficam as **configurações de tempo**"
    A cadência do agente — **a cada quanto tira um print**, **a cada quanto envia
    o lote**, **webcam** ligada ou não, e o limite de **ocioso vermelho** — é
    definida num **perfil de captura**. Você edita o perfil aqui e aplica a um
    [site ou a um device](dispositivos.md).

---

## O que é um perfil

Um conjunto de regras que o agente recebe no **handshake**:

| Campo | O que controla | Padrão |
| --- | --- | --- |
| **Print (s)** (`screenshot_interval_sec`) | Intervalo entre screenshots. | 300 (5 min) |
| **Lote (s)** (`batch_interval_sec`) | Intervalo de envio do lote de atividades. | 120 (2 min) |
| **Webcam** (`webcam_enabled`) | Tira também uma foto da webcam a cada ciclo. | desligado |
| **Ocioso vermelho (s)** (`idle_red_seconds`) | Acima desse tempo ocioso, a célula de [Atividades](atividades.md) fica vermelha. | *herda do site* |

---

## Criar / editar / remover

- Form no topo (**Novo / Editar**): Nome, Print (s), Lote (s), Ocioso vermelho
  (s) e checkbox **Webcam**.
- Tabela: **Nome · Cadência** ("print Ns · lote Ns") **· Webcam · Ocioso vermelho
  · Ações** (editar / remover).
- Remover pede confirmação.

!!! warning "Ao remover um perfil em uso"
    Sites/devices que usavam o perfil **voltam ao padrão até receberem outro**.
    Confira quem usa antes de apagar.

---

## Como o perfil chega ao agente (site × device)

1. O device pode ter um **perfil próprio** (override) — ver
   [Dispositivos](dispositivos.md).
2. Se o device **não** tiver, ele **herda o perfil do site**.
3. O perfil efetivo é resolvido no **handshake** e gravado na
   [sessão](sessoes.md) (coluna **Perfil**).

!!! note "Ocioso vermelho: herança"
    No device: **vazio = herda do site**. Em qualquer nível: **0 = desligado**
    (nunca pinta); **>0 = limite** em segundos. **O valor do device vence sobre o
    do site.**

!!! info "Perfil por site"
    O override por **device** é feito na tela de [Dispositivos](dispositivos.md).
    A associação de um perfil **ao site** existe no backend
    (`/ss2/sites/:siteId/config`); se não houver uma tela dedicada para isso no
    seu portal, a atribuição por site é feita pelo time da plataforma.

---

!!! quote "Sob o capô"
    `GET/POST /ss2/capture-profiles`, `PATCH /ss2/capture-profiles/:id`,
    `DELETE /ss2/capture-profiles/:id`.
