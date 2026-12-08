# SS2 · Painel Web — Alertas

Os alertas disparados quando o **título de uma janela** casa com uma
**[palavra-chave](palavras-chave.md)** cadastrada pela corretora.

**Filtros:** De / Até / **Site** / Colaborador.

**Colunas:** **Severidade** (badge alta / média / baixa) **· Termo · Colaborador
· Janela** (título) **· Programa** (exe) **· Quando**.

Cada alerta guarda a **palavra-chave** que o disparou (termo + severidade), então
você rastreia do alerta de volta à regra.

!!! tip "Não aparece alerta?"
    Alertas só existem se houver **[palavras-chave](palavras-chave.md)**
    cadastradas **e** se algum título de janela tiver casado com elas no período
    filtrado. Sem palavra-chave, não há alerta.

---

!!! quote "Sob o capô"
    `GET /ss2/alerts`.
