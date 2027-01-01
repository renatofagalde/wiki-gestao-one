# SS2 · Linux

Operação completa do agente no **Linux (Debian/systemd)**. Diferente do Windows,
o agente Linux é um **serviço de USUÁRIO do systemd** (`systemctl --user`): roda
**sem `sudo`**, dentro da sua sessão gráfica. Aqui estão todos os comandos e
flags, como **parar**, como fazer ele **não rodar mais**, e a diferença entre
`app-ss2-agente-linux-debian-prd stop` e `systemctl --user stop app-ss2-agente`.

!!! abstract "Os dois nomes"
    - **Executável:** `app-ss2-agente-linux-debian-<env>` (ex.: `...-prd`) — o
      arquivo que você baixa e roda (sem `.exe`; precisa de `chmod +x`). O
      ambiente (dev/prd) vem **fixo no binário**.
    - **Serviço:** `app-ss2-agente` — a unit de **usuário** do systemd (o que
      `systemctl --user` e o `journalctl --user -u` enxergam). O arquivo fica em
      `~/.config/systemd/user/app-ss2-agente.service`.

!!! success "Sem `sudo`: é serviço de USUÁRIO"
    Instalar, iniciar, parar e remover usam `systemctl --user` — **não** precisam
    de root. A unit vive em `~/.config/systemd/user/` e roda na **sua** sessão.
    Isso é de propósito: um serviço de sistema (root) roda **fora** da sessão
    gráfica e **não enxerga o display** — janela em foco viria vazia, inatividade
    falsa e screenshot preto. Rodando por-usuário, o agente já fica **dentro** da
    sessão, com `DISPLAY`/`XAUTHORITY` corretos.

!!! warning "Coloque o binário num caminho FIXO antes de instalar"
    Ao instalar, o systemd grava o **caminho absoluto** do executável no
    `ExecStart` da unit. Se você mover/renomear o binário depois, o serviço
    quebra no próximo start. Escolha um lugar estável **antes** do `install` —
    ex.: `~/.local/bin/app-ss2-agente-linux-debian-prd` — e opere sempre de lá.

---

## 1. Onde conseguir o binário

Baixe pelo **portal (módulo de monitoramento → Baixar agente → Linux)**. O
pipeline publica um `.tar.gz` privado no S3 e o portal entrega um link
presignado curto. O **ambiente (dev/prd) vem fixo no binário** — não há o que
configurar depois do download. O agente **não se auto-atualiza**: trocar de
versão é parar → desregistrar → baixar o novo → rodar o novo (§7c).

Depois de baixar, extraia, dê permissão de execução e mova para o caminho fixo:

```bash
tar -xzf app-ss2-agente-linux-debian.tar.gz && chmod +x app-ss2-agente-linux-debian-prd && mkdir -p ~/.local/bin && mv app-ss2-agente-linux-debian-prd ~/.local/bin/
```

---

## 2. Modos de execução

Todos usam o **mesmo binário**. O que ele faz depende de **como** você o chama:

| Como você roda | O que acontece |
| --- | --- |
| **Sem argumento** e o serviço **ainda não existe** | Auto-instala a unit de usuário `app-ss2-agente` (`enable`/start no login), **inicia** e sai. Nada mais a configurar. |
| **Sem argumento** e o serviço **já existe** | Não faz nada: imprime que já está instalado e sai. Use os comandos da §3 ou `--foreground`. |
| **`--foreground`** | Roda a coleta **no próprio terminal**, **sem instalar serviço**. Mostra a identidade (usuário, host, MAC, IP) e os logs ao vivo. Encerra com **`Ctrl+C`**. É o modo de teste/depuração. |
| **Rodando como serviço** (pelo systemd, após instalado) | Executa o loop de coleta em background, na **sua sessão de usuário**. Logs no journal do usuário. |

!!! note "No Linux não há o modelo de ‘worker’ do Windows"
    No Windows o serviço roda na sessão 0 e lança um *worker* na sessão do
    usuário. No **Linux o serviço já roda na sua sessão** (serviço de usuário),
    então enxerga a tela direto — um único processo, sem supervisor/worker.

---

## 3. Comandos de serviço (palavra solta, sem `sudo`)

São **palavras soltas**, **sem `--`**, passadas ao próprio executável. Cada uma
fala com o seu systemd de usuário (**sem `sudo`**).

| Comando | O que faz |
| --- | --- |
| `app-ss2-agente-linux-debian-prd install` | **Registra** a unit de usuário (`enable`, start no login). **Não inicia agora.** |
| `app-ss2-agente-linux-debian-prd start` | **Inicia** o serviço já instalado. |
| `app-ss2-agente-linux-debian-prd stop` | **Para** o serviço em execução. |
| `app-ss2-agente-linux-debian-prd restart` | **Para e reinicia** o serviço. |
| `app-ss2-agente-linux-debian-prd uninstall` | **Remove** (desregistra) a unit do systemd de usuário. |

