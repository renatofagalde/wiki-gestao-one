# SS2 · Painel Web — Atividades

As **janelas em foco** ao longo do período, com tempo de uso, ociosidade e
consumo de CPU/memória. É o detalhe fino do que estava na tela.

**Filtros:** De / Até / Colaborador.

**Colunas:** **# · Colaborador · Janela** (título da janela, ou o executável) **·
Programa** (exe) **· Início · Ativo · Ocioso · CPU · Memória**.

**Como ler:**

- **Ativo** = duração − ocioso (tempo realmente em uso).
- **Ocioso** fica **vermelho** quando passa do limite de *ocioso vermelho* do
  [perfil](perfis-captura.md) efetivo (device vence o site; **0/na vazio = nunca
  pinta**).
- **CPU / Memória** realçam quando altas (**≥70%** atenção, **≥90%** crítico).

A lista tem **rolagem infinita** (carrega mais conforme você desce, ou pelo botão
**Carregar mais**).

---

!!! quote "Sob o capô"
    `GET /ss2/activities` (paginação por cursor, 50 por página).
