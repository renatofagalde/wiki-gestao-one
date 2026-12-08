# SS2 · Painel Web — Staff (plataforma)

!!! danger "Não é da corretora"
    Estas telas são do **dono da plataforma** (perfil **owner-infra**), com visão
    **agregada de todas as empresas**. Não aparecem para a corretora e são
    validadas no backend por um authorizer próprio.

---

## Monitoramento (staff)

Números do produto de monitoramento somando **todas as empresas**.

- **KPIs:** Empresas · Unidades com dado · Sessões hoje · Capturas hoje · Ativas
  agora.
- **Empresas:** Empresa · Unidades · Sessões · Capturas · Última atividade.
- **Imagens por empresa/dia (billing):** Empresa · Dia · Imagens — base para
  faturar o volume de imagens.

## Dispositivos não cadastrados (staff)

**Tentativas de acesso de estações sem cadastro** — um agente que mandou dados
com um MAC que não está em [Dispositivos](dispositivos.md).

- Cards por MAC: MAC · nº de tentativas · usuário · IP · motivo · 1ª/última
  tentativa.

!!! note "E-mail na 1ª tentativa"
    A **primeira** tentativa de cada MAC não cadastrado dispara um **e-mail ao
    staff**; as seguintes só incrementam o contador. Serve para notar rápido uma
    máquina nova (ou indevida) tentando enviar dados.

---

!!! quote "Sob o capô"
    `GET /ss2/staff/overview`, `/ss2/staff/companies`,
    `/ss2/staff/reports/images-billing`, `/ss2/staff/denied-devices`.