!!! danger "`uninstall` ≠ `--uninstall`"
    O traço quebra tudo. **`uninstall`** funciona; **`--uninstall`** **não** —
    ele cai no modo “sem argumento”. Apenas **`--foreground`**, **`--url=`** e
    **`--webcam-shot`** levam traços. Os comandos de serviço são sempre **palavra
    solta**.

---

## 4. Flags (levam `--`)

| Flag | O que faz |
| --- | --- |
| `--foreground` | Roda a coleta **em primeiro plano**, sem instalar serviço. Encerra com `Ctrl+C`. Modo de teste/depuração. |
| `--url=<base>` | **Sobrescreve** a URL do backend embutida no build. Só para teste local; combina com `--foreground`. Ex.: `--url=http://localhost:8080`. |
| `--webcam-shot` | **Interno:** captura 1 frame da webcam e escreve o JPEG em stdout. O runner lança este modo como processo filho isolado — você não chama à mão. |

Exemplo de teste local apontando para um backend na própria máquina:

```bash
app-ss2-agente-linux-debian-prd --foreground --url=http://localhost:8080
```

---

## 5. X11 vs Wayland (caveat operacional importante)

A coleta de **janela em foco**, **inatividade**, **enumeração de janelas** e
**clipboard**, e a **captura de tela**, usam **X11**. Por isso:

- Sessões **X11/Xorg** nativas: tudo funciona (recomendado no corporativo).
- Sessões **Wayland com XWayland**: janelas X funcionam, mas uma janela Wayland
  nativa pode não expor título, e o screenshot por X11 pode vir **preto**
  dependendo do compositor (GNOME/KDE Wayland restringem captura a portais).
- **Wayland puro** sem XWayland: a conexão X falha e o agente **degrada com
  elegância** — segue coletando CPU/memória/inatividade e apenas não reporta
  título/screenshot (sem travar nem poluir o log).

!!! tip "Recomendação"
    Para monitoramento confiável hoje, logue a estação em **sessão X11/Xorg**
    (na tela de login, engrenagem → “Xorg”/“X11”). Suporte nativo a Wayland é
    hardening futuro.

---

## 6. Parar o serviço

Parar é **temporário**: o serviço continua **instalado** e, por ser `enable` e
com `Restart=always`, **volta no próximo login** ou após falha. Para que ele
**não volte**, veja a §7.

=== "Pelo agente"

    ```bash
    app-ss2-agente-linux-debian-prd stop
    ```
    Você **não precisa** saber o nome do serviço: o binário já o conhece.

=== "Pelo systemd"

    ```bash
    systemctl --user stop app-ss2-agente
    ```
    Comando nativo do systemd de usuário. Funciona mesmo se o binário foi
    movido/apagado.

---

## 7. Fazer ele **não rodar mais** (remover de vez)

Como o serviço é `enable` (start no login, auto-restart em falha), só `stop`
**não basta** — no próximo login ele sobe de novo. Dois caminhos:

### 7a. Desativar (sem remover)

```bash
systemctl --user disable --now app-ss2-agente
```

`--now` para o serviço agora e remove o start no login. Para religar depois:
`systemctl --user enable --now app-ss2-agente`.

### 7b. Remover de vez (uninstall)

```bash
app-ss2-agente-linux-debian-prd stop && app-ss2-agente-linux-debian-prd uninstall
```

O `uninstall` remove a unit de `~/.config/systemd/user/`. Se quiser apagar também
o binário:

```bash
rm ~/.local/bin/app-ss2-agente-linux-debian-prd
```

### 7c. Atualizar para uma nova versão

O agente **não se auto-atualiza**. Pare, desregistre, troque o binário e suba o
novo:

```bash
app-ss2-agente-linux-debian-prd uninstall && rm ~/.local/bin/app-ss2-agente-linux-debian-prd
```

Baixe o novo pelo portal, extraia, `chmod +x`, mova para `~/.local/bin/` e rode
sem argumento (auto-instala e inicia). Ele imprime a identidade e a **versão do
binário** (prefixo `L`, ex.: `L0004-b48a016`) — compare com o esperado para
confirmar que o build novo está rodando. A mesma string aparece no portal, no
`agent_version` da sessão.

---

## 8. Conferir o estado

