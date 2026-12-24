# SS2 · Linux

Operação completa do agente no **Linux**: tornar o binário executável, as
permissões que importam (grupo `video`, X11 × Wayland), todas as flags e
comandos, como **parar**, como fazer ele **não rodar mais**, como **ver os logs**
e a diferença entre `app-ss2-agente-linux-debian-dev stop` e
`systemctl --user stop`.

Distribuições cobertas: **Ubuntu, Fedora, Arch e Linux Mint** (qualquer distro
com **systemd** e servidor **X11** — nativo ou **XWayland**).

!!! abstract "Os dois nomes"
    - **Executável:** `app-ss2-agente-linux-debian-dev` (ambiente **dev**) ou
      `app-ss2-agente-linux-debian-prd` (**prd**) — o binário que você baixa
      (dentro do `.tar.gz`) e roda.
    - **Serviço (unit do systemd):** `app-ss2-agente` — o nome da unit; o arquivo
      fica em `~/.config/systemd/user/app-ss2-agente.service` (o que
      `systemctl --user` enxerga).

    O display name é **“App SS2 Agente”**.

!!! note "Não é como o Windows"
    No Windows o agente é um **serviço** que roda como **LocalSystem** e exige
    terminal **Administrador**. No Linux ele é um **serviço de usuário do
    systemd**: roda **dentro da sua sessão gráfica**, com as **suas** permissões,
    e **não precisa de `sudo`** (`systemctl --user`, não `systemctl`). O usuário
    monitorado é **você mesmo** — não há conta de serviço separada. É o mesmo
    modelo do **[LaunchAgent do macOS](macos.md)**.

---

## Compatibilidade e versão

| Item | Valor |
| --- | --- |
| **Distros** | Ubuntu, Fedora, Arch, Linux Mint (com **systemd**) |
| **Sessão gráfica** | **X11** nativo ou **XWayland** (ver §3) |
| **Arquitetura** | **amd64** (x86-64) |
| **Versão do agente** | `L<nnnn>-<build>`, ex. **`L0001-3b3885e`** |

**A legenda da versão** identifica com precisão o binário em execução:

- prefixo **`L`** = build **Linux** (o Windows usa **`W`**, o macOS **`M`**);
- **`<nnnn>`** = número da versão do cliente Linux;
- **`<build>`** = o commit do build (git short sha).

Onde conferir: a **primeira linha** do `--foreground` imprime, por exemplo,
`app-ss2-agente L0001-3b3885e`; o **portal** mostra o mesmo valor na coluna de
versão do agente. Use-a para garantir que a máquina está rodando exatamente o
build esperado.

---

## 1. Privilégio: roda como SEU usuário (sem `sudo`)

O agente se instala como **serviço de usuário** — a unit vai para a **sua**
pasta `~/.config/systemd/user/`, e o systemd a executa no **seu login**, dentro
da **sua sessão gráfica**.

Isso é **obrigatório** no Linux: só dentro da sua sessão o agente enxerga o
display (`DISPLAY`/`XAUTHORITY`) e consegue capturar a tela, a janela em foco e a
inatividade. Um serviço de **sistema** (root) rodaria fora da sessão gráfica e
veria janela vazia, idle falso e tela preta — o mesmo problema da sessão 0 do
Windows e do `LaunchDaemon` root no macOS.

!!! tip "Nada de `sudo`"
    Se você digitou `sudo`, está errado. Todos os comandos deste guia rodam como
    **seu usuário normal**, com `systemctl --user`. `sudo` instalaria para o
    `root`, na sessão errada — e aí a captura não funciona.

!!! info "Rodar também no boot (sem login interativo)"
    Por padrão o agente acompanha a **sessão gráfica** (sobe no login, cai no
    logout) — que é o que queremos. Se o TI precisar que ele suba já no boot da
    máquina, pode habilitar *linger* para o usuário:
    `sudo loginctl enable-linger <usuário>` (opcional).

