# Install

    $ sudo apt install wireshark

一般ユーザでも使用可能にするため、/usr/bin/dumpcap のアクセス権をつける。
wireshark グループに追加。

    $ sudo gpasswd -a username wireshark

グループ追加はログオフ後有効。terminal 内で即有効にするには

    $ newgrp wireshark
