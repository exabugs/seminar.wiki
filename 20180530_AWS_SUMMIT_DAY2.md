## DAY 2

### まとめ
 - クラウドネイティブというコンテキストにおいて、アーキテクチャは議論されるが、セキュリティと運用についてはどうか。
 - Master-Target 構成が多い。ログは Master に集約。必要なハンドリングは Master 側の Lambda で処理.
 - Well-Architected
 - ML の本番適用も、DevOps (Infrastructure as Code, Microservices, Continuous Delivery, Rollback)

### Spot Instance Deep Dive
 - Spot BLock １から６時間 停止されない
 - Spot Fleet

強制停止の２分前から警告通知がある。
CloudWatch Event

#### 使い所
 - 所持時間が短い
 - やり直しがきく
 - 処理時間にばらつきがあっても良いもの

処理時間が決まっているものには適さない

#### スポットの利用ができるサービス
Batch, 
Jenkins プラグイン

#### 新機能
 - 予想しやすい価格変動
 - 入札価格の指定なしでリクエスト可能
 - API はオンデマンドと統一された　run-instance

### ベストプラクティス
 - ステートレス
 - フォールトトレランス
 - マルチAZ
 - 疎結合
 - インスタンスタイプに対する柔軟性

#### まとめ
スポッットが適用できるシーンを再検討してコスト削減とコンピューティングの更なる活用に役立てる

## Blockchain アプリケーション開発
Blockchain.tokyo

DiskIO Bound, CPU Bound, 動的IOPS

✨AWS Fintech AUDIT 設定

## オペレーション
運用も継続的に見直す
W-A　考え方とベストプラクティス

#### 運用上の優秀性
 - 原則１　Operation as Code
サービス、リソース、構成をモニタリング
スクリプト化されたレスポンス

 - 原則２　注釈でドキュメンテーションする
Annotated Documentation
運用手順書もメンテナンスしようよ。デプロイプロセスに組み込む。Runbook/Playbook

 - 原則３　頻繁に、小さく、可逆な変更を加える

 - 原則４　頻繁に運用手順を見直す
定期的にGameDay を実施する。実際に障害を発生させる日。

 - 原則５　障害を予想する
　　障害のインパクトを理解
　　対応手順が効果的であることを確認
　　チームが詳しくなる

 - 原則６　イベントと障害対応から学ぶ
　　ログを集めて後から追える
　　QuickSight

### 確認のための質問
 - 運用における優先度を決める要因は何ですか？
 - アプリケーション運用性をデザイン
 - オペレーション健全性を測る手段

### 事例
 - タグを管理・活用していますか？
 デプロイ時に強制させる
　CloudFormation
 IAMポリシー
　Service Catalog
AWS Config 事前定義済みルール　で required-tags
SSM でリソースグループでタグが使える

### タグ
タグをサポートしていないリソース
適切な単位でアカウントを分割することも検討
タグの設定指針
AWS Answers ' AWS Tagging Strategy

## メンテナンス等の通知はきちんと受けて取れていますか？
 - 特定の担当者にしか行かない
 - 時々メールを見落とす
 - 社内チャットツールに集約したい

パーソナルヘルスチェックボード
Health API ボット。通知、チャットチャネル
github aws/aws-health-tools

代替の連絡先
請求、操作、セキュリティ

### 複数のアカウントをまとめて管理できていますか？
ガバナンスを効かせられない
利用状況の把握が把握できない
RIを共有されるのは困る

AWS Organization 請求統合
一括請求
ボリュームディスカウント
Center of Excellence
AWS Config, Firewall Manager, Single Sign-On 連携

Cost Explorer API
AWS Support API

Config, TrustedAdvisor
セキュリティはグリーンに
AWS Answers AWS LimitMonitor

まとめ
 - あるべきししんとして W-A
 - Trusted Advisor

## DevSecOps モニタリング
Agility 構築、運用、

正確に安全に実現するか
同じビジネスKPI

 - クラウドネイティブセキュリティ
 - AWS上での実装方法

運用やセキュリティについて、クラウドネイティブとはという議論

Metrics-Based
Event-Based
Rule-Based (中長期のモニタリング)

TrustedAdvisor
CloudTrail
GuardDuty
CloudWatch
Config
Macie

Master - Target

IAM User は、マスター側には作るけども、Target 側にはロールだけを作る

