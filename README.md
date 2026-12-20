ENG:
# Alien vs. Predator (CPS-2) for PS Vita

An unofficial, free, and non-commercial port: uses the FinalBurn Neo (libretro) core
with a native PS Vita frontend. Made with ♥ by Snook

**The ROM is not included and is not provided.** This project is not affiliated with Capcom
or 20th Century Studios; names, logos, and trademarks belong to their respective owners.

## Installation
1. Download `avspvita.vpk` from the Releases page and install it using VitaShell.
2. Copy your own MAME ROMs, without extracting them, to `ux0:data/avspvita/`:
   - `avsp.zip`: main set, always required (graphics, sound, and shared program files);
   - `avspu.zip`: USA version, optional.
3. Launch the game. If anything is missing, the screen lists the exact files.

Use recent romsets that include the `.key` file (`avsp.key`, `avspu.key`): older sets do not
have it and will not work. The USA version starts first if it is complete; otherwise the
European version (`avsp`) is used.

## Controls
| Button | Action |
|---|---|
| D-pad / Left stick | Movement |
| □ | Attack |
| ✕ | Jump |
| ○ | Shot |
| △ | Attack + Jump |
| R | Rapid shot |
| SELECT | Coin |
| START | Start game |
| L + START | Menu |

Buttons can be changed in the menu, which also offers save states (9 slots), screen size,
filter, frame skip, 68000 CPU mode, FPS counter, and the arcade service menu.

The menu language follows the console's system language (20 settings available).
The text inside the game itself is not translated.

## Troubleshooting
- Graphics glitches or freezes: set "68000 CPU" to "Accurate", then choose "Restart game".
- The game does not start: check `ux0:data/avspvita/log.txt`.

## Compilation
Requires git, CMake, and [VitaSDK](https://vitasdk.org), with the `VITASDK` environment
variable set and `$VITASDK/bin` in `PATH`:

    ./build.sh

The script downloads the FinalBurn Neo and libvita2d sources, applies `fbneo.patch`, and
creates `build/avspvita.vpk`. Graphics and text are already generated; to regenerate them,
use `tools/mkassets.py` (from `art.png` and `tools/strings.py`; requires Pillow, fontTools,
and the Noto Sans and Noto Sans CJK fonts).

## Modifications to third-party source code
- FinalBurn Neo (libretro/FBNeo, commit 5c1e822), all in `fbneo.patch`: driver list reduced
  to the Alien vs. Predator sets, Cyclone 68000 core enabled in the CPS-1/CPS-2 build, zstd
  added to that build, and ROM search extended to the `roms` folder of the app.
- libvita2d (xerpi, commit a8f15ab): no changes.

## Licenses
- FinalBurn Neo: non-commercial use only; see its
  [license](https://github.com/libretro/FBNeo/blob/master/src/license.txt). Distribution of
  the program together with ROMs is prohibited unless you hold the rights to them.
- libvita2d: MIT; see its [license](https://github.com/xerpi/libvita2d/blob/master/LICENSE).

----------------------

ITA:
# Alien vs. Predator (CPS-2) per PS Vita

Port non ufficiale, gratuito e non commerciale: core FinalBurn Neo (libretro)
con un frontend nativo per PS Vita. Made with ♥ by Snook

**La ROM non è inclusa e non viene fornita.** Progetto non affiliato a Capcom
o 20th Century Studios; nomi, logo e marchi appartengono ai rispettivi proprietari.

## Installazione
1. Scarica `avspvita.vpk` dalla pagina Releases e installalo con VitaShell.
2. Copia le tue ROM MAME, senza estrarle, in `ux0:data/avspvita/`:
   - `avsp.zip`: set principale, sempre necessario (grafica, audio e file comuni del programma);
   - `avspu.zip`: versione USA, facoltativa.
3. Avvia il gioco. Se manca qualcosa, lo schermo elenca i file esatti.

Usa romset recenti che includano il file `.key` (`avsp.key`, `avspu.key`): i set vecchi non
lo hanno e non funzionano. Se è completa parte la versione USA, altrimenti quella
europea (`avsp`).

## Comandi
| Tasto | Azione |
|---|---|
| Croce direzionale / levetta sinistra | Movimento |
| □ | Attacco |
| ✕ | Salto |
| ○ | Sparo |
| △ | Attacco + Salto |
| R | Sparo rapido |
| SELECT | Gettone |
| START | Inizio partita |
| L + START | Menu |

I tasti si possono cambiare dal menu, che offre anche salvataggi di stato (9 slot), formato
dello schermo, filtro, salto fotogrammi, modalità della CPU 68000, contatore FPS e menu di
servizio arcade.

Il menu segue la lingua di sistema della console (20 impostazioni).
I testi interni del gioco non sono tradotti.

## Risoluzione dei problemi
- Errori grafici o blocchi: imposta "CPU 68000" su "Accurata", poi scegli "Riavvia gioco".
- Il gioco non parte: controlla `ux0:data/avspvita/log.txt`.

## Compilazione
Servono git, CMake e [VitaSDK](https://vitasdk.org), con `VITASDK` impostato e
`$VITASDK/bin` nel `PATH`:

    ./build.sh

Lo script scarica i sorgenti di FinalBurn Neo e libvita2d, applica `fbneo.patch` e crea
`build/avspvita.vpk`. Grafica e testi sono già generati; per rifarli: `tools/mkassets.py`
(da `art.png` e `tools/strings.py`, richiede Pillow, fontTools e i font Noto Sans e
Noto Sans CJK).

## Modifiche ai sorgenti di terze parti
- FinalBurn Neo (libretro/FBNeo, commit 5c1e822), tutte in `fbneo.patch`: elenco dei driver
  ridotto ai set di Alien vs. Predator, core 68000 Cyclone attivato nella build CPS-1/CPS-2,
  zstd aggiunto alla stessa build e ricerca delle ROM estesa alla cartella `roms` dell'app.
- libvita2d (xerpi, commit a8f15ab): nessuna modifica.

## Licenze
- FinalBurn Neo: solo uso non commerciale, vedi la
  [licenza](https://github.com/libretro/FBNeo/blob/master/src/license.txt). Vieta di
  distribuire il programma insieme alle ROM, salvo averne i diritti.
- libvita2d: MIT, vedi la [licenza](https://github.com/xerpi/libvita2d/blob/master/LICENSE).
