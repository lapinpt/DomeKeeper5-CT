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

## ZoltDumper proxy: Sandy Bridge and Godot 4.3 fixes

This project uses a separately built `winmm.dll` proxy from the [GPL-3.0 ZoltDumper fork](https://github.com/lapinpt/zoltdumper-sandybridge), based on [Zolt-Dump-Archive](https://github.com/bbfox0703/Zolt-Dump-Archive).

### Sandy Bridge compatibility

The original AVX2 build failed to initialize on an ASUS-LT with an Intel Core i7-2670QM (`0xc0000142`). Both MSVC `/arch:AVX2` options were replaced with `/arch:SSE2`. The proxy was rebuilt in Release x64 using MSVC and MASM on GitHub Actions (`BUILD_PROXY_DLL=ON`, `PROXY_TARGET=winmm`). The game subsequently started successfully on this hardware. No game executable changes were required.

- Stable baseline: [5d3dd3c](https://github.com/lapinpt/zoltdumper-sandybridge/commit/5d3dd3c31999cda3f73633c25f04859cdeab90b9).

### Deferred ScriptInstance discovery for Godot 4.3

In the Godot 4.3.1 custom build, early ObjectDB discovery could find zero Node candidates before SceneTree was populated. Later, `FIND_NODE` could find `Data`, but `GET_MEMBER_ADDR` returned `-3` (ScriptInstance offset not probed).

The fix retries discovery on the mailbox worker when SceneTree has a root and the offset is still unresolved. It prioritizes the requested object, serializes probe operations, and respects the existing 60-attempt budget. A successful early probe is left unchanged. The mailbox ABI and required exports are preserved; no fixed game-specific offset is introduced.

- Recommended build: [f90392f](https://github.com/lapinpt/zoltdumper-sandybridge/commit/f90392ffd371db225a4704eff822149416a8fc94).
- [Windows x64 build and downloadable artifact](https://github.com/lapinpt/zoltdumper-sandybridge/actions/runs/51458144417).
- SHA-256: `25a18207d95531c40af6a0eac29eb78d32c750834cdbead6dcfbf70c799aec04`.

The binary audit confirmed 204 named exports, including `g_zoltMailbox`, with no required exports missing. Static disassembly still detects AVX2, BMI1 and FMA instructions; their reachability on Sandy Bridge was not established by that audit. SSE2 compilation and successful testing on the target machine do not guarantee compatibility with every Godot build or execution path.

## Credits

Adapted from the Dome Keeper 4.2.2 table credited to [Kaizouken](https://cheats.kaizouken.com/) and the ZoltDumpUI mailbox scripts. The game, proxy DLL and saves are not included. Unofficial project.
