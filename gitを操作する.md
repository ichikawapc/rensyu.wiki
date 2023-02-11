# gitを操作する
このページではgitを使って、自分のPC上でファイルを編集する方法を紹介します。

## Sourcetreeのインストール
gitを自分のPC上で操作するソフトはいろいろありますが、今回はSourcetreeを使った方法を紹介します。
まず、こちら https://www.sourcetreeapp.com/ からSourcetreeのインストーラをダウンロードして、インストールします。

インストールを始めるとまずこの画面が出ます。この処理はスキップで大丈夫です。

<img width=512 alt="sourcetree0" src="images/sourcetree0.png">
<br/>
<br/>

Mercurialは今回必要ないのでチェックを外して次に進みます。

<img width=512 alt="sourcetree1" src="images/sourcetree1.png">
<br/>
<br/>

githubアカウントのユーザネームとemailアドレスを入力して次に進みます。
もし、自分が使っているemailアドレスを公開したくない場合は、noreplyメールアドレスを入力します。noreplyメールアドレスは以下の手順で確認できます。

github上で右上のユーザアイコンをクリック > Settingsをクリック > 左サイドのEmailsをクリック > Primary email addressにある"数字+ユーザネーム@users.noreply.github.com"を確認

<img width=512 alt="sourcetree2" src="images/sourcetree2.png">
<br/>
<br/>

SSHキーの読み込みは「いいえ」を選び、インストール完了です。

<img width=256 alt="sourcetree3" src="images/sourcetree3.png">
<br/>
<br/>

## レポジトリをクローンする
githubのレポジトリにあるファイルを自分のPCに取り込みます。この処理の事を**クローン**と呼びます。
今回は市川プログラミングサークルのrensyuレポジトリをクローンします。

まず、github上で緑色のCodeボタンを押して、赤枠のURLをコピーします。

<img width=512 alt="clone0" src="images/clone0.png">
<br/>
<br/>

次にSourcetreeを起動してCloneのウインドウを開きます。
各欄に以下の情報を入力し、クローンボタンを押します。

- 元パス/URL: コピーしたURL (https://github.com/ichikawa-programming-circle/rensyu.git)
- 保存先のパス: 自分のPC上でファイルを取り込む場所 (C:/Users/ユーザネーム/Documents/github/ichikawa-programming-circle/rensyu など)
- 名前: フォルダ名 (rensyu など)

<img width=512 alt="clone0" src="images/clone1.png">
<br/>
<br/>

指定したパスにファイルが取り込めていたらクローン成功です。自分のPC上でファイルの編集ができるようになります。
<br/>
<br/>

## ファイルの変更をコミット/プッシュする
ファイルを編集したら、まずその変更を**コミット**します。コミットとはgitに変更を記録することです。

ファイルに変更を加えると、Sourcetree上でどのファイルが変更されたか確認できます。また、右側のウインドウでファイル内の変更点も確認できるので、コミット前に自分の変更を見直すときに活用してください。

<img width=512 alt="commit0" src="images/commit0.png">
<br/>
<br/>

コミットするにはまずコミットしたいファイルの横にある"+"マークを押してステージします。ステージするとファイルが上のウインドウに移動します。

<img width=512 alt="commit1" src="images/commit1.png">
<br/>
<br/>

この状態で左上のコミットをクリックすることで、コメントを入れるウインドウが開きます。コメントには今回の変更の説明を入れて、右下のコミットボタンを押すことでコミットが完了します。

<img width=512 alt="commit2" src="images/commit2.png">
<br/>
<br/>

コミットしたら最後に**プッシュ**します。プッシュをすることで、コミットした変更をgithub上へ反映することが出来ます。

プッシュは左上のプッシュをクリックして、開いたウインドウのプッシュボタンを押すことで行う事ができます。

<img width=512 alt="push0" src="images/push0.png">
<br/>
<br/>

もしプッシュしたときに以下のようなエラーが出る場合は先にプルする必要があるかもしれません。プルについては次の章を参照してください。

<img width=512 alt="push_error" src="images/push_error.png">
<br/>
<br/>

## github上の変更をプルする
github上の変更を自分のPCに取り込むことを**プル**と呼びます。

例えば、他のユーザがgithub上にコミットをプッシュした場合、githubと自分のPCでファイルの差異がでます。そこでプルすることでgithubと自分のPCでファイルの状態をそろえることができます。

プルが必要な時はSourcetree上で数字のマークが出るので、その時はプルしましょう。

<img width=512 alt="pull0" src="images/pull0.png">