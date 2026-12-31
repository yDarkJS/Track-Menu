# Installation / Instalação

## English
This guide assumes an existing compatible homebrew environment and VIModLoader Beta 0.34. It does not cover unlocking a console.
1. Back up your saves and close GTA VI completely.
2. Download the named ZIP from [Releases](https://github.com/yDarkJS/Track-Menu/releases) and extract it on your PC.
3. In your existing file manager, open `/data/GTAVI-MODS/`. Copy only `Track.asi` and the entire `Track/` directory. Preserve other mods.
4. Add your own authorized MP3 or PCM WAV files to `Track/UserTracks/`. See `Track/UserTracks/GUIDE.txt` for cover art and albums.
5. Refresh the loader catalog using your existing setup, check Track is enabled and wait for mods to be ready. Do not load the loader twice. Open Story Mode only.
6. Hold R3 and tap R1; select a track with Cross. Square plays or pauses while the menu is open. Triangle edits the selected track’s artist.

## Português
Pressupõe ambiente de homebrew compatível e VIModLoader Beta 0.34 já disponíveis. Não ensina a desbloquear o console.
1. Faça backup dos saves e feche completamente o GTA VI.
2. Baixe o ZIP identificado em [Releases](https://github.com/yDarkJS/Track-Menu/releases) e extraia no PC.
3. No gerenciador de arquivos que já utiliza, abra `/data/GTAVI-MODS/`. Copie apenas `Track.asi` e a pasta `Track/` completa. Preserve os demais mods.
4. Adicione músicas próprias/autorizadas (MP3 ou WAV PCM) em `Track/UserTracks/`. Leia `Track/UserTracks/GUIDE.txt` para organizar capas e álbuns.
5. Atualize o catálogo do loader pelo método que já utiliza, verifique se Track está habilitado e aguarde a confirmação de mods prontos. Não carregue o loader duas vezes. Abra somente o modo história.
6. Segure R3 e toque R1; escolha uma faixa com X. Quadrado reproduz/pausa com o menu aberto. Triângulo edita o artista da faixa selecionada.

## Expected layout / Estrutura final
```
/data/GTAVI-MODS/
├── Track.asi
└── Track/
    ├── default.png
    ├── sky0.png
    ├── sky1.png
    ├── sky2.png
    ├── track.ini
    └── UserTracks/
        ├── GUIDE.txt
        ├── MySong.mp3 (your own file / seu arquivo)
        └── MySong.png (optional / opcional)
```

Update from 0.3.1 / Atualização da 0.3.1: close the game, keep your settings and music, save a backup of the previous ASI outside the mods directory, and replace only Track.asi. Refresh the catalog before reopening the game.
