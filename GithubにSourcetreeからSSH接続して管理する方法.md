# GithubにSourcetreeからSSH接続して管理する方法

Sourcetreeをインストールして、gitを操作する際に、プロトコル：HTTPSでのアカウント認証ではプッシュの際にエラーとなってしまったので、SSH接続にて管理する方法を実施しました。
表示されたエラーメッセージの記録は残していなかったのですが、error 403の認証拒否のエラーです。

**環境**

PC:MacBook Air(M1 チップ)

OS:Ventura 13.2.1

**SSH接続の流れ**
1. SSHキーを作成する
2. 作成したSSHキーをGitHubに登録する
3. リポジトリをクローンして、プッシュできるか確認する

## 1. SSHキーを作成する
ターミナルを開いて、SSHキー作成のコマンドである以下を入力して実行する。

`ssh-keygen -t ed25519`

他にもSSHキー作成のコマンドは複数あり、どれでも同じようにできるはずです。

コマンドを実行すると、SSHキーの保存先を聞かれます。

そのままEnterキーを押すと、SSHキー作成コマンドを実行した際のディレクトリ内の.sshディレクトリ内に、id_ed25519ファイルが作成されます。

id_以降の文字列は実行したコマンドにより変わります。

今回は変更せずに、そのままEnterを押しました。



次に、パスワードを聞かれます。
こちらも特に入力せず、Enterを押しても問題ありません。
次にパスワードの再入力を求められます。
パスワード入力した場合は再入力、入力していない場合は、そのままEnterを押します。
今回はパスワードは入力せずに、Enterを押して進めました。

すると、先ほど指定したディレクトリ内に、以下の2つのファイルが作成されます。
* id_ed25519
* id_ed25519.pub

また、作成したキーのイメージが表示されます。

~~~
The key's randomart image is:

+--[ED25519 256]--+
|  . .o o. . . ...|
| . . +=.+  * ...o|
|-----------------|
|-----------------|
|-------省略-------|
|-----------------|
|-----------------|
| = +          .  |
|  . .            |
+----[SHA256]-----+
~~~

これで、SSHキーの作成は完了です。

## 2. 作成したSSHキーをGitHubに登録する
次に、作成したSSHキーを使えるように、GitHubアカウントに追加します。

公開鍵の方を、追加するためにコピーしておきます。

ターミナルで、以下を実行します。
`cat ~/.ssh/id_ed25519.pub`

すると、以下のように表示されるので、ssh-ed25519 以降の文字列をコピーしておきます。

`ssh-ed25519 -----------------------省略---------------------------------`

GitHubにアクセスして、Setting画面を表示します。
右上の自分のアイコンをクリック、表示された中から「Setting」を選択します。

<img width="800" alt="アイコンのメニュー" src="https://user-images.githubusercontent.com/116419460/224533349-84d588c6-9226-4257-852b-7f2797f70e85.png">


Setting画面の、左側に表示されている🔑SSH and GPG keysをクリックします。

<img width="800" alt="Setting画面" src="https://user-images.githubusercontent.com/116419460/224533342-c6851a13-9e0d-4759-9122-ca9fec2fa6cb.png">



SSH and GPG keysの画面では一番上に表示されている、SSH Keys の右側に表示されている緑色のボタン「New SSH Key」をクリックします。

titleとkeyを入力するボックスが表示されるので、titleにはSSHキーを作成したPCがわかるような名前を、keyにはターミナルからコピーした文字列を入力します。

入力したら、下に表示されている「Add SSH key」の緑色のボタンをクリックします。

これで、SSHキーの登録作業は終了です。

## 3. リポジトリをクローンして、プッシュできるか確認する
最後に、Sourcetreeから管理できるようになったか、確認します。

GitHubのリポジトリにアクセスし、SSHを選択して、アドレスをコピーします。
<img width="800" alt="リポジトリのクローン" src="https://user-images.githubusercontent.com/116419460/224533098-2ad3600e-b355-47a1-9885-2bc1fd5ef85c.png">


コピーしたら、Sourcetreeの操作に移ります。

Sourcetreeのローカルの画面で「新規...」をクリックし、「URLからクローン」をクリックします。

<img width="486" alt="URLからクローン" src="https://user-images.githubusercontent.com/116419460/224533563-25c15375-625c-4ed7-b26b-5e4f3949fdf4.png">

表示された画面に、先ほどコピーしたアドレスを入力、保存先を指定したら、クローンをクリックします。
<img width="521" alt="リポジトリをクローン" src="https://user-images.githubusercontent.com/116419460/224533689-4c40b5fc-aa64-4df4-bb29-0f7b0bd937d8.png">

ローカルの画面に、クローンしたリポジトリが表示されたら、クローン完了です。

**こちらもご参照ください。**

[gitを操作する　#レポジトリをクローンする](https://github.com/ichikawa-programming-circle/rensyu/wiki/gitを操作する#レポジトリをクローンする)


最後に、プッシュできるか確認します。
この方法は、既に記載があるので、以下をご参照ください。

[gitを操作する　#ファイルの変更をコミットプッシュする](https://github.com/ichikawa-programming-circle/rensyu/wiki/gitを操作する#ファイルの変更をコミットプッシュする)

## 参考
今回の作業は、以下も参考にして実施しました。（2023/3/4）

* [GitHubにSSH接続する方法！（キーの作成からpushまで解説）](https://codelikes.com/github-ssh-connection/)
* [新しい SSH キーを生成して ssh-agent に追加する](https://docs.github.com/ja/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [GitHub アカウントへの新しい SSH キーの追加](https://docs.github.com/ja/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