---

## 2. Primeira execução: extrair e tornar executável

O download vem como **`.tar.gz`**. Não há Gatekeeper/assinatura como no macOS —
basta extrair e dar o bit de execução:

```bash
cd ~/Downloads                                   # onde você baixou
tar -xzf app-ss2-agente-linux-debian.tar.gz
chmod +x ./app-ss2-agente-linux-debian-dev       # (-prd em produção)
./app-ss2-agente-linux-debian-dev                # auto-instala e inicia (§5)
```

!!! note "Webcam: grupo `video`"
    A captura de webcam (quando o perfil do site a habilita) abre `/dev/video0`
    via **V4L2**. Para isso o seu usuário precisa pertencer ao grupo **`video`**
    (na maioria das distros desktop já pertence). Se faltar:
    `sudo usermod -aG video $USER` e **relogar**. Sem isso, só a webcam falha (e
    fica logada) — o resto da coleta segue normal.

---

## 3. X11 × Wayland (a permissão que importa no Linux)

A coleta de **janela em foco**, **inatividade**, **enumeração de janelas** e
**clipboard**, além da **captura de tela**, usa o protocolo **X11**. Por isso o
que importa aqui é **em que tipo de sessão** a máquina está logada:

| Sessão | Captura de tela / título de janela | Recomendação |
| --- | --- | --- |
| **X11 / Xorg** (nativa) | **Funciona** | **Ideal** — padrão em muitos Ubuntu LTS/Mint e no login “Xorg” |
| **Wayland + XWayland** | Janelas X funcionam; janela **Wayland nativa** pode não expor título, e o screenshot pode vir **preto** (GNOME/KDE restringem) | Aceitável, com ressalvas |
| **Wayland puro** (sem XWayland) | Título/screenshot **não** disponíveis | O agente **degrada**: segue coletando CPU/memória/inatividade quando dá, sem derrubar |

!!! tip "Monitoramento confiável hoje: sessão X11"
    Para captura de tela e título de janela garantidos, logue a estação em
    **sessão X11/Xorg** (na tela de login, o ícone de engrenagem permite escolher
    “Xorg”). Suporte nativo a Wayland (portais de screenshot, idle e clipboard) é
    *hardening* futuro. Em Wayland puro o agente **não quebra** — apenas não
    reporta tela/título.

---

## 4. Onde conseguir o binário

Baixe pelo **portal (módulo de monitoramento → Baixar agente → Linux)**. O
pipeline publica o `.tar.gz` privado no S3 e o portal entrega um link
presignado de curta duração. O **ambiente (dev/prd) vem fixo no binário** — não
há o que configurar depois do download. O agente **não se auto-atualiza**: trocar
de versão é sempre `uninstall` → apagar o binário → baixar o novo → rodar (§9).

---

## 5. Modos de execução

Todos usam o **mesmo binário**. O que ele faz depende de **como** você o chama:

| Como você roda | O que acontece |
| --- | --- |
| **Sem argumento** e o serviço **ainda não existe** | Auto-instala a unit `app-ss2-agente` (**start no login**), **inicia** e sai. Sem `sudo`. Imprime a identidade (usuário, host, MAC, IP). |
| **Sem argumento** e o serviço **já existe** | Não faz nada: imprime que já está instalado e sai. Use os comandos da §6 ou `--foreground`. |
| **`--foreground`** | Roda a coleta **no próprio terminal** (primeiro plano), **sem instalar** nada. Mostra a identidade e os logs ao vivo. Encerra com **`Ctrl+C`**. É o modo de teste/depuração. |
| **Rodando sob o systemd** (após instalado) | Executa o loop de coleta em background, na **sua sessão gráfica**, a cada login. |

---

## 6. Comandos de serviço (palavra solta)

São **palavras soltas**, **sem `--`**, passadas ao próprio binário. Cada uma fala
com o **systemd do usuário** (`systemctl --user` por baixo).

