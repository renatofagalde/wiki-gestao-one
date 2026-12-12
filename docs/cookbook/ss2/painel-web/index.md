# SS2 · Painel Web — Visão geral

O **Painel Web** é o módulo **Monitoramento** no console do gestao.one. É onde o
gestor **vê** o que os [agentes](../index.md) coletaram (atividades, programas,
capturas, eventos, alertas, produtividade) e **configura** a captura (perfis,
tempo, palavras-chave, dispositivos).

!!! info "Agente × Painel"
    - **[Agentes](../index.md)** — o que roda na máquina do colaborador e coleta.
    - **Painel Web** (aqui) — o que a corretora acessa para ver e configurar.

---

## O que vale para (quase) todas as telas

- **Barra de filtros** comum: **De / Até** (datas), **Site** (quando a tela é por
  site), **Colaborador**, e **Aplicar / Limpar**. A tela **abre já filtrada pelo
  dia de hoje** (sem precisar clicar); **Limpar** volta ao dia atual.
- **Escopo por tenant**: você só enxerga os **sites/empresas** aos quais tem
  acesso — o backend recorta por empresa/site do seu login, nunca pelo que o
  cliente manda.
- **Permissões**: cada item do menu só aparece conforme o **seu perfil** (o menu
  é montado a partir do catálogo de acesso). Por isso dois usuários podem ver
  menus diferentes.
- **Imagens por link temporário**: miniaturas e prints não têm URL fixa — são
  servidos por **presign de curta duração**, gerado na hora (ver
  [Capturas](capturas.md)).
- **Identificadores**: o que aparece na tela/URL é sempre o **UUID** do recurso,
  nunca o id interno de banco.

---

## Mapa do Painel

| Área | Para que serve |
| --- | --- |
| **[Dashboards](dashboards.md)** | Produtividade: painel do gestor, metas por site, horas trabalhadas, widget da Home. |
| **[Pulse](pulse.md)** | O que é a nota de produtividade (0–100), como é calculada e onde os programas são categorizados. |
| **[Dispositivos](dispositivos.md)** | Cadastrar/gerir as estações; baixar o agente; definir perfil por device. |
| **[Perfis de captura](perfis-captura.md)** | **Configurações de tempo**: a cada quanto tira print, envia lote, webcam on/off, ocioso vermelho. |
| **[Sessões](sessoes.md)** | Uma sessão por estação/dia: host, usuário, MAC, IPs, cliente, perfil, visto por último. |
| **[Atividades](atividades.md)** | Janelas em foco: tempo ativo/ocioso, CPU/memória. |
| **[Programas](programas.md)** | Top de programas por tempo em foco. |
| **[Capturas](capturas.md)** | Galeria de screenshots (e webcam) com lightbox. |
| **[Eventos](eventos.md)** | Dispositivos conectados e cópias de arquivo. |
| **[Palavras-chave](palavras-chave.md)** | Termos que, no título da janela, geram alerta. |
| **[Alertas](alertas.md)** | Alertas disparados pelas palavras-chave. |

---

## Conceitos que se repetem

- **Perfil de captura** — conjunto de regras do agente: intervalo de **print**,
  intervalo de **lote** (envio), **webcam** on/off e **ocioso vermelho**. Ver
  [Perfis de captura](perfis-captura.md).
- **Perfil por site × por device (fallback)** — o device pode ter um perfil
  próprio; se não tiver, **herda o do site**. O perfil efetivo é resolvido no
  **handshake** e gravado na [sessão](sessoes.md).
- **Pulse** — nota **0–100** (50 = neutro) que pondera o tempo ativo pela
  categoria dos programas. Base dos [dashboards](dashboards.md); detalhes em
  [Pulse](pulse.md).
- **Meta** — pulse mínimo por site; quem fica abaixo é destacado no painel.
- **Ocioso vermelho** (`idle_red_seconds`) — limite de ociosidade que pinta a
  célula de [Atividades](atividades.md); device vence sobre site.
