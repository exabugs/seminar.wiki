## DAY 2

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