| Comando | O que faz |
| --- | --- |
| `./app-ss2-agente-linux-debian-dev install` | **Registra** a unit (grava o `.service`, habilita start no login). **Não inicia agora.** |
| `./app-ss2-agente-linux-debian-dev start` | **Inicia** o serviço já instalado. |
| `./app-ss2-agente-linux-debian-dev stop` | **Para** o serviço em execução. |
| `./app-ss2-agente-linux-debian-dev restart` | **Para e reinicia** o serviço. |
| `./app-ss2-agente-linux-debian-dev uninstall` | **Para e remove** a unit do systemd. |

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
./app-ss2-agente-linux-debian-dev --foreground --url=http://localhost:8080
```

!!! info "Resumo: quando leva traço e quando não"
    - **Palavra solta** (systemd): `install`, `start`, `stop`, `restart`, `uninstall`.
    - **Com `--`** (comportamento): `--foreground`, `--url=`.

---

## 8. Parar o serviço

Parar é **temporário**: a unit continua instalada e **habilitada**, então ela
**volta no próximo login** (e tem `Restart=always`, então o systemd a **relança
se cair**). Para que ela **não volte**, veja a §9.

=== "Pelo agente"

    ```bash
    ./app-ss2-agente-linux-debian-dev stop
    ```
    Você **não precisa** saber o nome da unit: o binário já o conhece.

=== "Pelo systemctl"

    ```bash
    systemctl --user stop app-ss2-agente
    ```
    Comando nativo do systemd. Repare no **`--user`** (sem ele, procuraria uma
    unit de sistema que não existe).

!!! warning "`kill` não para — o `Restart=always` relança"
    Matar o processo (`kill`, `pkill app-ss2-agente`) **não adianta**: enquanto a
    unit está ativa, o systemd o **sobe de novo** na hora (`Restart=always`). Para
    parar de verdade é preciso **parar a unit** (`stop` /
    `systemctl --user stop`), não matar o processo.

---

## 9. Fazer ele **não rodar mais** (remover de vez)

Como a unit é **start no login** (habilitada) e com **auto-relançamento**
(`Restart=always`), só `stop` **não basta** — no próximo login ela sobe de novo.
Há dois caminhos:

### 9a. Desativar (sem remover)

Mantém o arquivo da unit, mas **desabilita** (não sobe no login) e para agora:

```bash
systemctl --user disable --now app-ss2-agente
```

Para religar depois:

```bash
systemctl --user enable --now app-ss2-agente
```

### 9b. Remover de vez (uninstall + apagar o binário)

```bash
./app-ss2-agente-linux-debian-dev stop        # para agora (recomendado)
./app-ss2-agente-linux-debian-dev uninstall   # para e remove a unit
rm ./app-ss2-agente-linux-debian-dev          # apaga o binário
```

!!! tip "Mensagens inofensivas ao parar/remover"
    - Se o `stop` reclamar que o serviço **não estava ativo**, **ignore**: só
      quer dizer que já estava parado. Siga para o `uninstall`.
    - Se `rm` não achar o arquivo porque você já o moveu, **ignore**.

### Trocar por uma versão nova

O agente **não se auto-atualiza**. A troca é sempre:

```
uninstall  →  apagar o binário  →  baixar o novo (portal)  →  extrair/chmod  →  rodar
```

Depois de extrair o novo (§2), duas formas equivalentes de subir:

```bash
./app-ss2-agente-linux-debian-dev install     # registra (start no login)
./app-ss2-agente-linux-debian-dev start       # inicia agora, sem esperar o login
```

Ou **rodar o binário novo sem argumento**: auto-instala, inicia e sai.

---

## 10. `app-ss2-agente-linux-debian-dev stop` **vs** `systemctl --user stop`

**Os dois param o mesmo serviço, pelo mesmo caminho** (o systemd do usuário) — a
diferença está em *quem dispara* e em *como cada um espera o fim*.

```
app-ss2-agente-linux-debian-dev stop ─┐
                                      ├─►  systemd (--user)  ─►  para "app-ss2-agente"
