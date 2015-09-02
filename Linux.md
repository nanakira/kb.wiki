# Update
Dash -> コンピューターとオンラインリソースを検索 -> update

# System
## 日本語ディレクトリを英語化
~~~
> env LANGUAGE=C LC_MESSAGES=C xdg-user-dirs-gtk-update
~~~
## Ctrl+Alt+Delete 有効化
~~~
> sudo dpkg-reconfigure keyboard-configuration
~~~
## Japanese team のリポジトリ追加
~~~
$ wget -q https://www.ubuntulinux.jp/ubuntu-ja-archive-keyring.gpg -O- | sudo apt-key add -
$ wget -q https://www.ubuntulinux.jp/ubuntu-jp-ppa-keyring.gpg -O- | sudo apt-key add -
$ sudo wget https://www.ubuntulinux.jp/sources.list.d/trusty.list -O /etc/apt/sources.list.d/ubuntu-ja.list
$ sudo apt-get update
$ sudo apt-get install ubuntu-defaults-ja
~~~

# Dash
## 検索結果の広告を無効化
~~~
> gsettings set com.canonical.Unity.Lenses disabled-scopes "['more_suggestions-amazon.scope', 'more_suggestions-u1ms.scope', 'more_suggestions-populartracks.scope', 'music-musicstore.scope', 'more_suggestions-ebay.scope', 'more_suggestions-ubuntushop.scope', 'more_suggestions-skimlinks.scope']"
~~~

# Workspace
システム設定 -> 外観 -> 挙動 -> ワークスペースを有効にする

# ppa
## ppa の追加
~~~
sudo add-apt-repository ppa:xxxx
sudo apt-get update
~~~

## 登録した ppa の確認
システム設定 -> ソフトウェアとアップデート -> 他のソフトウェア

# Mozc
~~~
$ sudo apt-get install fcitx-mozc fcitx-libs-qt5 fcitx-frontend-qt5
~~~
システム設定 -> 言語サポート -> キーボード入力に使うIMシステム -> Fcitx

# zsh
## Oh-my-zsh
https://github.com/robbyrussell/oh-my-zsh
## 追加
[Zsh 入門者のための超速設定ガイド](http://qiita.com/uasi/items/c4288dd835a65eb9d709)
~~~
# cd した先のディレクトリをディレクトリスタックに追加する
DIRSTACKSIZE=100
setopt auto_pushd

# pushd したとき、ディレクトリがすでにスタックに含まれていればスタックに追加しない
setopt pushd_ignore_dups
~~~

# Firefox
## Backspace で戻るようにする
about:config -> browser.backspace_action = 0
## Smooth scroll
キモいので設定でOFFする

# Kupfer
コマンドラインランチャ

# Clipit
クリップボード拡張

# Java8
~~~
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
~~~

# NodeJS and npm
~~~
$ curl -sL https://deb.nodesource.com/setup | sudo bash -
$ sudo apt-get install nodejs
~~~

# Sublime Text
公式からインストーラ(deb)をダウンロードして実行、ソフトウェアセンターからインストール  
設定ディレクトリはここ (~/.config/sublime-text-3/Packages/User)

# Meld
Diff tool

# Git
~~~
$ sudo apt-get install git
~~~

# heroku
[公式](https://toolbelt.heroku.com/)
~~~
% wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh
~~~

# PostgreSQL
~~~
% sudo apt-get install postgresql
~~~

# Pebble SDK
詳細は[公式](http://sicklylife.at-ninja.jp/memo/ubuntu1404/settings.html#google_chrome)

## Pebble SDK のインストール
ダウンロードして解凍してパス通す
## Pebble ARM toolchain のインストール
ダウンロードして解凍
## python 環境のインストール
1. Install pip and virtualenv:
~~~
$ sudo apt-get install python-pip python2.7-dev
$ sudo pip install virtualenv
~~~
2. Install the Python library dependencies locally:
~~~
$ cd ~/pebble-dev/PebbleSDK-3.2
$ virtualenv --no-site-packages .env
$ source .env/bin/activate
$ pip install -r requirements.txt
$ deactivate
~~~
## Pebble Emulator 依存パッケージのインストール
~~~
$ sudo apt-get install libsdl1.2debian libfdt1 libpixman-1-0
~~~