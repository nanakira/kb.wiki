# Install

    $ sudo apt install wireshark

一般ユーザでも使用可能にするため、/usr/bin/dumpcap のアクセス権をつける。
wireshark グループに追加。

    $ sudo gpasswd -a username wireshark

    $ newgrp wireshark
