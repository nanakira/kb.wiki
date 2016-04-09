# ufw
ufw (uncomplicated fire wall) は iptables の設定をわかりやすくしてくれるラッパー。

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
