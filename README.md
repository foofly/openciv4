# OpenCiv4 PitBoss

This fork of [OpenCiv4](https://github.com/bssth/openciv4) adds experimental PitBoss hosting for
*Sid Meier’s Civilization IV: Beyond the Sword*. A headless Linux server runs a persistent
simultaneous-turn game. Players can disconnect between turns and reconnect to their assigned
civilizations. The server keeps their seats human and advances turns when the timer expires.

Both the server and clients need this fork’s x86-64 Linux build, their own Beyond the Sword 3.19
installation, and matching game-core revisions and rules. Use a trusted LAN or VPN. PitBoss uses
OpenCiv4’s multiplayer protocol without TLS and requires OpenCiv4 clients.

## Start a server

1. [Build the Linux version](#building-linux-x86-64).
2. Copy [the example configuration](docs/pitboss.ini.example) to a private location. Set `civ4`
   to your game installation and `state_dir` to an absolute path for the server’s state. Configure
   the human seats and turn timer before the first start.
3. Set a password for each configured seat while the server is stopped. With the example’s two
   human seats, run the following from the checkout.

```sh
build/linux-release/bin/oc4core --pitboss-password /path/to/private/pitboss-state 0
build/linux-release/bin/oc4core --pitboss-password /path/to/private/pitboss-state 1
build/linux-release/bin/oc4core --pitboss /path/to/pitboss.ini
```

Use the same state directory on later starts to resume the game. The default listener is
`127.0.0.1:2056`. Set `listen` to the server’s LAN or VPN address when players connect from
other machines. See the [operator guide](docs/pitboss.md) for backups, recovery, configuration,
and the [example systemd service](docs/openciv4-pitboss.service).

## Join a game

On a client, launch the menu and choose **Multiplayer → Join a PitBoss server**. Enter the
server address, assigned seat, and password supplied by the operator.

```sh
build/linux-release/bin/oc4core --civ4 "/path/to/Civ4" --menu
```

To join directly and enter the password at the terminal:

```sh
build/linux-release/bin/oc4core --civ4 "/path/to/Civ4" \
  --pitboss-join 192.168.1.10:2056 --seat 0
```

Data mods such as Next War work with the vanilla game core. Pass the same `--mod` to the
client that the server uses. Custom C++ mod cores and sequential turns are outside the current scope.

## Operate the server

Run local admin commands as the Linux user that runs the server.

```sh
build/linux-release/bin/oc4core --pitboss-admin /path/to/private/pitboss-state status
```

The admin socket supports pausing, resuming, changing the timer, saving, and stopping the server.
For bots, set `events=true` under `[server]` to append best-effort JSON Lines to `events.jsonl`
in the state directory. The feed covers server readiness, player turn completion, new turns,
and game results. See the [admin commands](docs/pitboss.md#operate) and
[event schema](docs/pitboss.md#game-events-for-bots).

Update clients and server together. Keep the old build for any active game whose checkpoint
uses a different game-core revision. See [persistence and compatibility](docs/pitboss.md#persistence-and-compatibility).

## Building (Linux, x86-64)

Clang, CMake 3.28+, Ninja and Python 3.12+ are required. Ubuntu 24.04 prerequisites:

```sh
sudo apt-get install git cmake clang ninja-build pkg-config build-essential python3-dev libssl-dev libffi-dev zlib1g-dev \
  libx11-dev libxcursor-dev libxi-dev libxrandr-dev libxss-dev libxfixes-dev libxext-dev libxtst-dev \
  libwayland-dev wayland-protocols libxkbcommon-dev libasound2-dev libpulse-dev libdecor-0-dev \
  libvulkan-dev mesa-vulkan-drivers fonts-dejavu-core
```

On Fedora:

```sh
sudo dnf install git clang cmake ninja-build pkgconf-pkg-config gcc gcc-c++ make python3-devel openssl-devel libffi-devel zlib-devel \
  libX11-devel libXcursor-devel libXi-devel libXrandr-devel libXScrnSaver-devel libXfixes-devel libXext-devel libXtst-devel \
  wayland-devel wayland-protocols-devel libxkbcommon-devel alsa-lib-devel pulseaudio-libs-devel \
  libdecor-devel vulkan-loader-devel mesa-vulkan-drivers dejavu-sans-fonts
```

Install the Vulkan driver for your client GPU. The dedicated server runs without a display or
GPU once built.

```sh
git clone --recurse-submodules --branch feature/pitboss https://github.com/foofly/openciv4.git
cd openciv4
python3 tools/setup_linux.py
cmake --preset linux-release
cmake --build --preset linux-release --parallel 4
ctest --test-dir build/linux-release --output-on-failure
```

The setup script verifies pinned dependency archives and builds a private shared Python 2.7.18
under `external/python27`. Build outputs are under `build/linux-release`. Debug builds use the
`linux-debug` preset.

The game installation root contains `Assets`, `Warlords`, and `Beyond the Sword`. The client
also accepts `OC4_CIV4_DIR` and can discover native and Flatpak Steam libraries. Client saves
and settings default to `~/Documents/My Games`. Set `OC4_DOCUMENTS` to use another directory.

## Validation

The fork passed 21 Linux CTests with the Vulkan smoke test enabled, plus two-client PitBoss
runs with BtS and Next War. The runs covered reconnects, timer expiry, recovery after a crash,
and command and authentication checks. Event-feed validation matched the game checksums with
the feed enabled and disabled. See the [PitBoss validation commands](docs/pitboss.md#validation)
and [Linux validation report](docs/linux-validation.md).

## Upstream

`feature/pitboss` is this fork’s default branch. It includes upstream engine `8b7d855` and
forked game core `22f0b1a`. The former Linux-port branch is preserved at
[`archive/linux-port`](https://github.com/foofly/openciv4/tree/archive/linux-port).
The [upstream project](https://github.com/bssth/openciv4) documents the general engine,
platform builds, and gameplay. The separate [upstream PitBoss proposal](https://github.com/bssth/openciv4/pull/29)
is still a draft.

### Building (Windows, x64)

For the general engine on Windows, see the [upstream Windows build instructions](https://github.com/bssth/openciv4#building-windows-x64).

### Building (macOS, Apple Silicon)

For the general engine on macOS, see the [upstream macOS build instructions](https://github.com/bssth/openciv4#building-macos-apple-silicon).

## Distribution and licensing

Game assets, installers, and saves are kept outside the source distribution. The engine is
[MIT-licensed](LICENSE), and `gamecore` includes released Firaxis SDK source under separate
terms. See the [distribution audit](docs/distribution-audit.md) and
[clean-room contribution rules](CONTRIBUTING.md#clean-room).

This is an independent fan project with no affiliation with Firaxis, 2K, or Gamebase.
