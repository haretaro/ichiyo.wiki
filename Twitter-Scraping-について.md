# TwitterScraping.py / TwitterScraping_countOnly.py

解説を加えたいです。

## 使用方法
主にbeautifulsoupとseleniumを入れれば動くはずです。

足りない場合は適宜インストールしてください。

実行方法はpythonプログラムと同様です。

保存したフォルダに移動してpython TwitterScraping.pyです。

--helpコマンドで確認できますが、word、開始日、終了日が引数に必要です
。
> python TwitterScraping.py word 2016-04-03 2016-04-04


***
##countOnly版について

Windowsではエンコードの問題より、テキストデータの保存ができませんでした。

代わりに、ツィート数を取得するプログラムを作成しました。
本プロジェクトでは（現在）ツィート数のみを使用するため、優先して機能が追加されています。

使用方法は通常版と変わりません。

***

## TwitterScraping.pyをChromeで動かす方法

デフォルトではFirefoxですが、Chromeでも動かせます。

Chromeを使用する場合には下記URLよりwebdriverファイルをDLする必要があります。

[Chrome webdriver](https://sites.google.com/a/chromium.org/chromedriver/downloads)

使用するOSに応じてDLするファイルが異なります。

1. URLより、Latest Release のChromeDriverをDLする
2. 解凍してTwitterScraping.pyと同じフォルダにいれる
3. TwitterScraping.py にコマンド -b Chrome もしくは、-b chrome を指定して実行する

確認環境
Ubuntu15.10 64bit python2 ChromeDriver2.22 Chrome 50.0.2661.86

(CountOnly版)

Windows10 64bit

***

###バグについて

現在再現性あるか不明ですが、FireFoxにて使用していると、読み込みができないという問題がある模様です。

クロームでは現在おきていません。

