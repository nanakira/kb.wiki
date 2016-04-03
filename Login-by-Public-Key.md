# Create RSA key (by e.g. Puttygen)
# Store pub key at ~/.ssh/authorized_keys on RasPi
- authorized_keys is FILE, not directory
- In case of Puttygen, pub key must be transformed by ssh-keygen

    ssh-keygen -i -f id_rsa.pub >> .ssh/authorized_keys

# Change permissions
- .ssh -> 700
- authorized_keys -> 600

# Modify sshd_config

    $ sudo /etc/ssh/emacs sshd_config
    ServerKeyBits 1024
    RSAAuthentication yes
    PubkeyAuthentication yes
    AuthorizedKeysFile ~/.ssh/authorized_keys
