There are many ways to install Mugshot. If you’re running Ubuntu, you can easily install either the daily or stable (recommended) PPA (instructions below). Otherwise, you can download the source package from the [Mugshot releases page](https://github.com/bluesabre/mugshot/releases).

Following the installation, you will find Mugshot listed in your distribution’s **Settings Manager** → **About Me**.

![Mugshot's "About Me" launcher in the menu](https://screenshots.bluesabre.org/mugshot/docs/mugshot-menu.png)

# Installation Instructions

The following instructions are for installing using the Terminal. If you have a graphical software store such as _GNOME Software_, check there first!

## Debian, Ubuntu, and Derivatives

### Installing from the Repositories
Mugshot is available in the repositories. However, this may not be the latest supported release.

    sudo apt update
    sudo apt install mugshot

### Installing from PPA

#### Stable PPA (Recommended)

    sudo add-apt-repository ppa:mugshot-dev/stable
    sudo apt-get update
    sudo apt-get install mugshot

#### Daily PPA

    sudo add-apt-repository ppa:mugshot-dev/daily
    sudo apt-get update
    sudo apt-get install mugshot

## Gentoo

    emerge --sync
    emerge x11-misc/mugshot

There are a few use flags as well, that can be added to /etc/portage/package.use to enable various features:

    libreoffice - LibreOffice integration
    webcam - Enables webcam capture support
    gnome - GNOME Integration

## From Source

### Build Requirements
 - gir1.2-gtk-3.0
 - python3
 - python3-dbus
 - python3-distutils
 - [python3-distutils-extra](https://launchpad.net/python-distutils-extra)
 - python3-gi
 - python3-pexpect

### Build & Install
    sudo python3 setup.py install
    sudo glib-compile-schemas /usr/share/glib-2.0/schemas

## Other Supported Methods
Please submit a bug report or pull request to include additional methods of installation!