# SS2 · Linux

Operação completa do agente no **Linux (Debian/systemd)**: rodar com `sudo`,
todas as flags e comandos, como **parar**, como fazer ele **não rodar mais**, e a
diferença entre `app-ss2-agente stop` e `systemctl stop AppSS2Agente`.

!!! abstract "Os dois nomes"
    - **Executável:** `app-ss2-agente` — o arquivo que você baixa e roda (sem
      `.exe`; precisa de permissão de execução, `chmod +x`).
    - **Serviço:** `AppSS2Agente` — a unit registrada no **systemd** (o que
      `systemctl` e o `journalctl -u` enxergam). O arquivo fica em
      `/etc/systemd/system/AppSS2Agente.service`.

    O display name é **“App SS2 Agente”**.

!!! warning "Coloque o binário num caminho FIXO antes de instalar"
    Ao instalar, o systemd grava o **caminho absoluto** do executável no
    `ExecStart` da unit. Se você mover/renomear o binário depois, o serviço
    quebra no próximo start. Escolha um lugar estável **antes** do `install` —
    ex.: `/opt/gestao-one/ss2/app-ss2-agente` — e opere sempre a partir de lá.

---

## 1. Rodar com `sudo` (root) — obrigatório para o serviço

Qualquer coisa que **mexe no serviço** (instalar, iniciar, parar, remover) grava
em `/etc/systemd/system` e fala com o systemd, então precisa de **root**. Sem
`sudo` você vê `Permission denied` / `Failed to ...: Access denied`.

```bash
sudo /opt/gestao-one/ss2/app-ss2-agente install
```

O **`--foreground`** (teste/depuração, §5) roda como **o seu usuário** e **não**
precisa de `sudo`.

---

## 2. Onde conseguir o binário

Baixe pelo **portal (módulo ss2)**. O pipeline publica o binário privado no S3 e
o portal entrega um link presignado. O **ambiente (dev/prd) vem fixo no binário**
— não há o que configurar depois do download. O agente **não se auto-atualiza**:
trocar de versão é sempre parar → desregistrar → baixar o novo → instalar
(passo a passo com rollback na **§7c**).

Depois de baixar, dê permissão de execução e mova para o caminho fixo:

```bash
chmod +x ~/Downloads/app-ss2-agente && sudo mv ~/Downloads/app-ss2-agente /opt/gestao-one/ss2/app-ss2-agente
```

---

## 3. Modos de execução

Todos usam o **mesmo binário**. O que ele faz depende de **como** você o chama:

| Como você roda | O que acontece |
| --- | --- |
| **`sudo ./app-ss2-agente`, sem argumento** e o serviço **ainda não existe** | Auto-instala a unit `AppSS2Agente` (**enable/start automático no boot**), **inicia** e sai. Nada mais a configurar. |
| **`sudo ./app-ss2-agente`, sem argumento** e o serviço **já existe** | Não faz nada: imprime `serviço "AppSS2Agente" já instalado` e sai. Use os comandos da §4 ou `--foreground`. |
| **`./app-ss2-agente --foreground`** | Roda a coleta **no próprio terminal** (primeiro plano), **sem instalar serviço**. Mostra a identidade (usuário, host, MAC, IP) e os logs ao vivo. Encerra com **`Ctrl+C`**. É o modo de teste/depuração. |
| **Rodando como serviço** (pelo systemd, após instalado) | Executa o loop de coleta em background, como **serviço de sistema (root)**, no boot. |

!!! note "No Linux não há o modelo de ‘worker’ do Windows"
    No Windows o serviço roda na sessão 0 e lança um *worker* na sessão do
    usuário. No **Linux o serviço roda o coletor direto** (como root) — um único
    processo, sem worker separado. Como roda como root, **confirme a identidade
    reportada** (usuário/MAC) com `--foreground` (§5) antes de confiar no serviço.

---

## 4. Comandos de serviço (palavra solta)

São **palavras soltas**, **sem `--`**, passadas ao próprio executável. Cada uma
fala com o systemd (precisam de **`sudo`**).

