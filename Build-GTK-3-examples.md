# Build on Linux

#### Install libVLC

See installation instructions at https://github.com/adrg/libvlc-go/wiki/Install-on-Linux.

#### Install GTK 3

See installation instructions at https://github.com/gotk3/gotk3/wiki/Installing-on-Linux.

#### Download and run example

```bash
go get
go build
```

# Build on Windows

#### Install libVLC

See installation instructions at https://github.com/adrg/libvlc-go/wiki/Install-on-Windows.

#### Install GTK 3

Download and install [MSYS2 package manager](https://www.msys2.org) to the default location.

![MSYS2 package manager download](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/gtk3-examples-wiki/msys0.jpg)

Open `MSYS` shell and install [MinGW-W64](https://mingw-w64.org/doku.php), [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config) and [GTK 3](https://www.gtk.org).

```bash
pacman --noconfirm --needed -Sy bash pacman pacman-mirrors
pacman --noconfirm -Su
pacman --noconfirm -S mingw-w64-x86_64-gcc mingw64/mingw-w64-x86_64-pkg-config mingw-w64-x86_64-gtk3
```

![MSYS2 install dependencies](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/gtk3-examples-wiki/msys1.jpg)

Apply a workaround for a bug that is currently present in the `GDK` package config file. This is a no-op if the bug has been fixed already.
```bash
bash -c "sed -i -e 's/-Wl,-luuid/-luuid/g' C:/msys64/mingw64/lib/pkgconfig/gdk-3.0.pc"
```

![MSYS2 GDK workaround](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/gtk3-examples-wiki/msys2.jpg)

Optionally, install [Glade](https://glade.gnome.org), a GUI designer for GTK interfaces. It exports XML files which can be imported in your code by using a [GTK builder](https://godoc.org/github.com/gotk3/gotk3/gtk#Builder) instance.

```bash
pacman -S mingw-w64-x86_64-glade
```

Add `MSYS2` binary paths to your `PATH` environment variable.
```batch
C:\msys64\mingw64\bin
C:\msys64\usr\bin
```

![Add MSYS2 binary paths to PATH environment variable](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/gtk3-examples-wiki/gtk-env.jpg)

See full installation instructions at https://github.com/gotk3/gotk3/wiki/Installing-on-Windows.

#### Download and run example in `CMD`

```batch
go get
set CGO_LDFLAGS=-L{your-libvlc-sdk-path}
set CGO_CFLAGS=-I{your-libvlc-sdk-path}\include
go build
```

In this example, the location of the `libVLC` SDK files is `C:\libvlc`.
![Set environment variables](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/libvlc-go/libvlc-windows-install-wiki/step5.png)

# Build on macOS

#### Install libVLC

See installation instructions at https://github.com/adrg/libvlc-go/wiki/Install-on-macOS.

#### Install GTK 3

See installation instructions at https://github.com/gotk3/gotk3/wiki/Installing-on-macOS.

#### Download and run example

```bash
go get
go build
```