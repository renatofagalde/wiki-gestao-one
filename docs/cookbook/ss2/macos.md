# SS2 · macOS

Operação completa do agente no **macOS**: liberar o binário no **Gatekeeper**,
conceder as permissões **TCC**, todas as flags e comandos, como **parar**, como
fazer ele **não rodar mais**, e a diferença entre `app-ss2-agente-macos-dev stop`
e `launchctl unload`.

!!! abstract "Os dois nomes"
    - **Executável:** `app-ss2-agente-macos-dev` (ambiente **dev**) ou
      `app-ss2-agente-macos-prd` (**prd**) — o binário **universal**
      (Apple Silicon + Intel) que você baixa e roda.
    - **LaunchAgent:** `AppSS2Agente` — o rótulo (*label*) registrado no
      **launchd**; o arquivo de configuração fica em
      `~/Library/LaunchAgents/AppSS2Agente.plist` (o que `launchctl` enxerga).

    O display name é **“App SS2 Agente”**.

!!! note "Não é como o Windows"
    No Windows o agente é um **serviço** que roda como **LocalSystem** e exige
    terminal **Administrador**. No macOS ele é um **LaunchAgent por-usuário**:
    roda **dentro da sua sessão gráfica**, com as **suas** permissões, e **não
    precisa de `sudo`**. O usuário monitorado é **você mesmo** — não há conta de
    serviço separada.

---

## Compatibilidade e versão

| Item | Valor |
| --- | --- |
| **macOS mínimo** | **11 Big Sur** ou mais novo (testado do Big Sur às versões atuais) |
| **Arquitetura** | binário **universal** — Apple Silicon (arm64) **e** Intel (amd64) |
| **Versão do agente** | `M<nnn>-<build>`, ex. **`M001-72a90c5`** |

**A legenda da versão** identifica com precisão o binário em execução:

- prefixo **`M`** = build **macOS** (o agente Windows usa **`W`**);
- **`<nnn>`** = número da versão do cliente macOS;
- **`<build>`** = o commit do build (git short sha).

Onde conferir: a **primeira linha** do `--foreground` imprime, por exemplo,
`app-ss2-agente M001-72a90c5`; o **portal** mostra o mesmo valor na coluna de
versão do agente. Use-a para garantir que a máquina está rodando exatamente o
build esperado.

---

## 1. Privilégio: roda como SEU usuário (sem `sudo`)

O agente se instala como **LaunchAgent por-usuário** — o `.plist` vai para a
**sua** pasta `~/Library/LaunchAgents`, e o launchd o executa no **seu login**,
dentro da **sessão gráfica (Aqua)**.

Isso é **obrigatório** no macOS: só dentro da sua sessão o agente consegue
capturar a tela e a janela em foco e receber as permissões **TCC** (§3). Um
`LaunchDaemon` root não enxergaria a sessão Aqua nem ganharia essas permissões.

!!! tip "Nada de `sudo`"
    Se você digitou `sudo`, está errado. Todos os comandos deste guia rodam como
    **seu usuário normal**. `sudo` instalaria para o usuário `root`, na sessão
    errada — e aí a captura de tela não funciona.

---

## 2. Primeira execução: liberar o Gatekeeper

Ao baixar o binário pelo navegador/portal, o macOS marca o arquivo com o atributo
de **quarentena** (`com.apple.quarantine`) e o **Gatekeeper** bloqueia na
primeira abertura:

> **“app-ss2-agente-macos-dev” cannot be opened because the developer cannot be
> verified.**

Isso é **esperado**: o binário ainda sai **não assinado/notarizado** (code
signing + notarização são *hardening* pendente). Não é erro de download. Libere
de **uma** destas formas:

=== "Terminal — `xattr` (mais direto)"

    Remove a quarentena e garante o bit de execução:
    ```bash
    cd ~/Downloads                              # onde você descompactou
    xattr -dr com.apple.quarantine ./app-ss2-agente-macos-dev
    chmod +x ./app-ss2-agente-macos-dev
    ```
    Depois é só rodar (§5). Este é o jeito recomendado para um binário de linha
    de comando.

