# SS2 · Android (APK)

Agente SS2 para **Android**. Diferente dos agentes de desktop (Windows/macOS),
que são um serviço que você instala e controla na máquina, o agente Android roda
**somente em dispositivo corporativo gerenciado** e é distribuído como **app
gerenciado** — não é um `.apk` que o usuário instala por conta própria.

!!! warning "Estado: fundação / MVP em evolução"
    As decisões (ADRs) e o contrato de integração estão fechados; o coletor está
    em construção. Esta página descreve o **modelo de operação** e o que o agente
    **faz e não faz** — confirme a disponibilidade da build antes de um rollout
    amplo. Os agentes **Windows** e **macOS** são os maduros hoje.

---

## 1. Onde ele roda (e onde não roda)

| Cenário | Coleta? |
| --- | --- |
| **Dispositivo corporativo gerenciado** (Android Enterprise *fully managed*, via Google Workspace `likwi.com.br`) | **Sim** |
| **Celular pessoal** (BYOD, sem enrollment gerenciado) | **Não** — o agente não coleta |

O aparelho precisa estar **inscrito (enrollment)** no Android Enterprise como
*fully managed*. Nesse modelo o app entra como **aplicativo gerenciado** (via
Android Management API), empurrado pela política — **não** por download/sideload
manual.

---

## 2. O que coleta — e o que **nunca** coleta

Princípio: **minimização** — só o mínimo que entrega valor de produtividade/tempo,
espelhando o que o backend já modela para o desktop.

**Coletado:**

| Sinal | O que é |
| --- | --- |
| App em foco / tempo por app | Nome do pacote + rótulo do app (via `UsageStatsManager`) — **não** o conteúdo. |
| Sessões de uso / tempo ativo | Início/fim e duração de tela ligada / app em primeiro plano. |
| Eventos de dispositivo | Boot, tela on/off, enrollment, bateria — metadados operacionais. |
| Inventário de apps gerenciados | Lista de apps gerenciados, para catálogo/classificação. |
| Identidade do device/colaborador | Via enrollment, sempre por **UUID** na borda. |

**NÃO coletado** (inegociável): galeria/mídia pessoal, fotos, mensagens,
contatos, chamadas, keystrokes, conteúdo de apps, microfone, câmera, localização
fina contínua.

!!! info "Screenshots no Android: fora do MVP, por design"
    No Android **não há captura de tela silenciosa** (nem para *device owner*): a
    única via é `MediaProjection`, que **exige consentimento** e mostra um
    indicador visível de transmissão enquanto ativa. Por isso **não há**
    screenshot no agente Android no MVP; se um dia entrar, será **só** por
    `MediaProjection`, com consentimento e indicador — nunca "por baixo dos
    panos". Isso difere do agente desktop (outro modelo de SO).

!!! note "Transparência obrigatória (LGPD + política do Play)"
    O agente exibe **aviso informado** e **notificação persistente** de
    monitoramento. É o que torna o produto defensável — e é parte do princípio,
    não um detalhe.

---

## 3. Identidade e cadastro (antes de coletar)

O backend não tem login de agente: a identificação é por **dois headers** por
requisição, casados **exatamente** contra a tabela `device`. No Android, como não
há "MAC + usuário de rede" nativos, o mapeamento é:

| Campo do protocolo | O que o agente Android usa |
| --- | --- |
| identificador do device (`X-Agent-Mac`) | um **UUID** de 32 caracteres, **MAIÚSCULO**, gerado no 1º boot e guardado em storage protegido (Keystore). |
| usuário (`X-Agent-User`) | o **e-mail da conta Google Workspace gerenciada** do colaborador (`…@likwi.com.br`). |

**Cadastro (uma vez, pelo admin, antes de o agente falar):** registre o device no
**Painel Web → Dispositivos** (ou via `POST /ss2/devices`) informando site,
usuário (o e-mail), o identificador (UUID), um nome amigável e o **perfil de
captura**. Sem esse cadastro o agente toma **403 (não cadastrado)**.

> O **tenant** (empresa/site) vem do cadastro validado, nunca do corpo da
> requisição; e o que cruza a borda é sempre **UUID**, nunca id de banco.

---

## 4. Distribuição da APK

O pipeline publica a APK privada no S3 e o portal entrega o download presignado
(a mesma origem dos binários desktop, na variante `os=android`). Em produção, o
caminho recomendado **não** é instalar a APK na mão: é **publicá-la como app
gerenciado** na política do Android Enterprise, para que os devices inscritos a
recebam automaticamente.

---

## 5. Diferenças vs. agentes desktop

| | Desktop (Windows/macOS) | Android |
| --- | --- | --- |
| Instalação | Serviço no SO, instalado/controlado na máquina | App **gerenciado**, empurrado pela política do Enterprise |
| Identidade | MAC da NIC + usuário de rede do SO | UUID (gerado) + e-mail Workspace |
| Screenshots | Sim (todos os monitores) + webcam | **Não** (ver §2) |
| Onde roda | Máquina corporativa | **Só** device gerenciado |
| Controle local (`stop`/`uninstall`) | Sim (ver [Windows](windows.md) / [macOS](macos.md)) | Não — ciclo de vida é pela política do Enterprise |

---

!!! abstract "Resumo"
    O agente Android é para **frota corporativa gerenciada**, coleta só sinais de
    **uso/tempo de apps** (sem conteúdo pessoal e **sem** screenshot), identifica
    o device por **UUID + e-mail Workspace** (cadastrado antes no portal), e é
    distribuído como **app gerenciado** via Android Enterprise.
