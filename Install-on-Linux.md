## Debian based distributions

On Debian based distributions (Debian, Ubuntu, Linux Mint etc.), all dependencies can be installed using APT.

```bash
sudo apt-get install libvlc-dev
sudo apt-get install vlc-plugin-base
sudo apt-get install vlc-plugin-video-output
```

If you encounter any issues with the video or audio playback, try installing the `vlc` package as well.

```bash
sudo apt-get install vlc
```

If you need screen recording capabilities, install the `vlc-plugin-access-extra` package.

```bash
sudo apt-get install vlc-plugin-access-extra
```

## RPM based distributions

### Fedora

Download latest `rpmfusion-free-release-stable` RPM from [http://download1.rpmfusion.org/free/fedora](http://download1.rpmfusion.org/free/fedora).

```bash
# Install `rpmfusion-free-release-stable` RPM.
rpm -Uvh rpmfusion-free-release-stable*rpm

# Install `vlc-devel` RPM package.
dnf install vlc-devel
```

### CentOS 8
```bash
dnf --enablerepo=raven-multimedia install vlc-devel
```

### CentOS 7

Download latest `nux-dextop-release` RPM from [http://li.nux.ro/download/nux/dextop/el7/x86_64](http://li.nux.ro/download/nux/dextop/el7/x86_64).

```bash
# Install `nux-dextop-release` RPM.
rpm -Uvh nux-dextop-release*rpm

# Install `vlc-devel` RPM package.
yum install vlc-devel
```

### Other distributions

Search for the `vlc-devel` package on [pkgs.org](https://pkgs.org/search/?q=vlc-devel). Select the newest `vlc-devel` package version available for your operating system. Installation instructions should be available on the package web page.