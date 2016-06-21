# TwitterScraping.py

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

## TwitterScraping.pyをChromeで動かす方法

デフォルトではFirefoxですが、Chromeでも動かせます。

Chromeを使用する場合には下記URLよりwebdriverファイルをDLする必要があります。

[Chrome webdriver](https://sites.google.com/a/chromium.org/chromedriver/downloads)

使用するOSに応じてDLするファイルが異なります。

1. URLより、Latest Release のChromeDriverをDLする
2. 解凍してTwitterScraping.pyと同じフォルダにいれる
3. TwitterScraping.py にコマンド -b Chrome もしくは、-b chrome を指定して実行する

確認環境
Linux15.10 64bit python2 ChromeDriver2.22 Chrome 50.0.2661.86

***



