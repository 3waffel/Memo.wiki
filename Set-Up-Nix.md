## NixOS
Get [NixOS on WSL2](https://github.com/nix-community/NixOS-WSL)  
```
wsl --import NixOS .\NixOS\ nixos-wsl-installer.tar.gz --version 2
```
[NixOS Cheatsheet](https://nixos.wiki/wiki/Cheatsheet)  

### Bootstrapping
In case `git` is not installed by default.
```
nix-shell -p git
```

### Install `home-manager`
```
nix-channel --add https://github.com/nix-community/home-manager/archive/master.tar.gz home-manager
nix-channel --update
nix-shell '<home-manager>' -A install
```

### Enable VSCode Support
[nixos-vscode-server](https://github.com/msteen/nixos-vscode-server)

### Desktop
WSL on Windows10 doesn't support `Wayland` by default. You may need to try 
[this](https://www.kdab.com/wayland-on-windows/).  
WSLg, which is for Windows11, comes with Wayland out of the box.   

Or use `X11` instead: [`I3`](https://nixos.wiki/wiki/I3) with 
[`Xfce`](https://nixos.wiki/wiki/Xfce#Using_as_a_desktop_manager_and_not_a_window_manager)

### Troubleshooting
+ `<home-manager/nixos>` missing issue  
```
sudo --preserve-env nixos-rebuild switch
```

+ `NetworkManager-wait-online.service` fails  
```
systemd.services.NetworkManager-wait-online.enable = false;
```

+ `gnome` display  

  * Set `DISPLAY` env, then set up X Server to [access applications from WSL](https://github.com/microsoft/WSL/issues/4793)  
```
export DISPLAY=`awk '/nameserver / {print $2; exit}' /etc/resolv.conf`:0 
```

## Non-NixOS
