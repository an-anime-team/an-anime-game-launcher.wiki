## Flatpak

### Installing the game in another location
First, create some needed directories: (replace $GAME_PATH with where you want the game)
```
mkdir -p $GAME_PATH/prefix $GAME_PATH/game $GAME_PATH/temp
```
### MangoHud
You will have to install MangoHud Flatpak extension using this command:
```
flatpak install flathub org.freedesktop.Platform.VulkanLayer.MangoHud
```
By default, the MangoHud configuration is stored at `~/.var/app/moe.launcher.an-anime-game-launcher-gtk/config/MangoHud/MangoHud.conf`. To use the config file from the host system instead, run this command:
```
flatpak override --filesystem=xdg-config/MangoHud:ro moe.launcher.an-anime-game-launcher
```
### Gamescope