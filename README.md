# auto-subs-flatpak
Please following the guidelines to install flatpak prerequistes:
[Install Dependencies](https://docs.flatpak.org/en/latest/first-build.html)

First get the utlities from auto-subs:
```
git clone git@github.com:tmoroney/auto-subs.github
sudo cp ./auto-subs/AutoSubs-App/src-tauri/resources/AutoSubs.lua /opt/resolve/Fusion/Scripts/Utility/
sudo cp ./auto-subs/AutoSubs-App/src-tauri/resources/modules/* ~/.local/share/DaVinciResolve/Fusion/Modules/Lua/
```
You also need to import subtitle-template.drb into DaVinciResolve. You can add it to your media pool or powerbin. It is found in the following location
```
./auto-subs/AutoSubs-App/src-tauri/resources/AutoSubs/subtitle-template.drb
```

Then git clone this repo and use the following command:
```
flatpak-builder --user --install --force-clean build-dir org.autosubs.AutoSubs.yml
```
To run auto subs open DaVinciResolve then go to Workspace -> Scripts -> AutoSubs