| Comando | O que faz |
| --- | --- |
| `sudo ./app-ss2-agente install` | **Registra** a unit (enable/start automático no boot). **Não inicia.** |
| `sudo ./app-ss2-agente start` | **Inicia** o serviço já instalado. |
| `sudo ./app-ss2-agente stop` | **Para** o serviço em execução. |
| `sudo ./app-ss2-agente restart` | **Para e reinicia** o serviço. |
| `sudo ./app-ss2-agente uninstall` | **Remove** (desregistra) a unit do systemd. |

!!! danger "`uninstall` ≠ `--uninstall`"
    O traço quebra tudo. **`uninstall`** funciona; **`--uninstall`** **não** —
    ele cai no modo “sem argumento” e **não remove nada** (se o serviço já
    existir, só imprime “já instalado” e sai). Apenas **`--foreground`** e
    **`--url=`** levam traços. Os comandos de serviço são sempre **palavra
    solta**.

---

## 5. Flags (levam `--`)

| Flag | O que faz |
| --- | --- |
| `--foreground` | Roda a coleta **em primeiro plano**, sem instalar serviço, **como o seu usuário** (sem `sudo`). Encerra com `Ctrl+C`. Modo de teste/depuração. |
| `--url=<base>` | **Sobrescreve** a URL do backend embutida no build. Só para teste local; combina com `--foreground`. Ex.: `--url=http://localhost:8080`. |

Exemplo de teste local apontando para um backend na própria máquina:

```bash
./app-ss2-agente --foreground --url=http://localhost:8080
```

!!! info "Resumo: quando leva traço e quando não"
    - **Palavra solta** (systemd): `install`, `start`, `stop`, `restart`, `uninstall`.
    - **Com `--`** (comportamento): `--foreground`, `--url=`.

---

## 6. Parar o serviço

Parar é **temporário**: o serviço continua **instalado** e, por ser
**enable no boot** (e com `Restart=on-failure`), **volta no próximo boot** ou após
falha. Para que ele **não volte**, veja a §7.

Duas formas de parar — ambas pedem **`sudo`**:

=== "Pelo agente"

    ```bash
    sudo ./app-ss2-agente stop
    ```
    Você **não precisa** saber o nome do serviço: o binário já o conhece.

=== "Pelo systemd"

    ```bash
    sudo systemctl stop AppSS2Agente
    ```
    Comando nativo do systemd. Exige o **nome exato** da unit. Funciona mesmo se
    o binário foi movido/apagado.

---

## 7. Fazer ele **não rodar mais** (remover de vez)

Como o serviço é **enable no boot** (e com auto-restart em falha), só `stop`
**não basta** — no próximo boot ele sobe de novo. Há dois caminhos:

### 7a. Desativar (sem remover)

Mantém a unit registrada, mas **impede de iniciar** (inclusive no boot):

```bash
sudo systemctl disable --now AppSS2Agente
```

`--now` para o serviço agora e remove o enable do boot. Para religar depois:
`sudo systemctl enable --now AppSS2Agente`.

### 7b. Remover de vez (uninstall)

```bash
sudo ./app-ss2-agente stop && sudo ./app-ss2-agente uninstall
```

!!! tip "Mensagem inofensiva ao parar"
    Se o `stop` responder que o serviço **já não estava em execução**,
    **ignore**: só quer dizer que já estava parado. Siga para o `uninstall`.

O `uninstall` remove a unit de `/etc/systemd/system`. Se quiser apagar também o
binário:

```bash
sudo rm /opt/gestao-one/ss2/app-ss2-agente
```

### 7c. Atualizar para uma nova versão (com rollback)

O agente **não se auto-atualiza**. O passo a passo abaixo **para o serviço,
guarda o binário antigo como backup** (para rollback rápido) e sobe o novo. Tudo
a partir do caminho fixo (§1).

!!! tip "Por que renomear em vez de apagar"
    Guardar o binário atual como `app-ss2-agente_vNNN` deixa um **rollback
    local**: se a versão nova apresentar problema, basta parar/remover, apagar a
    nova e **renomear o backup de volta** para `app-ss2-agente` (ver *Rollback
    rápido*, no fim desta seção).

**1. Baixe o binário novo** pelo portal (módulo ss2) — ele cai em `~/Downloads`.

**2. Pare e desregistre o serviço atual:**

