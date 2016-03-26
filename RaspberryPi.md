# Initial setting
## Install

1. Download Raspbian binary
2. Format SD card by SD formatter
3. Copy Raspbian image by DD for Windows

## Connect via ssh

    ping raspberrypi.local
    ssh XXX.XXX.XXX.XXX

Default user: pi password: raspberry

## Change root password

    sudo passwd root

## Create user

    sudo adduser xxxx

## Add rights to newuser

    groups pi
    sudo usermod -G pi,adm,dialout,cdrom,sudo,audio,video,plugdev,games,users,netdev,input,spi,gpio newuser

## Delete user pi

    userdel -r pi

