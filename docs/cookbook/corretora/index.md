# Do Zero ao Ninja

O roteiro **completo** da corretora: do primeiro cadastro até a comissão caindo na
conta de cada pessoa — **passando pela venda no Multiplicador**. É **um caminho só**,
na ordem em que você realmente faz, **uma tela por passo**, com a imagem da tela e o
que clicar. Siga na ordem e você usa o sistema inteiro **sem depender de ninguém**.

!!! tip "Como ler isto"
    Cada passo mostra **onde clicar**, **o que preencher** e **o que acontece**. Faça
    na ordem: cada etapa só existe porque a anterior existe. Se travar, cada passo tem
    um bloco **"se der errado"** com a saída.

## O elenco do exemplo

Uma corretora, três pessoas: **Senna Racing Seguros**.

| Pessoa | Faz o quê | Perfil de acesso | Papel no time | E-mail |
| --- | --- | --- | --- | --- |
| **Senna** | dono | `admin` | `director` (diretor) | `senna@f1.test` |
| **Barrichello** | gerente comercial | `gerente` | `manager` (gerente) | `barrichello@f1.test` |
| **Massa** | vendedor | `vendedor` | `seller` (vendedor) | `massa@f1.test` |

!!! info "Nomes e e-mails são só exemplo"
    Senna, Barrichello e Massa — e os e-mails `@f1.test` — são **fictícios**, só para
    dar um fio condutor. Você pode seguir com **os seus próprios e-mails**. O que
    importa é a **ordem** e a dupla **perfil de acesso × papel de time**.

!!! warning "Os dois papéis não se misturam"
    - **Perfil de acesso** (`admin`, `gerente`, `vendedor`) = **o que a pessoa vê e
      faz** nas telas.
    - **Papel de time** (`director`, `manager`, `seller`) = **quanto a pessoa ganha**
      no rateio da comissão.

    Uma pessoa pode ser `gerente` no acesso e `seller` no time — decisões
    independentes. Confundir os dois é o erro nº 1.

## A ordem importa

```
PREPARAR
  Conta → Corretora (onboarding) → Convidar equipe → Aceitar convite
        → Perfil de acesso → Time comercial
                  ↓
O QUE VOCÊ VENDE E COMO PAGA
  Catálogo (operadoras/produtos) → Plano de comissão → Faixas e rateio
                  ↓
VENDER COM O MULTIPLICADOR
  Produtos oferecidos → Cadastrar cliente → Cotar → Comparar
        → Fechar (GANHO) → Gerar o lead da venda
                  ↓
FECHAR E RECEBER
  Converter o lead → Proposta → APÓLICE → Confirmar comissões → Recebíveis ($)
```

## Convenções que valem em todo o sistema

| Convenção | O que significa na prática |
| --- | --- |
| **Texto em MAIÚSCULO** | Nome, operadora, produto e afins são gravados em **maiúsculo**. A tela mostra em caixa alta; é o padrão do dado. |
| **Dinheiro é decimal, não número** | Valores têm **4 casas**. Digite `1500,00`; o sistema guarda o valor exato, sem arredondar por conta própria. |
| **O menu vem do servidor** | O que cada pessoa vê é definido pelo **perfil de acesso**. Botão sem permissão aparece **desabilitado** — não é bug, é o acesso. |

## Os 19 passos

### Preparar a corretora
1. [Criar sua conta](01-criar-conta.md)
2. [Sou dono — criar a corretora (onboarding)](02-criar-corretora.md)
3. [Convidar a equipe](03-convidar.md)
4. [Sou usuário — aceitar o convite](04-aceitar-convite.md)
5. [Atribuir perfil de acesso](05-perfil-acesso.md)
6. [Montar o time comercial](06-time.md)

### O que você vende e como paga
7. [Catálogo — operadoras e produtos](07-operadoras.md)
8. [Criar o plano de comissão](08-criar-plano.md)
9. [Montar as faixas e o rateio](09-faixas-rateio.md)

### Vender com o Multiplicador
10. [Produtos oferecidos — ligar o que você cota](10-produtos-oferecidos.md)
11. [Cadastrar o cliente](11-cliente.md)
12. [Cotar — montar o risco](12-cotar.md)
13. [O comparativo — preços lado a lado](13-comparativo.md)
14. [Fechar — ganho ou perdido (+ PDF)](14-fechar.md)
15. [Ganho → venda — gerar o lead](15-gerar-lead.md)

### Fechar e receber
16. [Converter o lead](16-lead.md)
17. [Proposta e emissão da apólice](17-proposta-apolice.md)
18. [Confirmar as comissões](18-confirmar-comissoes.md)
19. [Recebíveis — o dinheiro distribuído](19-recebiveis.md)

!!! tip "Quem faz o quê no começo"
    O **dono** cria a corretora (passo 2) e convida a equipe (passo 3). Quem **é
    convidado** entra no passo 4 (aceitar o convite). Do passo 5 em diante, o roteiro
    é do **dono/gerente** (acesso, time, catálogo, vendas).

→ Comece por: [1 · Criar sua conta](01-criar-conta.md)