```bash
cd /opt/gestao-one/ss2 && sudo ./app-ss2-agente stop && sudo ./app-ss2-agente uninstall
```

**3. Guarde o binário antigo como backup** (incremente o número a cada troca):

```bash
ls -1 /opt/gestao-one/ss2
```

```bash
sudo mv /opt/gestao-one/ss2/app-ss2-agente /opt/gestao-one/ss2/app-ss2-agente_v003
```

**4. Instale o novo** no caminho final, com permissão de execução:

```bash
chmod +x ~/Downloads/app-ss2-agente && sudo mv ~/Downloads/app-ss2-agente /opt/gestao-one/ss2/app-ss2-agente
```

**5. Suba o novo** rodando **sem argumento** (auto-instala com enable no boot e
inicia na hora):

```bash
sudo /opt/gestao-one/ss2/app-ss2-agente
```

Ele imprime a identidade e a **versão do binário**, e confirma a instalação:

```text
app-ss2-agente L0004-b48a016
  ambiente : prd
  base URL : https://api.gestao.one
  usuário  : user
  host     : debian-host
  MAC      : 00-13-EF-10-05-62
  IP       : 192.168.18.188
serviço "AppSS2Agente" instalado (auto-start) e iniciado.
```

!!! tip "Confirme QUAL build subiu"
    A versão impressa (ex.: `L0004-b48a016`) tem o sufixo `-<git sha>` que
    identifica o commit exato — compare com o esperado para ter certeza de que o
    binário **novo** está rodando. A mesma string aparece no portal, no
    `agent_version` da sessão.

!!! info "Rollback rápido"
    Deu problema na versão nova? Volte para o backup `_vNNN`:
    ```bash
    sudo /opt/gestao-one/ss2/app-ss2-agente stop && sudo /opt/gestao-one/ss2/app-ss2-agente uninstall && sudo rm /opt/gestao-one/ss2/app-ss2-agente && sudo mv /opt/gestao-one/ss2/app-ss2-agente_v003 /opt/gestao-one/ss2/app-ss2-agente && sudo /opt/gestao-one/ss2/app-ss2-agente
    ```

---

## 8. `app-ss2-agente stop` **vs** `systemctl stop AppSS2Agente`

**Os dois param o mesmo serviço, pelo mesmo caminho** (o systemd) — a diferença
está em *quem dispara* e se você precisa do binário à mão.

| | `app-ss2-agente stop` | `systemctl stop AppSS2Agente` |
| --- | --- | --- |
| **Caminho** | Pede ao **systemd** para parar a unit | Pede ao **systemd** para parar a unit |
| **Precisa saber o nome da unit?** | **Não** — o binário já sabe que é `AppSS2Agente` | **Sim** — você digita o nome exato |
| **Precisa do binário presente?** | **Sim** — você chama o próprio executável | **Não** — `systemctl` é do sistema; funciona mesmo se o binário sumiu/foi movido |
| **Precisa ser root?** | Sim (`sudo`) | Sim (`sudo`) |

**Regra de bolso:** no dia a dia use **`sudo ./app-ss2-agente stop`**. Use
**`sudo systemctl stop AppSS2Agente`** quando **não tiver o binário à mão** (foi
movido/apagado) ou em **script/automação** que só conhece o nome da unit.

---

## 9. Conferir o estado

| Quero… | Comando |
| --- | --- |
| Estado do serviço | `systemctl status AppSS2Agente` |
| Está ativo agora? | `systemctl is-active AppSS2Agente` |
| Sobe no boot? | `systemctl is-enabled AppSS2Agente` |
| Ver a unit gerada | `cat /etc/systemd/system/AppSS2Agente.service` |

No `systemctl status`, a linha **`Active:`** mostra `active (running)`,
`inactive (dead)` ou `failed`.

!!! info "Onde ficam os problemas: journald (não há arquivo de log)"
    O agente é uma ferramenta corporativa e **não grava `.log` em disco** (o
    usuário monitorado não pode ler nem adulterar). Como serviço, ele escreve no
    **stderr**, que o systemd captura no **journal**. Para investigar, use o
    `journalctl` (§11), não procure um `.log` na pasta.

---

## 10. Tabela-resumo

