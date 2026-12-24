# Cookbook · SS2 · Agentes

Guia de **operação** do **agente SS2** — a ferramenta de monitoramento de
atividade do gestao.one, instalada nas máquinas corporativas (com consentimento
assinado).

Diferente dos outros cookbooks (que são de **uso do produto**), este é de
**instalação e operação do agente**: como rodar, com quais flags, como parar e
como remover — **separado por ambiente**.

!!! tip "Procurando o Painel Web?"
    Esta seção é sobre o **agente** (o que roda na máquina do colaborador). Para
    **ver e configurar** os dados coletados (perfis, capturas, alertas,
    dashboards…), veja **[Painel Web](painel-web/index.md)**.

!!! info "Um binário, vários modos"
    Tudo é feito com o **mesmo executável**. O **ambiente (dev/prd) é fixado no
    build** — o portal (módulo ss2) entrega o `.exe` certo. Não há tela de
    configuração: o agente se identifica por **MAC + usuário de rede** e o
    backend **autoriza**.

## Ambientes

| Sistema | Guia | Estado |
| --- | --- | --- |
| **[Windows](windows.md)** | Serviço do Windows (SCM) | **Disponível** |
| **[macOS](macos.md)** | LaunchAgent (launchd) | **Disponível** |
| **[Linux](linux.md)** | Serviço de usuário (systemd) | **Disponível** |
| **[Android (APK)](android.md)** | App gerenciado (Android Enterprise) | Fundação / MVP |

**Windows**, **macOS** e **[Linux](linux.md)** já têm agente completo (coletores
nativos + serviço). No Linux o agente roda como **serviço de usuário do systemd**
(Ubuntu/Fedora/Arch/Mint), com coleta via **X11** — ver o caveat de X11 × Wayland
no [guia de Linux](linux.md). O **[Android](android.md)** roda **só em device
corporativo gerenciado** e está na fase de fundação/MVP. Escolha o seu sistema na
tabela acima.

## O nome que importa

Ao longo de todo este guia aparecem dois nomes — não confunda:

| Nome | O que é |
| --- | --- |
| `app-ss2-agente.exe` | o **arquivo executável** (o que você baixa e roda) |
| `AppSS2Agente` | o **nome do serviço** registrado no Windows (o que `sc` e o `services.msc` enxergam) |
