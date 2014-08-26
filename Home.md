調べたもの、知った単語などを雑多にメモるためのwiki

# Dev(General)
## コードレビュー７つの秘訣

1. レビューの観点を明確にすること
2. 我が身に返ることを恐れずに指摘すること
3. 何故悪いコードなのかを論理的に説明すること
4. 良いコードについて共通認識を持つこと
5. 小さい単位でレビューを繰り返すこと
6. 指摘は素直な気持ちで受け入れること
7. 指摘は人格否定でないことを理解すること

# Tool
## Ruby
### gemエラー
build toolが必要とか言われるときはDevKitを入れる。gemでとってくるファイルがRubyでなくCで書かれてるとき、ビルドする必要があるので、gem用に用意されたDevKitを入れとくのがよい。  
[「はじめてのRuby on Rails3」サポートページ「DevKitの使い方」](http://supportdoc.net/support-ror3/devkit.html)

## GitHub
### プロクシを通して使う
~~~
$ git config --global http.proxy http://proxy.example.com:8080
$ git config --global https.proxy http://proxy.example.com:8080
$ git config --global url."https://".insteadOf git://
~~~

### configを見る/編集する
~~~
$ git config --list
$ git config -e --global
~~~

## Sublime Text 3

- 矩形選択
  Ctrl + Alt + UP/DOWN
- アウトライン

## TweetDeck
### 中華文字の解消
C:\Program Files\Twitter\TweetDeck\locales\en-US.pak  
をリネームして再起動

# Web

## Jekyll
静的サイトジェネレータ。Markdown使える。

## Octopress
blogを作るためのJekyllフレームワーク。  
参考: [Markdownで書いてGitで管理するブログ「Octopress」の始め方](http://tantant.jp/blog/Octopress/installing-octopress/)