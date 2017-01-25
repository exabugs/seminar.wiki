## Athena
 - S3 のデータの分析が面倒
 - Hadoop は専門知識が必要

標準SQLを使って、 S3 のデータを分析できる

 - サーバレス

使い方
 1. コンソールにログイン
 2. テーブルを作成  
Hive DDL で記述
 3. クエリ実行

- ローディング不要
- CSV/ JSON/ ログ
- ETL 不要
- S3 から直接ストリーム可能
- 標準 SQL を使用

コスト
クエリ課金
- S3 1T バイト $5
- クエリ失敗は無料

### QuickSight
高速なBIサービス

### Aurora

Database Cloning
 - データをクローンするわけでは無い
 - プロダクションデータを使用したテスト

## Migration / 自動化

Migration 調査
★ Application Discovery Service (ADS)  
エージェントを入れる

★ EC2 System Manager  
サーバーのインベントリー情報を統合管理

### ★★ EC2 System Manager Automation  
AMI を自動で作成する

## Dev Tools / Serverless / Mobile

### AWS CodeBuild
バージニア/オレゴン/アイルランド
Jenkins みたいな？

### ★★ AWS X-Ray
エージェントを埋め込む
 - パフォーマンスボトルネック
 - 問題の特定
 - 影響範囲の特定

### Chef Automate

### Step Functions
ワークフローを Lambdaベースでつくる
非同期や分岐、join 、連鎖などを json で作成する

### Mobile Pinpoint
Push 通知のカスタマイズ



