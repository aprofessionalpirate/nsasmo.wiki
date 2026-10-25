# Getting started

## Requirements

- Windows for the desktop client and game-memory bridge.
- The DOS game and DOSBox. Live verification used DOSBox 0.74-3, `core=normal`, 3000 cycles and VGA.
- The .NET 10 SDK to build from source. Published executables are framework-dependent: the client needs the x64 .NET 10 runtime; a Windows relay needs the x64 ASP.NET Core 10 runtime.

Clone/download the repository and run commands from its root unless stated otherwise. Game files are not supplied by SpideyNet.

Use the [verified SPIDEY.EXE build](Verified-Game-Layout#executable-compatibility). The alternate executable is **currently unsupported**; the compatibility table lists both versions' SHA-256 hashes.

## Build and play

1. Run `Run-Client.bat` to build and launch the client. Alternatively, `Build-Release.bat` publishes `outputs/Client.exe` and `outputs/Relay.exe`. Both executables are single-file, framework-dependent builds. The build script waits for a key before closing.
2. Start DOSBox with the game mounted and run `SPIDEY.EXE`. The optional `SpideyNet/Launch-Game.ps1` launcher accepts game-directory/DOSBox-path parameters and uses its own temporary configuration.
3. Select **1: VGA**, English and **1: Play New Game**. Use `core=normal`; dynamic CPU cores can cache patched instructions.
4. In the client, choose **Refresh DOSBox**, select the game process and enter your name, relay URL and private room key. Choose your Spidey colour before connecting.
5. All players must use the same relay URL, private room key, interactions setting and enemies/puzzles setting. Connect after the game is in a playable room.

Experimental rendering, player interactions and shared enemies/puzzles are enabled by default. Observe rendering disables game-memory writes and the dependent interaction/shared-world options. Native Space-fired web lines and on-demand Spy previews can still be published.

## Host on a trusted LAN

Run `Run-Server-LAN.bat`. It builds the relay, lets you select a private IPv4 address when necessary, binds to that address and prints the connection URL. Keep its console open while hosting. It does not modify Windows Firewall rules.

You can select an address and port explicitly:

```bat
Run-Server-LAN.bat -Address 192.168.178.45 -Port 5000
```

Players use the printed URL, for example **`ws://192.168.178.45:5000`**. The relay prints player connect/disconnect logs without exposing private room keys.

For manual hosting:

```powershell
.\outputs\Relay.exe --urls http://192.168.178.45:5000
```

Running the relay without endpoint configuration normally listens at `http://localhost:5000`, which other computers cannot reach. An HTTP listener uses `ws://`, not `wss://`.

Check reachability from a player computer:

```powershell
Invoke-RestMethod http://192.168.178.45:5000/health
```

The response should report protocol **8**. Permit inbound TCP on the selected port for the Windows Firewall Private profile if needed. Private-LAN WebSocket traffic is unencrypted; Internet relays require trusted TLS and `wss://`.

## Other hosting options

The relay also supports [Docker](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/README.md#host-the-relay-with-docker) and an [AWS ECS Fargate trial](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/deploy/ecs/README.md). Repository-root `Run-Server.bat` and `Stop-Server.bat` manage the AWS trial, not the LAN relay. Read the deployment instructions before using them: AWS hosting creates billable resources, and Stop deletes the trial stack, logs and its image repositories.