=== "Ajustes do Sistema — “Abrir Assim Mesmo”"

    1. Tente rodar uma vez (`./app-ss2-agente-macos-dev`) — aparece o bloqueio.
    2. **Ajustes do Sistema › Privacidade e Segurança**.
    3. Role até **Segurança** — há a mensagem *“app-ss2-agente-macos-dev foi
       bloqueado…”* com o botão **Abrir Assim Mesmo**.
    4. Clique, autentique, e confirme **Abrir** no novo alerta.

=== "Finder — botão direito › Abrir"

    No Finder, **Control-clique** (ou botão direito) no binário → **Abrir** →
    confirme **Abrir** no alerta. Isso cria uma exceção só para aquele arquivo.

!!! note "Por que isso some com assinatura/notarização"
    Com um binário **assinado (Developer ID) + notarizado**, o Gatekeeper deixa
    abrir sem este passo. Enquanto a assinatura não entra no pipeline, cada
    download novo precisa ser liberado de novo. Ver `docs/MACOS.md`.

---

## 3. Permissões TCC (consentimento do usuário)

Diferente do Windows, o macOS **exige consentimento explícito**, em
**Ajustes do Sistema › Privacidade e Segurança**. Nenhuma pode ser concedida
silenciosamente — você aprova na primeira vez.

| Permissão | Para quê | Sem ela |
| --- | --- | --- |
| **Gravação de Tela** (Screen Recording) | screenshots dos monitores; título da janela | screenshot preto; título vazio |
| **Acessibilidade** (Accessibility) | detalhes de janelas de outros apps (reforço do título) | título *best-effort*, pode faltar |
| **Câmera** (Camera) | captura da webcam **quando o perfil do site a habilita** | captura falha (apenas logada); sem foto |

!!! warning "Binário não assinado reseta a autorização"
    Binários **assinados + notarizados** mantêm a autorização TCC estável entre
    atualizações. Como hoje o binário é **não assinado**, a autorização pode ser
    **resetada a cada versão nova** — e você precisa reautorizar. Ver §9 (trocar
    de versão) e `docs/MACOS.md`.

---

## 4. Onde conseguir o binário

Baixe pelo **portal (módulo ss2)**. O pipeline publica o binário **universal**
privado no S3 e o portal entrega um link presignado. O **ambiente (dev/prd) vem
fixo no binário** — não há o que configurar depois do download. O agente **não se
auto-atualiza**: trocar de versão é sempre `uninstall` → apagar o binário →
baixar o novo → liberar o Gatekeeper → rodar (ver §9).

---

## 5. Modos de execução

Todos usam o **mesmo binário**. O que ele faz depende de **como** você o chama:

| Como você roda | O que acontece |
| --- | --- |
| **Sem argumento** e o LaunchAgent **ainda não existe** | Auto-instala como `AppSS2Agente` (**start no login**), **inicia** e sai. Sem `sudo`. Imprime a identidade (usuário, host, MAC, IP) e lembra de autorizar o TCC. |
| **Sem argumento** e o LaunchAgent **já existe** | Não faz nada: imprime `LaunchAgent "AppSS2Agente" já instalado` e sai. Use os comandos da §6 ou `--foreground`. |
| **`--foreground`** | Roda a coleta **no próprio terminal** (primeiro plano), **sem instalar** nada. Mostra a identidade e os logs ao vivo. Encerra com **`Ctrl+C`**. É o modo de teste/depuração. |
| **Rodando sob o launchd** (após instalado) | Executa o loop de coleta em background, na **sua sessão gráfica**, a cada login. |

---

## 6. Comandos de serviço (palavra solta)

São **palavras soltas**, **sem `--`**, passadas ao próprio binário. Cada uma fala
com o **launchd**.

| Comando | O que faz |
| --- | --- |
| `./app-ss2-agente-macos-dev install` | **Registra** o LaunchAgent (grava o `.plist`, start no login). **Não inicia agora.** |
| `./app-ss2-agente-macos-dev start` | **Inicia** o LaunchAgent já instalado (`launchctl load`). |
| `./app-ss2-agente-macos-dev stop` | **Para** o LaunchAgent (`launchctl unload`). |
| `./app-ss2-agente-macos-dev restart` | **Para e reinicia** o LaunchAgent. |
| `./app-ss2-agente-macos-dev uninstall` | **Para e remove** o `.plist` do LaunchAgent. |

