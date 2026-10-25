# The Not So Amazing Spider-Man Online

SpideyNet adds multiplayer to the DOS game *The Amazing Spider-Man*. Each player runs their own VGA game in DOSBox; a Windows client reads game state and, in Experimental mode, applies memory patches to show other players and synchronize the world.

The current implementation is **SpideyNet: .NET 10, Avalonia/MVVM, protocol 8**, supporting **up to eight players** per private relay room. The original WinForms implementation and cheat/reverse-engineering files are preserved under `Legacy/`.

## Start here

- [Getting started](Getting-Started): build, launch DOSBox, connect and host on a LAN.
- [Multiplayer features](Multiplayer-Features): webs, shared enemies/puzzles, Spidey colours, health, teleport and spying.
- [Architecture](Architecture): how the client, relay and game bridge work; differences from the original project.
- [Verified game layout](Verified-Game-Layout): corrected actor layout and rendering rules.
- [Troubleshooting and testing](Troubleshooting-and-Testing): connection problems, limitations and validation coverage.
- [Legacy research](Legacy-Research): the original exploratory notes and their corrections.

## Current source

[SpideyNet README](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/README.md) contains detailed commands and deployment options. [TESTING.md](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/TESTING.md) records individual test runs; [RESEARCH.md](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/RESEARCH.md) contains the detailed disassembly findings.

VGA is the only supported video mode. Memory injection remains experimental. This is synchronization between independently running games, not a replacement multiplayer game engine.

Updated 25 October 2026 against the merged SpideyNet source on `master`.
