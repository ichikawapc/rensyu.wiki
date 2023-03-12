Sourcetreeをインストールして、gitを操作する際に、プロトコル：HTTPSでのアカウント認証ではプッシュの際にエラーとなってしまったので、SSH接続にて管理する方法を実施しました。

**環境**

PC:MacBook Air(M1 チップ)

OS:Ventura 13.2.1

**SSH接続の流れ**
1. SSHキーを作成する
2. 作成したSSHキーをGitHubに登録する
3. リポジトリをクローンして、プッシュできるか確認する

# 1. SSHキーを作成する
ターミナルを開いて、SSHキー作成のコマンドである以下を入力して実行する。

`ssh-keygen - t ed25519`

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

# 2. 作成したSSHキーをGitHubに登録する
次に、作成したSSHキーを使えるように、GitHubアカウントに追加します。



# 3. リポジトリをクローンして、プッシュできるか確認する

# 参考
今回、以下も参考にして実施しました。（2023/3/4）

* [GitHubにSSH接続する方法！（キーの作成からpushまで解説）](https://codelikes.com/github-ssh-connection/)
* [新しい SSH キーを生成して ssh-agent に追加する](https://docs.github.com/ja/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [GitHub アカウントへの新しい SSH キーの追加](https://docs.github.com/ja/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
