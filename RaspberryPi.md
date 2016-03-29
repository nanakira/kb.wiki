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

## Change SSH port

    sudo nano /etc/ssh/sshd_config
    # Port 22
    Port xxx # (49152-65535)
    PermitRootLogin no # Disable direct login as root

## Update to the latest

    sudo rpi-update
    sudo apt-get update
    sudo apt-get upgrade

## Raspi-config

    sudo raspi-config

- Expand file system
- Change timezone
- Disable camera
- Change host name
- Change memory_split to 16MB (minimum)


# Prolong SD card lifetime

## Disable swap

    sudo apt-get autoremove -y dphys-swapfile

## Use tmpfs

    sudo emacs /etc/fstab
    tmpfs           /tmp            tmpfs   defaults,size=64m 0       0
    tmpfs           /var/tmp        tmpfs   defaults,size=32m 0       0
    tmpfs           /var/log        tmpfs   defaults,size=32m 0       0
    tmpfs           /var/www/mrtg   tmpfs   defaults,size=2m 0       0

# Login by RSA/DSA key

## Create RSA key (by e.g. Puttygen)
## Store pub key at ~/.ssh/authorized_keys on RasPi
- authorized_keys is FILE, not directory
- In case of Puttygen, pub key must be transformed by ssh-keygen

    ssh-keygen -i -f id_rsa.pub >> .ssh/authorized_keys

## Change permissions
- .ssh -> 700
- authorized_keys -> 600

## Modify sshd_config

    $ sudo /etc/ssh/emacs sshd_config
    ServerKeyBits 1024
    RSAAuthentication yes
    PubkeyAuthentication yes
    AuthorizedKeysFile ~/.ssh/authorized_keys


# Connect via Wireless LAN

    $ lsusb

    $ sudo emacs /etc/network/interfaces

    auto wlan0
    allow-hotplug wlan0
    #iface wlan0 inet manual
    iface wlan0 inet dhcp
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

　　　　$ sudo sh -c 'wpa_passphrase SSID PASSPHRASE >> /etc/wpa_supplicant/wpa_supplicant.conf'

Delete raw password commented out

    $ sudo /etc/init.d/networking restart
    $ ifconfig