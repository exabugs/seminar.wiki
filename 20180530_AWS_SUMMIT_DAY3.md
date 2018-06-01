## まとめ
 - Fargate 高いかも。普段はスポットインスタンスで。
 - バッチ実行など確実に起動して終了までターミネートされたくないジョブだけ、Fargate にする。
 - じゃあ、AWS Batch とどう違う？

## Keynote

 - Cloud9
 - X-Ray
 - 機械学習

PushPlay スポーツ チームのメンバーの動きを評価

 - SageMaker
 - Jupitor Notebook
 - SageMaker 今日から東京リージョンで利用可能

#### delay
レシピ提供サイト
K-Means
協調フィルタリング

バッチシステムと推論のエンドポイント

 - Amazon SageMaker
 - DeepLens
 - ML.aws

### データベース
 - Aurora

 - Multi-Master Preview. 2018 マルチリージョン
 - Aurora Serverless Preview.

### ストレージ
 - S3
 - Glue, ETL

 - Kibana -> QuickSight 今週から東京リージョンで

 - S3 Select / Glacier Select

### Well-Architected Framework
進化ができるアーキテクチャ。プロバイダについていけること
AWS の恩恵を受ける
その後に開発する場合にも役立つ

セキュリティテストは常時
セキュリティは皆の仕事
技術革新のペースに保護のペースが追いつくこと。自動化を通じて。
 - CloudTrail
 - Config Rules

 - AWS SecretsManager 秘密鍵のローテート管理、取得。秘密鍵の保護と監査。

### Compute
 - コンテナ
 - ECS
 - Fargate 7月から東京リージョンで！

## AWS コンテナ管理

###コンテナ管理に必要となるもの
#### メリット
 - パッケージング
 - 配布
 - イミュータブルインフラストラクチャ

アプリケーション開発に集中したい

サービスディスカバリ
ROute53, ALB
ロギングとモニタリング
Awslogs Cloudwatch
セキュリティ
スケジューリング

### サービスディスカバリ
サービス同士が疎結合になるように構成するのがベストプラクティス
生存時間が短いコンテナを利用する環境では、各サービス自身が接続先を見つける必要がある

Application Load Balancer との連携
Amazon ECS Service Discovery の利用

実現パターン１
ALB をバックエンドにする
実現パターン２
Amazon ECS Service Discovery (東京リージョンはまだ)

### ロギングとモニタリング
 - ログは標準出力に出力することがベストプラクティス
　（ログをどう処理するかは実行環境によって異なるから）
 - ECS クラスタ全体としての状況を確認することが重要

モニタリングの基本は Cloud Watch
awslogs を利用すれば、標準出力は CLoudWatch Logs に出力される

awslogs をイベントトリガーとして使う

ログがファイル出力される場合の対応パターン
１つのタスク内に２種類のコンテナを定義する
ロギングコンテナ
一時共有ボリュームにログを出力、ロギングコンテナが転送する
サイドカー構成 という名前

EventStream  によるイベント検知

Task State Change Event
Container Instance Change Event

Event 通知の到達性は少なくとも１回

### セキュリティ
アクセス権限の考え方
クラスターに対する権限
アプリケーションの権限
タスク管理に関する権限

タスクに関する権限
 - タスク単位でロールを割り当て
 - タスク単位でセキュリティグループを割り当て
EC2インスタンスと同じ考え方

コンテナにどうやってパスワードを渡すか。
ParameterStore or SecretsManager

スケジューリングとタスクプレースメント
コンテナインスタンスのスケーリング
タスクのスケーリング

TargetTracking を利用したオートスケーリング

タスクの配置を管理するには
リソースがあるか。
タスク配置の実現例
新しいAMIに配置する。ロールアウト
１ホスト１コンテナ
DistinctInstance

## Media Service 動画コンテンツの価値向上
動画価値を自動的に高める

シーンや出演者などでコンテンツを探す
再利用を容易に。
→機械学習を使って、内包する情報を抽出する

Rekognition
Lambda
Elemental MediaCOnvert

### Rekognition
動画認識機能、有名人検索
人物追跡
リアルタイムストリーミング

コンテンツ内に、誰がいつ写っているか。
メタ情報を元に、ハイライトシーンのクリッピング
８GB以下

ファイルとライブストリーム
AWS MediaConvert
AWS MediaLive

MediaConvert
フルマネージド トランスコードサービス
利用量課金
MediaLive
ライブエンコード

コンテンツ索引とメタデータ生成

## NoSQL on AWS の勘所
キーバリューストア
カラム志向
ドキュメント志向
グラフ志向

どこまでもスケールしたい
程レイテンシ、高スループット

DynamoDB
ElastiCache
Neptune

SPARQL Gremlin
TinkerPop W3C RDF

連結データ
ソーシャルネットワーク
レストランのレコメンデーション
不正取引の検出

キャッシング、セッション情報、データベースアクセスのキャッシュ、
IoTソリューション、センサデータ、

ホットとコールドでテーブルを分けるパターン

　行人坂.tech


## AppSync
### GraphQL
 - API用のクエリ言語であり、ランタイムである。
 - クライアントがサーバから取得、変更、購読できるようにするためのデータ言語です
   query mutation subscription

### REST API
 - ドキュメント管理が面倒
 - 利用方法を理解するのがたいへん
 - オーバーフェッチ: 余計なデータ
 - アンダーフェッチ: 複数のAPIコールが必要
 - せっかくリアクティブなのに、、、

 - インタフェースがクリーンになる
 - 通信オーバーヘッドが削減
 - API ドキュメント自動生成

 - 型指定されたスキーマ
 - クライアントからのレスポンス形式の指定
 - サブスクリプションを利用したリアルタイム処理

AppSync のサブスクリプションでは、MQTT over WebSocket

フルマネージド
スケールする

AWS App Sync Client (SDK)
Data Source
Identity: Key or IAM or Cognito
GraphQL Proxy リアルタイム、オフライン、コンフリクト ,アクセスコントロール
Operation
Action
Resolver

## ApolloProvider
aws-sample photo sample

## Perfomance Management
 - CPU, Memory, IOPS, Latency
 - アプリケーションレイヤのレイテンシやスループット
 - 業務の効率度合い、課金額、ビジネス的な命題、コンバージョンレート、データ分析、

## パフォーマンスを向上、低下させる要因
 - 社会的な要因
 - 負荷の増加
 - 依存するサービスのトラブルや変更
 - システムの変更、エントロピーの増大
 - インフラストラクチャのトラブル
 - スケールアウト、イン、などの変更

Everything fails all the time.

All errors will plus/minus three statements of the place where you last changed the program.

アプリケーションのメトリクスを監視
アプリケーションの重要処理をロギング
シンセティックトラフィックによる外形監視
分散トレーシング
デプロイメント・パイプライン

アプリケーションのメトリクス監視
Cloudwatch Custom Metrics
UDP daemon (localhost UDP) にデータを投げるだけ。

アプリケーションの重要処理をロギング
Cloudwatch logs agent

シンセティックトラフィックによる外形監視
CloudWatch Events Lambda Function を起動して、状態を監視して、記録する。

分散トレーシング
連携し合うマイクロサービス間のサービスを把握する
X-Ray 分散トレーシングサービス

Trace - Ssgment - subsegment

x-ray daemon にアプリから投げる

デプロイメントパイプライン
アプリケーションレイヤで起きた問題はアプリケーションのレイヤで。
CI/CDパイプライン

CodeDeploy エージェントを入れる

