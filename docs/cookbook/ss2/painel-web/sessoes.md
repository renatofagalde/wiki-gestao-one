# SS2 · Painel Web — Sessões

Uma **sessão por estação, por dia**. É o "quem está (ou esteve) rodando o agente
hoje", com os dados técnicos da máquina e o quê foi usado na coleta.

**Filtros:** De / Até / Colaborador.

**Colunas:**

| Coluna | O que é |
| --- | --- |
| **Colaborador** | Nome do colaborador vinculado. |
| **Computador** | Hostname da máquina. |
| **Usuário** | `user_rede` — o **login real do SO** na sessão (≠ nome de exibição do colaborador). |
| **MAC** | MAC do device. |
| **IP interno** | IP da máquina na rede local. |
| **IP externo** | IP de saída (obtido pelo backend na requisição). |
| **Perfil** | O [perfil de captura](perfis-captura.md) **resolvido** para essa sessão (override do device → fallback do site). |
| **Cliente** | Versão do agente (`agent_version`, ex.: `W0004-<sha>`). |
| **Visto** | `last_seen_utc` — último sinal recebido; indica se a estação ainda está ativa. |

!!! note "Perfil vazio em sessões antigas"
    Sessões criadas antes do recurso de perfil resolvido podem aparecer **sem
    perfil** — é esperado.

!!! tip "Confirmar qual build está rodando"
    A coluna **Cliente** mostra `W<seq>-<git sha>` — útil para checar se a máquina
    já está na versão nova do agente (ver [agente Windows](../windows.md)).

---

!!! quote "Sob o capô"
    `GET /ss2/sessions`.
