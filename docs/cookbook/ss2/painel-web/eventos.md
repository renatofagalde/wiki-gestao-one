# SS2 · Painel Web — Eventos

Acontecimentos detectados nas estações — hoje, **dispositivos conectados** e
**cópias de arquivo**.

**Filtros:** De / Até / Colaborador.

**Colunas:** **Tipo · Colaborador · Detalhe · Quando**.

**Tipos:**

| Tipo | Significado |
| --- | --- |
| **Dispositivo conectado** (`device`) | Um dispositivo (ex.: pendrive/USB) foi conectado na estação. |
| **Cópia de arquivo** (`file_copy`) | Uma cópia de arquivo foi detectada. |

A lista tem **rolagem infinita** (**Carregar mais**).

!!! note "Eventos × Alertas"
    **Eventos** são fatos operacionais da máquina (USB, cópia). Já os
    **[Alertas](alertas.md)** são disparados por **palavras-chave** no título das
    janelas — são coisas diferentes.

---

!!! quote "Sob o capô"
    `GET /ss2/events` (paginação por cursor, 50 por página).
