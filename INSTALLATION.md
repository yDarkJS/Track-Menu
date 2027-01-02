# Installation / Instalação

## English
This guide assumes an existing compatible homebrew environment and VIModLoader Beta 0.36.2. It does not cover unlocking a console.
1. Back up your saves and close GTA VI completely.
2. Download the named ZIP from [Releases](https://github.com/yDarkJS/Track-Menu/releases) and extract it on your PC.
3. In your existing file manager, open `/data/GTAVI-MODS/`. Copy only `Track.asi` and the entire `Track/` directory. Preserve other mods.
4. Add your own authorized MP3 or PCM WAV files to `Track/UserTracks/`. See `Track/UserTracks/GUIDE.txt` for cover art and albums. Put custom radio mixes directly in `Track/Radio/`; see its GUIDE.txt.
5. Refresh the loader catalog using your existing setup, check Track is enabled and wait for mods to be ready. Do not load the loader twice. Open Story Mode only.
6. Hold R3 and tap R1; select a track with Cross. Square plays or pauses while the menu is open. Triangle edits the selected track’s artist.

## Português
Pressupõe ambiente de homebrew compatível e VIModLoader Beta 0.36.2 já disponíveis. Não ensina a desbloquear o console.
1. Faça backup dos saves e feche completamente o GTA VI.
2. Baixe o ZIP identificado em [Releases](https://github.com/yDarkJS/Track-Menu/releases) e extraia no PC.
3. No gerenciador de arquivos que já utiliza, abra `/data/GTAVI-MODS/`. Copie apenas `Track.asi` e a pasta `Track/` completa. Preserve os demais mods.
4. Adicione músicas próprias/autorizadas (MP3 ou WAV PCM) em `Track/UserTracks/`. Leia `Track/UserTracks/GUIDE.txt` para organizar capas e álbuns. Coloque mixes diretamente em `Track/Radio/` e consulte seu GUIDE.txt.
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
    ├── panel0.png ... panel7.png
    ├── fm/ (seven FM artwork and button assets)
    ├── Radio/
    │   └── GUIDE.txt
    └── UserTracks/
        ├── GUIDE.txt
        ├── MySong.mp3 (your own file / seu arquivo)
        └── MySong.png (optional / opcional)
```

## Updating from Beta 0.4.2 / Atualizando da Beta 0.4.2

Use the dedicated update ZIP. Back up the previous Track.asi and merge the contents of GTAVI-MODS into /data/GTAVI-MODS/. Replace Track.asi and copy the complete Track/fm/ folder. Keep UserTracks, Radio, existing custom artwork and track.ini. The full ZIP includes optional new default.png. Refresh the loader catalog before reopening the game. Hold D-pad Left, select Radio and press Square to open Multimedia.

Use o ZIP de atualização. Faça backup do Track.asi anterior e mescle o conteúdo de GTAVI-MODS em /data/GTAVI-MODS/. Substitua Track.asi e copie toda a pasta Track/fm/. Preserve UserTracks, Radio, capas personalizadas e track.ini. O ZIP completo inclui a nova capa padrão default.png, opcional para quem atualiza. Atualize o catálogo do loader antes de reabrir o jogo. Segure a seta esquerda, selecione Rádio e pressione Quadrado para abrir a Multimídia.

## Historical: Updating from Beta 0.3.2 to 0.4.2 / Histórico: da Beta 0.3.2 para 0.4.2

1. Close the game / Feche o jogo.
2. Back up the previous ASI outside the mods directory and replace Track.asi / Faça backup do ASI anterior fora da pasta de mods e substitua Track.asi.
3. Copy panel0.png through panel7.png into Track/ / Copie panel0.png a panel7.png para Track/.
4. Add the new Radio folder (preserve any existing music) / Adicione a pasta Radio (preserve músicas existentes).
5. Keep UserTracks, existing artwork and track.ini; update the two GUIDE.txt files / Preserve UserTracks, suas capas e track.ini; atualize os dois GUIDE.txt.
6. Refresh the VIModLoader catalog before reopening the game / Atualize o catálogo do VIModLoader antes de reabrir o jogo.
