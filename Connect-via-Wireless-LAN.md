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
