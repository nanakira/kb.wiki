# Disable swap

    sudo apt-get autoremove -y dphys-swapfile

# Use tmpfs

    sudo emacs /etc/fstab
    tmpfs           /tmp            tmpfs   defaults,size=64m 0       0
    tmpfs           /var/tmp        tmpfs   defaults,size=32m 0       0
    tmpfs           /var/log        tmpfs   defaults,size=32m 0       0
    tmpfs           /var/www/mrtg   tmpfs   defaults,size=2m 0       0
