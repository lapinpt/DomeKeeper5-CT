# Dome Keeper 5 Cheat Engine tables

For offline, single-player runs of Dome Keeper **5.0.5.19** on Windows x64. Choose one table.

| Table | Contents |
| --- | --- |
| [English](DK5.Resources-Upgrades-Relics-Waves.CT) | 25 options |
| [Portugu?s](DK5.Recursos-Upgrades-Reliquias-Waves.CT) | As mesmas 25 op??es em portugu?s |
| [Waves only](DK5.Waves.CT) | Two timers, with Portuguese labels |

The full tables cover resources (8), upgrades (10), relics and artifacts (5), and waves (2). The Portuguese full table was tested in game. The English version uses the same scripts. Individual effects can vary with the run and equipment.

## Setup

1. Back up your saves. Use Cheat Engine 7.7 x64 and the [ZoltDumper Godot 4.3 fix](https://github.com/lapinpt/zoltdumper-sandybridge/tree/f90392ffd371db225a4704eff822149416a8fc94). The proxy DLL is a separate dependency. Follow its build instructions and keep a backup of any existing local proxy.
2. Start the game with the proxy loaded. Enter a solo run and attach Cheat Engine to the game process.
3. Load one table. Expand a category, enable an option, and check the value in its child row before editing it. No manual scan is needed.
4. Unfreeze values and disable entries before changing levels. Enable them again after loading to refresh addresses and numeric types.

The tables use ZoltDumper's mailbox to resolve Data.values keys. Missing equipment can leave a key unavailable. If the mailbox is missing, verify that the correct proxy loaded. A relic count alone may not trigger a mission event.

## Portugu?s

Faz uma c?pia dos saves antes de jogar. Com a DLL do ZoltDumper carregada, inicia uma partida individual e associa o Cheat Engine ao jogo. Abre uma ?nica tabela, ativa uma op??o e confirma o valor na linha abaixo. Antes de mudar de n?vel, descongela os valores e desativa as op??es. Volta a ativ?-las depois de carregar o n?vel.

## Credits

Adapted from the Dome Keeper 4.2.2 table credited to [Kaizouken](https://cheats.kaizouken.com/) and the ZoltDumpUI mailbox scripts. The game, proxy DLL and saves are not included. Unofficial project.