| Quero… | Comando |
| --- | --- |
| Estado do serviço | `systemctl --user status app-ss2-agente` |
| Está ativo agora? | `systemctl --user is-active app-ss2-agente` |
| Sobe no login? | `systemctl --user is-enabled app-ss2-agente` |
| Ver a unit gerada | `cat ~/.config/systemd/user/app-ss2-agente.service` |

!!! info "Rodar no boot sem login (opcional)"
    Por padrão o serviço de usuário acompanha a **sessão gráfica** (que é o que
    queremos — é onde a coleta enxerga a tela). Se o admin quiser que ele suba no
    boot mesmo sem login interativo, habilite linger (única ação que pede admin):
    `sudo loginctl enable-linger <usuário>`.

!!! info "Onde ficam os problemas: journald (não há arquivo de log)"
    O agente é uma ferramenta corporativa e **não grava `.log` em disco**. Como
    serviço, escreve no **stderr**, capturado pelo **journal do usuário**. Para
    investigar, use o `journalctl --user` (§9), não procure um `.log` na pasta.

---

## 9. Debug / investigação (prints não aparecem)

Use quando **nenhuma foto** aparece no portal. O fluxo é: o agente tira o print,
pede a URL de upload (`POST /ss2/upload-urls`), faz o **PUT** direto no S3 e só
então confirma (`POST /ss2/screenshots/confirm`). Se o PUT falha, nada chega ao
bucket e nenhuma foto aparece — sessões e atividades seguem normais (vão para a
API, não para o S3).

### 9a. Ler o log do agente (journald do usuário)

O agente loga no **stderr**, capturado pelo **journal** sob a unit de usuário
`app-ss2-agente`. Com `--user` **não precisa de `sudo`**.

Últimas 3h, só as linhas que interessam (handshake + erro de upload/coleta):

```bash
journalctl --user -u app-ss2-agente --since "3 hours ago" --no-pager | grep -E 'coleta|handshake|screenshot|upload|EOF|reset|deadline|403'
```

Acompanhar ao vivo (`Ctrl+C` para sair):

```bash
journalctl --user -u app-ss2-agente -f
```

Últimas 50 linhas (rápido):

```bash
journalctl --user -u app-ss2-agente -n 50 --no-pager
```

O que olhar:

- `handshake ok: ... screenshots=true` → captura ligada (não é perfil só-tracking).
- `coleta: ...` → é a linha que **decide**. Pelo texto do erro:
    - `...PutURL... EOF` / `connection reset` → inspeção TLS (proxy/DPI
      corporativo) derrubando o host do S3. Mitigação: liberar
      `s3.us-east-1.amazonaws.com` / `*.amazonaws.com` no proxy/scan TLS, ou
      testar numa rede sem inspeção.
    - `403 SignatureDoesNotMatch` / `AccessDenied` → assinatura/permissão (backend).
    - `context deadline exceeded` / timeout → firewall bloqueando saída para o S3.
    - conexão X falhou / screenshot preto → ver o caveat de Wayland (§5).

### 9b. Rodar em primeiro plano para ver o erro ao vivo

Em `--foreground` o log vai para o **console** — é o jeito mais rápido de ver o
erro do upload (e confere a identidade reportada).

!!! warning "`--foreground` NÃO assume o serviço — pare o serviço antes"
    O `--foreground` roda um **segundo** coletor; não para nem substitui o
    serviço. Se o serviço estiver rodando, ficam **dois** capturando e subindo
    (dados duplicados). Pare o serviço primeiro.

Parar o serviço, rodar em primeiro plano (~1 ciclo de captura, padrão 5 min) e
religar ao terminar:

```bash
app-ss2-agente-linux-debian-prd stop
```
```bash
app-ss2-agente-linux-debian-prd --foreground
```
```bash
app-ss2-agente-linux-debian-prd start
```

---

## 10. Tabela-resumo

| Ação | Comando |
| --- | --- |
| Instalar e iniciar (1ª vez) | `app-ss2-agente-linux-debian-prd` (sem flag) |
| Só registrar (sem iniciar) | `app-ss2-agente-linux-debian-prd install` |
| Iniciar | `app-ss2-agente-linux-debian-prd start` |
| Parar (preferido) | `app-ss2-agente-linux-debian-prd stop` |
| Parar (nativo / sem o binário) | `systemctl --user stop app-ss2-agente` |
| Reiniciar | `app-ss2-agente-linux-debian-prd restart` |
| Desativar sem remover | `systemctl --user disable --now app-ss2-agente` |
| Remover de vez | `stop` → `uninstall` → (opcional) apagar o binário |
| Testar em primeiro plano | `app-ss2-agente-linux-debian-prd --foreground` |
| Ver estado | `systemctl --user status app-ss2-agente` |
| Ver logs ao vivo | `journalctl --user -u app-ss2-agente -f` |
