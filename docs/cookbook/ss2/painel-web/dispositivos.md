# SS2 · Painel Web — Dispositivos

Cadastro e gestão das **estações monitoradas**. Regra de ouro: **o agente só
envia dados de um dispositivo cadastrado aqui** — um MAC desconhecido é barrado
(e vira registro em [Não cadastrados](staff.md)).

---

## Baixar o agente

Botão **Baixar agente** com as opções **Windows**, **macOS** e **Android
(.apk)** — ele destaca o sistema detectado pelo navegador. O download é por **link
temporário** (presign), gerado a cada clique. Há um bloco de ajuda de instalação
por SO; os guias completos ficam em **[Agentes](../index.md)**.

---

## Cadastrar um dispositivo

Formulário:

| Campo | O que é |
| --- | --- |
| **Unidade (site)** | O site ao qual o device pertence (dentro do seu tenant). |
| **Usuário de rede** | O login do SO do colaborador (no Android, o e-mail Workspace). |
| **MAC** | Identificador do device. **No Windows/macOS é o MAC da placa; no Android é um UUID gerado.** |
| **Rótulo** | Nome amigável para você identificar a estação. |
| **Perfil de captura** | *Herdar do site (padrão)* ou um [perfil](perfis-captura.md) específico. Mostra um resumo (print/lote/webcam) do perfil escolhido. |

!!! warning "O MAC precisa bater exatamente"
    O agente se identifica por **MAC + usuário de rede**, com **match exato**. O
    portal grava o MAC em **maiúsculas**; se o valor não bater, o agente toma
    **403**. Cadastre o mesmo par que o agente envia.

---

## Lista e ações

Tabela: **Dispositivo · Status (Ativo/Inativo) · MAC · Usuário · Unidade ·
Ações**.

| Ação | Efeito |
| --- | --- |
| **Desativar** | **Pausa** a coleta do device — **reversível** (Ativar de volta). |
| **Ativar** | Religa um device desativado. |
| **Remover** | **Apaga o cadastro em definitivo.** O histórico já coletado é **mantido**. |
| **Trocar perfil** | Define/limpa o override de [perfil de captura](perfis-captura.md) do device (vazio = herda do site). |

!!! info "MAC é único — conflitos"
    - MAC **desta empresa**, **inativo** → o portal oferece **reativar**.
    - MAC **desta empresa**, **ativo** → *"já cadastrado e ativo"*.
    - MAC de **outra empresa** → *"já está em uso"* (sem expor dados da outra
      empresa).

---

!!! quote "Sob o capô"
    `GET/POST /ss2/devices`, `PATCH /ss2/devices/:id` (ativar/desativar e/ou
    trocar perfil), `DELETE /ss2/devices/:id`, `GET /ss2/capture-profiles` (combo).