systemctl --user stop app-ss2-agente ─┘                        (cancela o contexto e drena)
```

| | `…-dev stop` | `systemctl --user stop app-ss2-agente` |
| --- | --- | --- |
| **Caminho** | Pede ao **systemd** para parar | Pede ao **systemd** para parar |
| **Precisa saber o nome da unit?** | **Não** — o binário já sabe que é `app-ss2-agente` | **Sim** — você digita `app-ss2-agente` |
| **Precisa do binário presente?** | **Sim** — você chama o próprio executável | **Não** — `systemctl` é do sistema; funciona mesmo se o binário sumiu/foi renomeado |
| **Espera terminar?** | **Sim** — aguarda o loop **drenar** e sair | Em geral espera a unit parar e retorna |
| **Precisa de `sudo`?** | Não | Não (é `--user`) |

**Regra de bolso:** no dia a dia use **`./app-ss2-agente-linux-debian-dev stop`**.
Use **`systemctl --user stop`** quando não tiver o binário à mão ou estiver em
script/automação. Lembre: **`kill` não para** (o `Restart=always` relança — §8).

---

## 11. Conferir o estado e **ver os logs**

| Quero… | Comando |
| --- | --- |
| Está rodando? (estado, PID, última saída) | `systemctl --user status app-ss2-agente` |
| Está habilitado (sobe no login)? | `systemctl --user is-enabled app-ss2-agente` |
| A unit existe? | `ls -l ~/.config/systemd/user/app-ss2-agente.service` |
| **Ver os logs ao vivo** | `journalctl --user -u app-ss2-agente -f` |
| Últimas 200 linhas de log | `journalctl --user -u app-ss2-agente -n 200 --no-pager` |
| Logs de hoje | `journalctl --user -u app-ss2-agente --since today --no-pager` |

!!! info "Onde ficam os logs"
    Diferente do Windows (Event Log) e do macOS (arquivos na home), no Linux o
    systemd captura a saída do agente e a manda para o **journal**. Você lê com
    **`journalctl --user -u app-ss2-agente`**. É aí que você investiga handshake
    negado, falha de permissão/display (X11/Wayland), erro de upload, webcam sem
    acesso a `/dev/video0`, etc.

    No `systemctl --user status app-ss2-agente`, a linha **`Active: active
    (running)`** com um **`Main PID`** indica que está rodando; `inactive (dead)`
    = parado; `could not be found` = não instalado.

---

## 12. Tabela-resumo

| Ação | Comando |
| --- | --- |
| Extrair e tornar executável | `tar -xzf app-ss2-agente-linux-debian.tar.gz && chmod +x ./app-ss2-agente-linux-debian-dev` |
| Instalar e iniciar (1ª vez) | rodar sem argumento, **ou** `install` + `start` |
| Só registrar (sem iniciar) | `./app-ss2-agente-linux-debian-dev install` |
| Iniciar | `./app-ss2-agente-linux-debian-dev start` |
| Parar (preferido) | `./app-ss2-agente-linux-debian-dev stop` |
| Parar (nativo / sem o binário) | `systemctl --user stop app-ss2-agente` |
| Reiniciar | `./app-ss2-agente-linux-debian-dev restart` |
| Desativar sem remover | `systemctl --user disable --now app-ss2-agente` |
| Remover de vez | `stop` → `uninstall` → `rm` o binário |
| Testar em primeiro plano | `./app-ss2-agente-linux-debian-dev --foreground` |
| Apontar p/ backend local | `./app-ss2-agente-linux-debian-dev --foreground --url=http://localhost:8080` |
| Ver estado | `systemctl --user status app-ss2-agente` |
| **Ver logs** | `journalctl --user -u app-ss2-agente -f` |
