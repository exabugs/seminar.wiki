# SERVERLESS
タグ:cmdevio

司会：クラスメソッド 深澤

## What is Serverless Computing
AWS西谷

### AWS コンピュートサービス
EC2
ECS : サーバを自分で構成して実行したい、アプリケーションの構成を制御したい。
Lambda : 必要なときだけコードを実行したい

### 使いドコロ
Real-time File Processing
 - イメージのサムネイルやビデオの変換
 - ドキュメントのインデックス化
 - ログの処理
 - メディア・コンテンツのバリデーション
 - PDF 透かしの埋め込み処理

Real-time Stream Processing
 - クライアントのアクティビティトラッキング
 - クリックストリーム分析
 - メトリクス生成
 - データクレンジング
 - ログフィルタリング
 - インデクシング
 - デバイスデータのテレメトリと測定

Extract, Transform and Load
 - DynamoDB
 - データバリデーション
 - バックアップ
 - 分析

Serverless Web and Mobile Application
 - 静的コンテンツ S3
 - 動的コンテンツ Lambda
 - HTTPアクセス API Gateway
 - NoSQL データ・ストレージ DynamoDB

新しいアプリケーションエコシステム
 - Alexa + Slack = Serverless bot!!

 - Real-Time Message Handling
 - Audit CloudTrail Activity : CloudTrail→S3→Lambda→SNS/IAM 監査ログの中身を見る
 - CloudWatch Alarm→SNS→Lambda→EC2操作

Forward AWS Events

Deploy Lambda FUnction
 - Github → Amazon SNS → Lambda → デプロイ

## 事例

### VidRoll
ターゲット広告配信
ITインフラではなくビジネスへのフォーカスが必要

APIGateway経由でLambdaを実行
動画のリアルタイム変換

### Play On Sports
高校生のスポーツライブ放送サービス

### easy ten
1200 000+ ダウンロード
単語学習アプリ
課題
 - モノリシックなアプリを複数のEC2で
 - 複雑なデプロイ。
 - スケーラビリティ
Cognito

Recomendation エンジン

日本
 - Cannon
   プリントサービス
 - 岡三オンライン証券
   注文管理 APIGW + Lambda
 - RECRUIT
   ユーザ操作とリコメンドを紐付ける

Serverlessなシステムに関するアーキテクチャ相談
8/19 45分 1コマ/7コマ

## Lambda と API Gateway の管理
 - クラスメソッド諏訪

サーバレスアーキテクチャの管理方法を作るものに合わせて適切に選定できるようにする

### 1 サーバレスの役割

フロントエンドでは
 - モバイルアプリとの通信、データの取得や登録
 - Cognito + APIGW + Lambda

バックエンド
 - SNS + Lambda
 - S3 + Lambda

 - Cognito User Pools + Lambda
 - CloudFormation の Lambda-backend カスタムリソース

### 2 管理方法の選定のコツ
 - API Gateway との併用
 - 他のリソースの管理
 - ロールバック
 - 使い回し
    - 汎用的にする必要性は？
    - 設定値は実行時パラメータ？
    - 環境変数は必要か？

### 3 管理ツール６種類使い比べ
 - AWS CloudFormation
   - 実行時パラメータを定義できる
   - 依存関係が定義できる
   - 他のAWSリソースと一緒に管理できる
   - Lambdaの作成と設定
   - ソースコードをインラインで記述することもできる
   - イベントソースをStreamに指定できる
 - Serverless
   - フロントエンドとしてのサーバレスアーキテクチャを管理する
   - 環境変数やメタデータを独自形式で管理
   - 必要なIAMもまとめて管理
   - サンプルやプラグインが充実
 - Apex
   - Lambdaに特化した管理ツール
   - Lambdaファンクションの ビルド/デプロイ/管理が行える
 - Gulp + node-aws-lambda
   - node.jsで動くタスクランナー
   - Gulp管理していれば導入コストは小さい
 - Swagger hub
   - Swagger : REST API を定義するオープンソース
   - Swagger の サービス
 - Chalice
   - awslabs で公開されている
   - Python 限定
 - Flourish
   - AWS が支援する OSS プロジェクト

## 実際に使う Cognito Userpools

### Serveless と Cognito
イベントをトリガーに実行される非常駐型プロセス
EC2無しで簡単なプログラムを運用したい
運用の手間、お金の節約

### Cognito User Pools
アプリケーションの認証・認可をサポートするマネージド・サービス

 - Cognito Identity
   - User Pools
   - Federated Identity

 - Cognito Sync

 Identity
   - 外部で認証されたユーザに対して機能を提供する
   - Federated Identity
      - 外部の認証サービスからの名寄せ
      - 匿名ユーザとしての認証も可能
      - 複数のIdentity Provider を一つのIdentity としてマージできる
   - STS
      - AWS へのアクセスキーを安全に発行する
      - AssumeRoleやConditionなど、IAMとの連携
 
 Cognito Sync
  - ユーザデータの同期機能を提供
  - SyncStore
     - KVS のように使えるデータストア
     - SDK 支援が充実。ローカルストレージとの連携も簡単
  - Congito Streams
     - Syncイベントを受信してKinesis
  - Congito Lambda

### User Pools
 - AWS が提供する Identity Provider
 - ユーザの登録管理、認証を行う
 - パスワードや MFA, 確認メールの送信など一般的なWebサービスに必要な認証機能を一通り持っている

### User Pools の機能
 - ユーザ登録, MFA, パスワードポリシー
 - 独自のアトリビュートを設定できる
 - 登録時、一時的な認証コードを発行することで有効な宛先であることを確認
 - メッセージのテンプレートも編集可能
 - デバイストラッキング
   - 同一状態が複数デバイスの状態を維持できる
   - 有効にすると、初回ログイン時にトラッキング用途のトークンが発行される
   - トラッキング端末はMFAをスキップすることも可能
   - 管理者は デバイスリスト を取得できる
   - Global sign-out や管理者権限でのsign-out もできる
 - App
   - 非認証ユーザがログインやパスワード再発行などのAPIを実行するためのエンティティ
   - プラットフォームごとなど、複数作成可能
 - Trigger
   - 所定のイベントをトリガーにしてLambdaの実行が可能
 - Cognito Identity 連携
   - Federated Identity のプロバイダになることができる
 - API gateway　連携



### Cognito を実際に使うために
  - ポリシー変数
  - IAM の Condition節に変数を記載
  - OIDC   (Google, Salesforceなど)
  - SAML も使えるように鳴った

  - 大量リクエストAPIの制限