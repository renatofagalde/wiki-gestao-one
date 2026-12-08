# SS2 · Painel Web — Palavras-chave

Os **termos** que, ao aparecerem no **título de uma janela**, geram um
[alerta](alertas.md). É a configuração que alimenta a tela de Alertas.

**Cadastrar:** form com **Termo**, **Rótulo** e **Severidade** (**Baixa / Média /
Alta**), botão **Adicionar**.

**Lista:** **Termo · Rótulo · Severidade · Ações** (remover, com confirmação —
*"deixa de gerar alertas a partir de agora"*).

!!! note "Severidade"
    `low` / `medium` / `high` (padrão **média**). A severidade da palavra-chave é
    a que aparece no alerta gerado.

!!! tip "Vale daqui pra frente"
    Adicionar ou remover um termo afeta **alertas futuros**; não reprocessa o
    histórico já coletado.

---

!!! quote "Sob o capô"
    `GET/POST /ss2/alert-keywords`, `DELETE /ss2/alert-keywords/:id`.
