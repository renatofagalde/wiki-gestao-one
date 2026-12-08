# SS2 · Painel Web — Capturas (Screenshots)

Galeria dos **screenshots** (e fotos de **webcam**, quando o [perfil](perfis-captura.md)
liga) coletados pelas estações. Miniaturas na grade; ao clicar, a imagem real
abre num **lightbox**.

**Filtros:** De / Até / Colaborador.

**Grade:** cards com miniatura e um rótulo (colaborador, janela, **Monitor N**,
data).

**Lightbox:** a imagem em tamanho real + metadados — colaborador, janela,
**monitor**, **gatilho** (o que disparou a captura) e data. Ações: **Baixar**,
fechar (✕ / Esc / clicar fora) e navegar **‹ ›** (setas do teclado).

!!! info "Imagens nunca têm URL fixa"
    Tanto a miniatura quanto a imagem cheia são servidas por **link presignado de
    curta duração**, gerado **só quando você abre/navega**. Por isso:

    - *"gerando miniatura…"* → o thumbnail ainda não ficou pronto.
    - *"miniatura indisponível"* → o link expirou ou falhou; reabra o item.

O **número do monitor** (`device_number`) identifica a tela; o **gatilho**
(`trigger`) diz o motivo da captura (ex.: intervalo, cópia de arquivo).

---

!!! quote "Sob o capô"
    `GET /ss2/screenshots` (lista, por cursor) e
    `GET /ss2/screenshots/:id/content` (presign da imagem, ao abrir).
