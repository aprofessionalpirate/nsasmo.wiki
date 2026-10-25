# Architecture

Each participant runs an independent native DOS game. SpideyNet reads meaningful state from that game, exchanges it through a relay and applies bounded local changes. The relay does not emulate DOSBox or run the complete game's physics.

```text
Avalonia views -> MVVM view models -> client services -> session
                                                        |-- game bridge -> Windows process-memory driver -> DOSBox
                                                        |-- relay client -> WebSocket transport -> relay rooms
```

`Core` contains shared protocol/domain rules. `Transport` handles WebSocket framing. `Game` encapsulates process access and native rendering. `Client` owns UI and session lifetime. `Relay` manages rooms, membership, interaction decisions and shared-world ownership. `Probe` supplies diagnostics. Package versions are centralized in `SpideyNet/Directory.Packages.props`.

## Network state

Protocol **8** uses structured JSON over WebSockets. Player state includes room, position, facing, animation pose, health, web geometry and chosen colour. Shared reports carry enemy state, puzzle changes and moving-object identities/commands. Screenshots are routed on demand to subscribers.

The relay validates input, sequence ordering and room capacity. Clients send 30 updates/sec; local rendering runs at 60 updates/sec. Buffered interpolation smooths remote positions. Process-specific sprite pointers and raw actor-memory blocks are never accepted from peers.

WebSockets simplify hosting and private-room coordination, but inherit TCP's ordered delivery: packet loss can delay later updates. This implementation does not claim UDP-style independent delivery or rollback simulation.

## Native rendering

The bridge validates memory markers, room titles, actor records and expected instruction signatures. Guest actors use reserved slots and local graphics references. The drawing path includes guests without increasing the native physics count. Coloured guests are composited into the VGA backing buffer, while their native guest records remain hidden.

Rendering transactions wait for a native frame boundary and briefly suspend DOSBox while applying changes. This avoids updating the four VGA planes halfway through a native copy. Temporary web/colour pixels are restored from the current tile map. Normal disconnect restores patched call sites and reserved storage. A small inert trampoline remains in a VGA-inactive code branch until DOSBox exits, so detachment cannot overwrite code still returning through it.

## Compared with the original project

| Area | Original MultiSpideyWinForms | SpideyNet |
|---|---|---|
| Runtime/UI | .NET Framework 4.6.1, WinForms | .NET 10, Avalonia/MVVM |
| Network | TCP joining/start messages, direct UDP movement | Separate WebSocket relay and private rooms |
| Player payload | Raw 48-byte player block plus room number | Validated domain state; local pointers stay local |
| Timing | 15 ms movement timer; received packets write directly | 30 Hz network, 60 Hz local rendering, interpolation |
| Actor model | 48 bytes plus assumed two-byte enemy header; native count raised | Correct 50-byte actor records; separate drawing/AI handling |
| World | Largely independent games | Shared enemies, puzzles and moving scenery |
| Tools/features | Basic visibility and room information | Colours, health, webs, teleport, screen spying and diagnostic/test suites |

The original solution now lives in [Legacy/MultiSpideyWinForms](https://github.com/aprofessionalpirate/nsasmo/blob/master/Legacy/MultiSpideyWinForms/MultiSpideyWinForms.sln); the original cheat and disassembly files are under [Legacy/SpideyCheat](https://github.com/aprofessionalpirate/nsasmo/tree/master/Legacy/SpideyCheat).