!!! danger "`uninstall` ≠ `--uninstall`"
    O traço quebra tudo. **`uninstall`** funciona; **`--uninstall`** **não** —
    ele cai no modo “sem argumento” e **não remove nada** (se já instalado, só
    imprime “já instalado” e sai). Apenas **`--foreground`** e **`--url=`** levam
    traços. Os comandos de serviço são sempre **palavra solta**.

---

## 7. Flags (levam `--`)

| Flag | O que faz |
| --- | --- |
| `--foreground` | Roda a coleta **em primeiro plano**, sem instalar. Encerra com `Ctrl+C`. Modo de teste/depuração. |
| `--url=<base>` | **Sobrescreve** a URL do backend embutida no build. Só para teste local; combina com `--foreground`. Ex.: `--url=http://localhost:8080`. |

Exemplo de teste local apontando para um backend na própria máquina:

```bash
./app-ss2-agente-macos-dev --foreground --url=http://localhost:8080
```

!!! info "Resumo: quando leva traço e quando não"
    - **Palavra solta** (launchd): `install`, `start`, `stop`, `restart`, `uninstall`.
    - **Com `--`** (comportamento): `--foreground`, `--url=`.

---

## 8. Parar o LaunchAgent

Parar é **temporário**: o `.plist` continua instalado e, por ter **RunAtLoad**,
ele **volta no próximo login** (e tem **KeepAlive**, então o launchd o **relança
se cair**). Para que ele **não volte**, veja a §9.

=== "Pelo agente"

    ```bash
    ./app-ss2-agente-macos-dev stop
    ```
    Você **não precisa** saber o caminho do `.plist`: o binário já o conhece.

=== "Pelo launchctl"

    ```bash
    launchctl unload ~/Library/LaunchAgents/AppSS2Agente.plist
    ```
    Comando nativo do macOS. Exige o **caminho do `.plist`**.

!!! warning "`kill` não para — o KeepAlive relança"
    Matar o processo (`kill`, `killall app-ss2-agente-macos-dev`) **não adianta**:
    enquanto o LaunchAgent está carregado, o **KeepAlive** faz o launchd
    **subir de novo** na hora. Para parar de verdade é preciso **descarregar**
    (`stop` / `launchctl unload`), não matar o processo.

---

## 9. Fazer ele **não rodar mais** (remover de vez)

Como o LaunchAgent é **start no login** (RunAtLoad) e com **auto-relançamento**
(KeepAlive), só `stop` **não basta** — no próximo login ele sobe de novo. Há dois
caminhos:

### 9a. Desativar (sem remover)

Mantém o `.plist`, mas marca o agente como **desabilitado** (não sobe nem agora
nem no login). A flag **`-w`** grava essa escolha:

```bash
launchctl unload -w ~/Library/LaunchAgents/AppSS2Agente.plist
```

Para religar depois:

```bash
launchctl load -w ~/Library/LaunchAgents/AppSS2Agente.plist
```

### 9b. Remover de vez (uninstall + apagar o binário)

```bash
./app-ss2-agente-macos-dev stop        # para agora (recomendado)
./app-ss2-agente-macos-dev uninstall   # descarrega e apaga o .plist
rm ./app-ss2-agente-macos-dev          # apaga o binário
```

!!! tip "Mensagens inofensivas ao parar/remover"
    - Se o `stop`/`unload` reclamar que o agente **não estava carregado**,
      **ignore**: só quer dizer que já estava parado. Siga para o `uninstall`.
    - Se `rm` não achar o arquivo porque você já o moveu, **ignore**.

!!! note "Sobras opcionais"
    O `uninstall` remove o `.plist`, mas os **logs** ficam na sua home
    (`~/AppSS2Agente.out.log` e `~/AppSS2Agente.err.log`, ver §11). Apague-os se
    quiser: `rm ~/AppSS2Agente.*.log`.

### Trocar por uma versão nova

O agente **não se auto-atualiza**. A troca é sempre:

```
uninstall  →  apagar o binário  →  baixar o novo (portal)  →  liberar Gatekeeper  →  rodar
```

Depois de baixar e liberar o novo (§2), duas formas equivalentes de subir:

```bash
./app-ss2-agente-macos-dev install     # registra (start no login)
./app-ss2-agente-macos-dev start       # inicia agora, sem esperar o login
```

Ou **rodar o binário novo sem argumento**: auto-instala, inicia e sai.

