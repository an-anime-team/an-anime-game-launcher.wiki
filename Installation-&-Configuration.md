## Requirements setup

Generally this launcher requires these libraries:

| Name | Description |
| --- | --- |
| webkit2gtk | To run Neutralino apps |
| libayatana-appindicator3-1 | To run Neutralino apps |
| unzip | To unpack zip archives (DXVK / Wine) |
| tar | To unpack tar archives (DXVK / Wine) |
| git | To check for new versions of the launcher |
| curl | For archive downloads: game, voice data, runners and so on |
| xdelta3 | To apply the patch to the game (compiled with LZMA support) |
| cabextract | To install fonts to the Wine prefix |
| libnotify | To send system notifications |

System-specific library installation instructions:

| Type | Instruction |
| --- | --- |
| apt (Debian) | `sudo apt install unzip tar git curl xdelta3 cabextract libnotify-bin libayatana-appindicator3-1` |
| pacman (Arch Linux) | `sudo pacman -Syu unzip tar git curl xdelta3 cabextract libnotify` |
| dnf (Fedora) | `sudo dnf install unzip tar git curl xdelta cabextract libnotify webkit2gtk3` |

#### Fedora special instructions

The `libayatana-appindicator` package with its requirements (since they haven't been pushed to the fedora's repos):

| Name | Link |
| - | - |
| libayatana-ido | [rpm](https://download.opensuse.org/tumbleweed/repo/oss/x86_64/libayatana-ido3-0_4-0-0.9.0-1.4.x86_64.rpm) / [details](https://download.opensuse.org/tumbleweed/repo/oss/x86_64/libayatana-ido3-0_4-0-0.9.0-1.4.x86_64.rpm.mirrorlist) |
| libayatana-indicator | [rpm](https://download.opensuse.org/tumbleweed/repo/oss/x86_64/libayatana-indicator3-7-0.9.0-1.7.x86_64.rpm) / [details](https://download.opensuse.org/tumbleweed/repo/oss/x86_64/libayatana-indicator3-7-0.9.0-1.7.x86_64.rpm.mirrorlist) |
| libayatana-appindicator | [rpm](https://download.opensuse.org/tumbleweed/repo/oss/x86_64/libayatana-appindicator3-1-0.5.90-1.4.x86_64.rpm) / [details](https://download.opensuse.org/tumbleweed/repo/oss/x86_64/libayatana-appindicator3-1-0.5.90-1.4.x86_64.rpm.mirrorlist) |

Install them in the same order as in the table above using the command:

```sh
sudo rpm -i <path to rpm file>
```

#### Optional features and packages

If you would like to unlock the optional launcher functionalities, install the following packages too.

| Name | Description |
| --- | --- |
| [MangoHud](https://github.com/flightlessmango/MangoHud) | To use MangoHud |
| [vkBasalt](https://github.com/DadSchoorse/vkBasalt) | To use shaders |
| [GameMode](https://github.com/FeralInteractive/gamemode) | To use GameMode (performance optimization) |

These requirements can't be easily installed so you should do it manually.

## Launcher

Choose one of the launcher sources below that fit to your system. For Steam Deck, Flatpak (see instructions below) is recommended.

| Source | Link |
| --- | --- |
| AppImage (universal) | [Releases](https://gitlab.com/KRypt0n_/an-anime-game-launcher/-/releases) page |
| AUR (Arch Linux) | [an-anime-game-launcher-bin](https://aur.archlinux.org/packages/an-anime-game-launcher-bin) |
| Pacstall (Ubuntu) | [an-anime-game-launcher-bin](https://pacstall.dev/packages/an-anime-game-launcher-bin) |
| Ebuilds (Gentoo) | [an-anime-game-launcher-bin](https://gitlab.com/an-anime-team/aagl-ebuilds) |

#### Installation via Flatpak

**Normal installation**

1. Ensure flathub's remote is installed:

    * `flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`

2. Install launcher.moe's remote:

    * `flatpak remote-add --if-not-exists launcher.moe https://gol.launcher.moe/gol.launcher.moe.flatpakrepo`

3. Install the launcher

    * `flatpak install launcher.moe com.gitlab.KRypt0n_.an-anime-game-launcher`

**[Flatpak configuration options](https://gitlab.com/lane__/an-anime-game-launcher-flatpak/-/blob/master/README.md)** (such as game path)

**Launcher and game uninstall**

This is to fully remove the flatpak installation and the data saved in `<LAUNCHER>` (abbreviation, see below).
If you specified another game installation path, you need to remove that manually.

```
flatpak uninstall --delete-data com.gitlab.KRypt0n_.an-anime-game-launcher
```

## Configuration options

The launcher configuration file `config.yaml` will be generated in the following path:

* Flatpak: `~/.var/app/com.gitlab.KRypt0n_.an-anime-game-launcher/`
* Others: `~/.local/share/anime-game-launcher/`

For shorter notation, `<LAUNCHER>` is used as an abbreviation for this path. This is NOT an environment variable.

#### List of configurations

Be sure to close the launcher before doing any changes, or they might be overwritten.

 * `server`: `global` for the international game version, `cn` for the Chinese version.
     * Repeat this change after a launcher start & close if it was not applied.
 * `folders`
     * `prefix`: Path to the WINEPREFIX directory.
         * Defaults to `<LAUNCHER>/game`.
         * The directory and contents are generated during the game installation.
         * Usually this does not need any adjustment.
     * `game`: Path to the game installation.
         * Defaults to `<LAUNCHER>/game/drive_c/Program Files/XXXX XXXX` (substituted)
         * The directory and contents are generated during the game installation.
         * Modify this setting to use an existing game installation or to specify another installation
           directory (e.g. limited space).
 * TODO: Document all other options

#### Flatpak: Change the installation directory

These commands will create a new directory structure and grant read/write access to the app.
Assign the variable `DST_PATH` to your desired location.

```sh
DST_PATH="/insert/my/new/path/here"

mkdir -p "$DST_PATH/prefix" "$DST_PATH/game" "$DST_PATH/temp"
flatpak override --user com.gitlab.KRypt0n_.an-anime-game-launcher --filesystem="$DST_PATH"
```

Then change the following `config.yaml` settings. Replace `<DST_PATH>` with the same path you already specified above.

```
folders:
  prefix: <DST_PATH>/prefix
  game: <DST_PATH>/game
  temp: <DST_PATH>/temp
```

#### Chinese version

Detected based on locale by default can also be changed manually by adjusting the `server` setting. See above.

#### Command line arguments

 * `--run-game`
    * Skips the launcher and starts the game immediately. This can be used to quickly start the game
      from game managers such as Steam