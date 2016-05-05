# $profile の場所の確認
~~~
> echo $profile
~~~
# $profile の再読み込み
~~~
> . $profile
~~~

# alias

C:\Users(UserName)\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1 に
~~~
Set-Alias subl "C:\Program Files\Sublime Text 3\sublime_text.exe"
~~~
~~~
> alias
~~~
でエイリアスの一覧表示

# Directory short cut
$profile に
~~~
$temp = "C:\temp"
~~~

# Root に移動
~~~
cd /
~~~

# 画面クリア
~~~
> Clear-Host
~~~
or
~~~
> cls
~~~
