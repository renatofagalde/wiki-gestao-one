# SS2 · Linux

!!! warning "Em testes"
    O agente **Linux** (Debian/systemd) está **em fase de testes** — ainda não
    liberado para produção. Este guia pode mudar enquanto validamos os coletores.

**Status:** há um build de Linux (Debian) **em testes**; os coletores nativos
(janela ativa, métricas, screenshot, watchers de dispositivo) estão em validação.
A biblioteca de serviço usada (`kardianos/service`) cobre o **systemd** do Linux,
então os comandos de serviço (`install`/`start`/`stop`/`restart`/`uninstall`)
seguem o mesmo padrão dos outros SOs.

Conforme os testes avançam, este guia terá o mesmo formato do
[guia de Windows](windows.md): rodar com privilégio (`sudo`), flags, como parar
(`systemctl stop` vs o `stop` do binário) e como remover.
