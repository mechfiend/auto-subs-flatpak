# auto-subs-flatpak
Please following the guidelines to install flatpak prerequistes:
[Install Dependencies](https://docs.flatpak.org/en/latest/first-build.html)
--0
First get the utlities from auto-subs:
```
git clone git@github.com:tmoroney/auto-subs.github
sudo cp ./auto-subs/AutoSubs-App/src-tauri/resources/AutoSubs.lua /opt/resolve/Fusion/Scripts/Utility/
sudo cp ./auto-subs/AutoSubs-App/src-tauri/resources/modules/* ~/.local/share/DaVinciResolve/Fusion/Modules/Lua/
```
Then git clone this repo and use the following command:
```
flatpak-builder --user --install --force-clean build-dir org.autosubs.AutoSubs.yml
```
To run auto subs open DaVinciResolve then go to Workspace -> Scripts -> AutoSubs
