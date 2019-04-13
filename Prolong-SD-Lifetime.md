# Disable swap

    $ sudo swapoff --all
    $ sudo systemctl stop dphys-swapfile
    $ sudo systemctl disable dphys-swapfile
    $ systemctl status dphys-swapfile

反映・確認

    $ sudo shutdown -r now
    $ free -h

    $ sudo rm /var/swap

# Use tmpfs

    sudo emacs /etc/fstab
    tmpfs           /tmp            tmpfs   defaults,size=64m 0       0
    tmpfs           /var/tmp        tmpfs   defaults,size=32m 0       0
    tmpfs           /var/log        tmpfs   defaults,size=32m 0       0
    tmpfs           /var/www/mrtg   tmpfs   defaults,size=2m 0       0