| Ação | Comando |
| --- | --- |
| Instalar e iniciar (1ª vez) | `sudo ./app-ss2-agente` (sem flag), **ou** `install` + `start` |
| Só registrar (sem iniciar) | `sudo ./app-ss2-agente install` |
| Iniciar | `sudo ./app-ss2-agente start` |
| Parar (preferido) | `sudo ./app-ss2-agente stop` |
| Parar (nativo / sem o binário) | `sudo systemctl stop AppSS2Agente` |
| Reiniciar | `sudo ./app-ss2-agente restart` |
| Desativar sem remover | `sudo systemctl disable --now AppSS2Agente` |
| Remover de vez | `stop` → `uninstall` → (opcional) apagar o binário |
| Atualizar (nova versão, com rollback) | `stop` → `uninstall` → renomear o antigo p/ `_vNNN` → mover o novo → rodar sem flag (§7c) |
| Testar em primeiro plano | `./app-ss2-agente --foreground` |
| Apontar p/ backend local | `./app-ss2-agente --foreground --url=http://localhost:8080` |
| Ver estado | `systemctl status AppSS2Agente` |

---

## 11. Debug / investigação (prints não aparecem)

Use quando **nenhuma foto** aparece no portal. O fluxo é: o agente tira o print,
pede a URL de upload (`POST /ss2/upload-urls`), faz o **PUT** direto no S3 e só
então confirma (`POST /ss2/screenshots/confirm`). Se o PUT falha, nada chega ao
bucket e nenhuma foto aparece — sessões e atividades seguem normais (vão para a
API, não para o S3).

### 11a. Ler o log do agente (journald)

O agente não grava `.log` em disco; como serviço, loga no **stderr**, capturado
pelo **journal** sob a unit `AppSS2Agente`. Ler o journal de uma unit normalmente
pede `sudo`.

Últimas 3h, detalhado:

```bash
sudo journalctl -u AppSS2Agente --since "3 hours ago" --no-pager
```

Só as linhas que interessam (handshake + erro de upload/coleta):

```bash
sudo journalctl -u AppSS2Agente --since "3 hours ago" --no-pager | grep -E 'coleta|handshake|screenshot|upload|EOF|reset|deadline|403'
```

Acompanhar ao vivo (novas linhas conforme acontecem; `Ctrl+C` para sair):

```bash
sudo journalctl -u AppSS2Agente -f
```

Últimas 50 linhas (rápido):

```bash
sudo journalctl -u AppSS2Agente -n 50 --no-pager
```

O que olhar:

- `handshake ok: ... screenshots=true` → captura ligada (não é perfil só-tracking).
- `coleta: ...` → é a linha que **decide**. Pelo texto do erro:
    - `...PutURL... EOF` / `connection reset` → inspeção TLS (proxy/DPI corporativo)
      derrubando o host do S3. Mitigação: liberar
      `s3.us-east-1.amazonaws.com` / `*.amazonaws.com` no proxy/scan TLS, ou
      testar numa rede sem inspeção.
    - `403 SignatureDoesNotMatch` / `AccessDenied` → assinatura/permissão (backend).
    - `context deadline exceeded` / timeout → firewall bloqueando saída para o S3.

### 11b. Rodar em primeiro plano para ver o erro ao vivo

Em `--foreground` o log vai para o **console** — é o jeito mais rápido de ver o
erro do upload (e confere a identidade reportada).

!!! warning "`--foreground` NÃO assume o serviço — pare o serviço antes"
    O `--foreground` roda um **segundo** coletor; não para nem substitui o
    serviço. Se o serviço estiver rodando, ficam **dois** capturando e subindo
    (dados duplicados). Pare o serviço primeiro. O controle de serviço exige
    `sudo`; o `--foreground` em si roda como o **seu usuário** (sem `sudo`).

Parar o serviço (root):

```bash
sudo /opt/gestao-one/ss2/app-ss2-agente stop
```

Rodar em primeiro plano (como o seu usuário) e esperar ~1 ciclo de captura (padrão 5 min):

```bash
/opt/gestao-one/ss2/app-ss2-agente --foreground
```

Religar o serviço ao terminar (root):

```bash
sudo /opt/gestao-one/ss2/app-ss2-agente start
```
