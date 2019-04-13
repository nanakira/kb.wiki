# Create RSA key (by e.g. Puttygen)
# Store pub key at ~/.ssh/authorized_keys on RasPi
authorized_keys is FILE, not directory

    local$ scp [-P port] pubkey user@raspberrypi:

Puttyで鍵生成した場合

    ssh-keygen -i -f id_rsa.pub >> .ssh/authorized_keys

それ以外の場合

    server$ mkdir .ssh
    server$ cat pubkey >> .ssh/authorized_keys


# Change permissions

    $ chmod 700 ~/.ssh
    $ chmod 600 ~/.ssh/authorized_keys

# Modify sshd_config

    $ sudo emacs /etc/ssh/sshd_config
    ServerKeyBits 1024
    RSAAuthentication yes
    PubkeyAuthentication yes
    AuthorizedKeysFile ~/.ssh/authorized_keys
