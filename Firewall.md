# ufw
ufw (uncomplicated fire wall) は iptables の設定をわかりやすくしてくれるラッパー。

# Reference
- [Official](https://wiki.archlinuxjp.org/index.php/Uncomplicated_Firewall)
- [Raspberry Pi 2で遊ぶ：ufwでちょっと簡単にファイアウォール設定 / cozy attic](
https://cozyattic.wordpress.com/2016/01/08/raspberry-pi-2%E3%81%A7%E9%81%8A%E3%81%B6%EF%BC%9Aufw%E3%81%A7%E3%81%A1%E3%82%87%E3%81%A3%E3%81%A8%E7%B0%A1%E5%8D%98%E3%81%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%82%A2%E3%82%A6%E3%82%A9%E3%83%BC%E3%83%AB/)

# Install

    $ sudo apt-get install ufw

# Status

    $ sudo ufw status

# Disable IPv6

    $ sudo emacs /etc/default/ufw
    # IPV6=yes
    IPV6=no

# Create rules

    $ sudo ufw default deny
    $ sudo ufw allow proto tcp from 192.168.10.0/24 to any port 22
    $ sudo ufw allow proto tcp from 192.168.10.0/24 to any port XXXX (ssh port)
    $ sudo ufw allow 8080
    $ sudo ufw allow 8081
    $ sudo ufw allow 80
    $ sudo ufw allow 137/udp
    $ sudo ufw allow 138/udp
    $ sudo ufw allow 139/tcp
    $ sudo ufw allow 445/tcp

## Limit invalid access (6 times in 30 sec)

    $ sudo ufw limit proto tcp from 192.168.10.0/24 to any port 22

