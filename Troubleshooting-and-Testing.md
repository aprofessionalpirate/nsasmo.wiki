# Troubleshooting and testing

## Cannot connect to a LAN relay

- Use the LAN IP printed by `Run-Server-LAN.bat`, not `localhost` on another computer.
- An ordinary HTTP relay listener needs `ws://IP:port`. `wss://` requires a TLS endpoint; changing the scheme alone does not enable TLS.
- A relay started without endpoint configuration normally binds to localhost. Bind to its private LAN address or use the LAN script.
- Test `http://IP:port/health` from the player computer. Protocol 8 should be reported. If unreachable, check the listener address, Private-profile firewall port and LAN device isolation.
- Players must use the same private room key and interaction/shared-world settings. A room accepts at most eight players.

Plain WebSockets are permitted for loopback and supported private IP literals. LAN hostnames and public endpoints require trusted `wss://`. Do not post private room keys in diagnostics.

## Game rendering or room changes fail

Check your `SPIDEY.EXE` against the [executable compatibility table](Verified-Game-Layout#executable-compatibility). The alternate build is currently unsupported, even when the same filename and VGA setting are used.

Select VGA, start a playable game and use DOSBox `core=normal`. Update all clients and the relay for the complete current fixes. Release the native web and wait until the target settles inside a room before teleporting.

After an abnormal client exit, restart DOSBox: a terminated client cannot guarantee patch restoration. A normal disconnect waits for cleanup. Reloading a room clears pre-existing graphical trails; the current colour/web restoration avoids repainting old moving-scenery pixels.

If injection stops, retain the exact status/error and inspect `%LOCALAPPDATA%\SpideyNet\client-<process-id>.log`. Run Probe from a terminal to retain its output. Probe failures return a nonzero exit code and print diagnostics after cleanup.

If Spy is blank, restore the watched DOSBox window. Update the watched client's build for scaled-window colour fixes. If health is Unknown, update that player's client.

## Validation commands

From `SpideyNet/`:

```powershell
dotnet build SpideyNet.slnx -c Release -m:1
dotnet test Client.Tests -c Release -m:1
dotnet run --project Tests -c Release
# Start a relay first for real-socket integration checks:
dotnet run --project Tests -c Release -- --relay ws://localhost:5080
```

Probe has read-only inspection and state-changing modes. **Use disposable games for injection, damage, teleport, puzzle and transition probes.** See the [README command reference](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/README.md#validate).

## What has been tested

Recorded checks include:

- All 15 Avalonia/MVVM tests, domain checks and real-WebSocket integration checks, including health decoding/scaling, roster binding and relay propagation.
- Three-game checks covering Midnight, Foyer transitions, Lift, Mummy's Revenge and Cardboard City; shared enemy damage/death, puzzle changes, moving scenery/collision, ownership changes and rejoining.
- Eight-player coloured room travel and 600 native-reference animated sprite captures.
- Native follower helicopter launch/stop and owner handoff; 100 redraw/overlap cycles in Midnight and Black Thunder without stale overlay bytes.

These are controlled checks, not complete level playthroughs. Simultaneous human riders remain approximate; native scenery advances in eight-pixel steps. Long sessions, every game room, other executable builds and separate-Internet human play are not comprehensively verified. Short physical Space input was not reliably observed in the recorded three-player run; web geometry/attachment/release have deterministic and socket coverage, and the separate physical V interaction was confirmed.

[TESTING.md](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/TESTING.md) records dates, fixtures and exact coverage. Memory injection remains experimental even when the automated checks pass.