---

## 10. `app-ss2-agente-macos-dev stop` **vs** `launchctl unload`

**Os dois param o mesmo LaunchAgent, pelo mesmo caminho** (o launchd) — a
diferença está em *quem dispara* e em *como cada um espera o fim*.

```
app-ss2-agente-macos-dev stop ─┐
                               ├─►  launchd  ─►  descarrega "App SS2 Agente"
launchctl unload <plist> ──────┘                 (cancela o contexto e drena)
```

| | `app-ss2-agente-macos-dev stop` | `launchctl unload <plist>` |
| --- | --- | --- |
| **Caminho** | Pede ao **launchd** para descarregar | Pede ao **launchd** para descarregar |
| **Precisa saber o caminho do `.plist`?** | **Não** — o binário já sabe que é `AppSS2Agente` | **Sim** — você digita `~/Library/LaunchAgents/AppSS2Agente.plist` |
| **Precisa do binário presente?** | **Sim** — você chama o próprio executável | **Não** — `launchctl` é do macOS; funciona mesmo se o binário sumiu/foi renomeado |
| **Espera terminar?** | **Sim** — aguarda o loop **drenar** e sair | Em geral retorna rápido; o launchd descarrega assíncrono |
| **Precisa de `sudo`?** | Não | Não |

**Regra de bolso:** no dia a dia use **`./app-ss2-agente-macos-dev stop`**. Use
**`launchctl unload`** quando não tiver o binário à mão ou estiver em
script/automação. Lembre: **`kill` não para** (o KeepAlive relança — §8).

!!! info "launchctl moderno (bootstrap/bootout)"
    Em macOS recentes você também pode usar a sintaxe por domínio:
    ```bash
    launchctl bootout  gui/$(id -u)/AppSS2Agente   # equivale a unload
    launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/AppSS2Agente.plist  # equivale a load
    ```
    O agente usa `load`/`unload` internamente; as duas sintaxes funcionam.

---

## 11. Conferir o estado

| Quero… | Comando |
| --- | --- |
| Está carregado? (mostra o PID se rodando) | `launchctl list AppSS2Agente` |
| Detalhe completo (macOS recente) | `launchctl print gui/$(id -u)/AppSS2Agente` |
| O `.plist` existe? | `ls -l ~/Library/LaunchAgents/AppSS2Agente.plist` |
| Ver os logs ao vivo | `tail -f ~/AppSS2Agente.err.log` |

No `launchctl list AppSS2Agente`, a linha **`"PID" = …`** indica que está
**rodando**; sem PID, está carregado mas parado; “Could not find service” = não
instalado.

!!! info "Onde ficam os logs"
    Diferente do Windows (Event Log), o launchd redireciona a saída do agente
    para **arquivos na sua home**:

    - `~/AppSS2Agente.err.log` — erros e eventos (o agente escreve por `stderr`).
    - `~/AppSS2Agente.out.log` — saída padrão.

    É aí que você investiga handshake negado, falha de permissão TCC, erro de
    upload, etc.

---

## 12. Tabela-resumo

| Ação | Comando |
| --- | --- |
| Liberar o Gatekeeper | `xattr -dr com.apple.quarantine ./app-ss2-agente-macos-dev` |
| Instalar e iniciar (1ª vez) | rodar sem argumento, **ou** `install` + `start` |
| Só registrar (sem iniciar) | `./app-ss2-agente-macos-dev install` |
| Iniciar | `./app-ss2-agente-macos-dev start` |
| Parar (preferido) | `./app-ss2-agente-macos-dev stop` |
| Parar (nativo / sem o binário) | `launchctl unload ~/Library/LaunchAgents/AppSS2Agente.plist` |
| Reiniciar | `./app-ss2-agente-macos-dev restart` |
| Desativar sem remover | `launchctl unload -w ~/Library/LaunchAgents/AppSS2Agente.plist` |
| Remover de vez | `stop` → `uninstall` → `rm` o binário |
| Testar em primeiro plano | `./app-ss2-agente-macos-dev --foreground` |
| Apontar p/ backend local | `./app-ss2-agente-macos-dev --foreground --url=http://localhost:8080` |
| Ver estado | `launchctl list AppSS2Agente` |
| Ver logs | `tail -f ~/AppSS2Agente.err.log` |