#### 展開方法
CloudFormation マルチアカウント、マルチリージョン対応。SAM対応。
CloudFormation package
スタックセット

CloudWatch Event Bus (target - master に投げる)

CloudTrail realtime insight

AWS Config
構成管理。

インベントリ。EC2 の構成内容のデータ

SSM Agent、CLI は AmazonLinux に含まれる
Cloudwatch Agent は手動

## セキュリティオートメーションの実践
 - クラウド時代に必要なオートメーション
 - パターン
 - セキュリティのユースケース

### 必要なオートメーション
かつて
 - スプレッドシート、ポリシー文書、チェックリスト
 - 大きな労力が必要

自動化しなければならないさらに重要な理由
 - 拡張性 → セキュリティの自動追従
 - コスト → 労力・時間の削減　将来のリソースが、今はわからないはず。継続的な監視と評価。
 - 信頼性　品質の担保、人為的ミス排除。データと人の分離。人はツールの開発に。実行は機械に。

### 自動化の最小パターン
入力ー評価ー実行

メトリクスベース、閾値。異常検知。
イベントベース、任意。定期。
ルールベース

取得、解析、比較、演算

通知、確認、修正、対応、分析、

## Lambda
キャパシティプランニングができないので。

### リスクベースのアプローチ。
脅威、標的型攻撃マルウェア、サイバー攻撃
脆弱性、セキュリティホール、
情報資産、機密情報、個人情報

脅威にまつわるオートメーション
TOOL' WAF, FirewallManager

DDOS攻撃
ALB, CloudFront -> Bucket -> Lambda -> WAF -> IPアドレスのブロック

IPブラックリスト
CloudWatchEvents -> BlackListを購入取得 -> WAF -> ブロックルール

ハニーポットに誘導されたアクセス解析

### GuardDuty
マスターアカウント メンバーアカウント
マルウェア駆除 runCommand
なりすまし

StepFunctions + Lambda

脆弱性にまつわるオートメーション
AWS Config + Config Rules
SystemManager Inventory + AWS Config

Inspector

### まとめ
適応型セキュリティアーキテクチャ
防御、検知、対応、予測。
肝は、継続的監視と分析。これが回るようになれば、適応型が実現できる。
ログは収集されて分析されている

## IAM
AWSアカウント：ルート。制限不可。サポート契約変更、侵入テスト申請などは、これだけ。
IAMユーザ：手動操作用。個人ごと。システムやアプリへの組み込みは避ける。
IAMロール：EC2,Lambdaに割り当て。SDKやCLIで利用。外部ユーザがフェデレーション。IAMユーザが切り替えて利用。

## ML OPS 
まずはビジネス課題から。良質のデータがすでに準備されている必要がある。一度使って終わりではない。
QuickSight 東京リージョン

いかに早くループを回せるか。
予測結果が正しいかの検証

ML も DevOps 
 - Infrastructure as Code
 - Microservices
 - Continuous Delivery

違い
・複数のモデルを平行することが多い
・バージョン管理では、コードだけでなく、学習データも合わせて。
・データ整備、モデル構築、アプリ開発・運用、ビジネスと複数チームが協働する
・本番環境でABテストを実施するのが一般的なやり方。

## Storage Deep Dive
IOPS:
スループット:
レイテンシ:応答時間
コスト:

IOサイズの大きさ
ランダムかシーケンシャルか
並列度

AWSのストレージはネットワーク型が基本
### EBS
インスタンスストア。停止すると消える。
EBS SSDバックエンドボリューム。GP2, IO1
EBS HDDボリューム ST1, SC1

EFS
NFSv4インタフェースをもつ分散ファイルシステム
ファイルシステムのサイズに合わせてスループットが増加
即時整合性モデル
必要な性能のファイルシステムサイズを維持する
（ダミーデータの配置も必要）

S3
結果整合性モデル

ワークロードとサービスの選択
バックアップ。スループット。シーケンシャルアクセス。
データベース。データ。ランダム。レイテンシ。SSD
データベース。アーカイブログ。スループットか。
ビッグデータの場合。
HADOOP シーケンシャルIOのみ
NoSQL ランダムアクセス
検索アプリでは、HOT-COLD-FROZEN か
ストリーミング Apache Kafka  ほとんどがシーケンシャル

## 機械学習サービス入門

有名人データベース　IMDB
ラベル認識

## Serverless
AWS Amplify AWS Node.js Serverless Library

リアクティブ宣言
メッセージ駆動
