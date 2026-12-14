# Changelog

## v0.1.1 — 2026-12-14

- No Linux, corrigimos o travamento que deixava a tela preta e a duração em `0:00` ao abrir alguns vídeos. O player agora lê o arquivo por trechos no próprio computador, sem enviar o vídeo à internet.
- O botão de pausa só aparece quando a reprodução começa. Clicar na aula já selecionada inicia ou retoma o vídeo.
- As mensagens de erro agora distinguem falhas de leitura, formato e decodificação.

## v0.1.0 — 2026-09-24

Primeira versão pública.

- Playlists criadas a partir de pastas locais, com subpastas e ordenação natural.
- Progresso por playlist: marca vídeos assistidos e continua da próxima aula não assistida.
- Várias playlists, alternadas pela barra lateral.
- Velocidade de reprodução: 0.5x, 1x, 1.25x, 1.5x, 1.75x e 2x (salva entre sessões).
- Aleatório, repetir, volume salvo e atalhos de teclado.
- Suporte a `.mp4`, `.mkv`, `.webm`, `.mov` e `.m4v`.
