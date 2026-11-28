# Runbook: Astronomy Shop - 決済エラー率上昇（payment service）

## 概要
- 対象サービス: payment（Astronomy Shop - ECサイト）
- 症状: checkout時に決済が失敗し、paymentサービスのエラー率が上昇する
- 影響: 顧客が購入を完了できない（売上直結 / 優先度高）

## 初動確認（5分以内）
1. Grafana / New Relic で payment サービスのエラー率とレイテンシを確認する
2. 直近のデプロイ・設定変更（feature flag含む）を確認する
   - flagd の `paymentFailure` フラグが有効になっていないか
3. checkout サービスのログで payment 呼び出しの失敗が出ていないか確認する

## 想定原因
- feature flag（paymentFailure）の誤設定
- 直近デプロイによる payment サービスの不具合
- 外部決済ゲートウェイの障害

## 対応手順
1. feature flag が原因の場合: `paymentFailure` を無効化（off）に戻す
2. 直近デプロイが原因の場合: 該当PRをリバートし、再デプロイする
3. 外部要因の場合: ステータスページで顧客影響を告知し、ベンダーへエスカレーションする

## 復旧確認
- payment のエラー率が平常値（1%未満）に戻ったこと
- テスト購入が成功すること

## エスカレーション先
- 一次: EC運用チーム（オンコール）
- 二次: 決済基盤チーム
