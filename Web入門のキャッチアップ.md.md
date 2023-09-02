# Web入門のキャッチアップ

##　Htmlファイルの作成

githubにログインした状態で、
https://github.com/ichikawapc/rensyu から「Add file」 → 「Create new file」

<img width="683" alt="スクリーンショット 0005-01-07 19 34 19" src="https://user-images.githubusercontent.com/116368810/211146004-680af6cc-f5b1-48b7-acde-d3c41a7fc72c.png">

ファイル名のところに「<あなたの名前>/test-site/index.html」 と書いて、下の領域に次のhtml内容をコピペします。

```html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="utf-8">
    <title>私の練習ページ</title>
    <link href="styles/style.css" rel="stylesheet" type="text/css">
  </head>
  <body>
    <h1>もじらカッコいい</h1>
    <img src="images/firefox-icon.png" alt="このアイコン画像が見れない人向けのテキストやで">

    <ul>
      <li>項目</li>
    </ul>

    <p></p>

    <p><a href="https://ichikawapc.github.io/website/">市川プログラミングサークル</a>もみてね。</p>
  </body>
</html>
```
下の「Commit new file」ボタンを押して完成。

`https://ichikawapc.github.io/rensyu/<あなたの名前>/test-site/` というURLからアクセスできるようになります。

↑上記のURLをチャットでみんなに報告してあげてください。 [README.md](https://github.com/ichikawapc/rensyu/blob/main/README.md)にも↑リンクを追加しましょう。

## imagesフォルダの作成

↑のindex.htmlをつくったのと同様に「Create new file」からファイル名を「<あなたの名前>/test-site/images/aaa」として「Commit new file」します。(すでに <あなたの名前>/test-site/ にいる場合はファイル名を「images/aaa」としてね)

このようにディレクトリを作成する場合はまず `aaa` のようなダミーファイルを作成しなければなりません。

`https://github.com/ichikawapc/rensyu/<あなたの名前>/test-site/images/` というディレクトリができますので、そこから「Add file」→「Upload file」します。
<img width="391" alt="スクリーンショット 0005-01-07 19 53 35" src="https://user-images.githubusercontent.com/116368810/211146665-bd46bc6a-3881-48ac-bf93-3564a994dd2f.png">

## スタイルシートの追加

同様に「<あなたの名前>/test-site/styles/style.css」というファイルを作ります。内容は↓からコピーしてください。
https://github.com/mdn/beginner-html-site-styled/blob/gh-pages/styles/style.css

