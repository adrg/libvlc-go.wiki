## Install pre-built binaries

Download and run [MinGW-W64](https://mingw-w64.org/doku.php/download/mingw-builds) installer.
Make sure to select the correct architecture.

![MinGW-W64 install](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/mingw-windows-install/mingw64-install.jpg)

## Install using MSYS2 package manager

Download and install [MSYS2 package manager](https://www.msys2.org) to the default location.

![MSYS2 package manager download](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/gtk3-examples-wiki/msys0.jpg)

Open `MSYS` shell and install [MinGW-W64](https://mingw-w64.org/doku.php).

```bash
pacman --noconfirm --needed -Sy bash pacman pacman-mirrors
pacman --noconfirm -Su
pacman --noconfirm -S mingw-w64-x86_64-gcc
```

![MSYS2 install MinGW-W64](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/mingw-windows-install/msys-mingw-install.jpg)

Add `MSYS2` binary paths to your `PATH` environment variable.
```batch
C:\msys64\mingw64\bin
C:\msys64\usr\bin
```

![Add MSYS2 binary paths to PATH environment variable](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/gtk3-examples-wiki/gtk-env.jpg)