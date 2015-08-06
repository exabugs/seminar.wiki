## ソリューション開発について 丸山

GoogleMapsAPI製品群
 - RoadsAPI : GPSのような暴れたデータを道路データとマッチングする

GoogleMapsAPI プログラミングガイド第３版がでるから。

#### Tips1
有料版が必要なケース
 - 社内限定。ログインが必要なもの。
 - タクシー配車など起業の配達業務、資産管理に関連するアプリ
 - 25,000ページビュー/日以上のアクセスがある場合

 - ストアを経由せずに有償で販売する場合

#### Tips2 有償版のメリット
 - SLA、広告の制御
 - 技術サポート契約、正確なページビュー数等のレポート機能

 - iOS/Androidで同一ライセンスが仕様できる
 - 静的なライブラリ(SDK)が利用できる
 - GooglePlayのClientLibraryが不要

無償版
 - API のバージョンが随時上がっているのでバグがでるかも

#### Tips3
 - 日本語化 二重表記を避けて北方四島や竹島を日本固有の名称で表記

http://goo.gl/bnx6TI

```&amp;language=ja&region=JP```

#### Tips4
広告を消す、高速道路を消す など、スタイルマップで変更できる。SNAZZY MAP
poi.business
visibility:off

#### Tips5
 - jsライブラリをダウンロードしたカズ

無償版は地図を表示した回数
 - 2レイヤなら2になる。

Checker
http://goo.gl/WZBRSw

http://kahoot.it
