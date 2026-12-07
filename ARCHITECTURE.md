# Arquitetura proposta
| Função | Tecnologia candidata |
|---|---|
| Sistema | CachyOS |
| Compositor | Hyprland |
| Barra, menus, pesquisa e seletor | Quickshell / QML |
| Wallpaper | awww ou swww |
| Paleta | Matugen |
| Terminal e informações | Kitty / Fastfetch |
| Bloqueio e inatividade | Hyprlock ou Quickshell com bloqueio real / Hypridle |
| Música | MPRIS / Playerctl |
| Áudio | PipeWire / WirePlumber |
| Rede | NetworkManager |
| Bluetooth | BlueZ |
| Versionamento | Git |
| Recuperação | Btrfs / Snapper, se configurados |

## Fluxo de tema
Seleção de wallpaper → extração de paleta → validação de contraste → atualização dos tokens de cor → animação dos componentes. A sincronização entre processos precisa ser testada; não assumir que todos suportam atualização animada.

## Estrutura proposta do repositório
```text
yugen/
  docs/
  config/
    hypr/
    quickshell/
    kitty/
    fastfetch/
    matugen/
  scripts/
  assets/
    wallpapers/
  tests/
```
Separar configuração, lógica e recursos. Não versionar senhas, tokens ou dados privados. Verificar licenças de wallpapers e recursos antes de publicar. Não substituir configurações existentes sem backup.
