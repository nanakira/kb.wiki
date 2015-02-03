調べたもの、知った単語などを雑多にメモるよ。

# [[Tools]]

- [[Emacs]]
- [[Firefox]]
- [[Sublime Text 3]]

# Dev(General)
## コードレビュー７つの秘訣

1. レビューの観点を明確にすること
2. 我が身に返ることを恐れずに指摘すること
3. 何故悪いコードなのかを論理的に説明すること
4. 良いコードについて共通認識を持つこと
5. 小さい単位でレビューを繰り返すこと
6. 指摘は素直な気持ちで受け入れること
7. 指摘は人格否定でないことを理解すること

# TDD
## cpputest
### インストール

1. cygwin インストール
2. cpputest ダウンロード＆解凍
3. cpputestフォルダで
    ./configure; make; make install


# Web

## Jekyll
静的サイトジェネレータ。Markdown使える。

## Octopress
blogを作るためのJekyllフレームワーク。  
参考: [Markdownで書いてGitで管理するブログ「Octopress」の始め方](http://tantant.jp/blog/Octopress/installing-octopress/)

## Vagrant

    vagrant init chef/centos-6.5

vagrantfile が生成されるので編集

    config.vm.network "private_network", ip: "192.168.33.10"

ここの行頭の # を削除

    vagrant up

