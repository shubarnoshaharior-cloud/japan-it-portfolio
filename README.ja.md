# 日本ITポートフォリオ（2027）
日本の生活・業務に関する課題を解決する9つのWebアプリと、別リポジトリの[ShiftFlow](https://github.com/shubarnoshaharior-cloud/shiftflow)をまとめたポートフォリオです。共通のNode.js APIとローカルSQLiteを使用し、有料APIやクラウドDBは不要です。

## 実行方法
Node.js 22.13以上を用意し、次のコマンドを実行します。
```bash
npm start
npm test
```
ブラウザで http://127.0.0.1:8788 を開きます。ローカル専用デモであり、認証機能を追加せずに外部公開しないでください。

## アプリ一覧
- SmartSpend Japan：日本語・英語レシートOCRと支出管理
- Shukatsu Manager：企業情報、応募状況、面接・期限管理
- StockPilot：商品・在庫管理、発注点チェック
- LeadzBridge CRM：営業リード、商談管理、フォローアップ
- FoodLens Japan：Open Food Factsの商品バーコード検索
- GomiNavi：広島市の分別ガイド、確認済みの収集日管理
- Japan Safety Companion：Open-Meteoによる気象予報、防災準備リスト
- BusTrack Japan：広島電鉄のGTFS時刻表検索と車両位置情報
- FlipLens AI：Ollamaのローカル画像識別、相場の手動比較、利益計算
- ShiftFlow：シフト・勤怠管理（別リポジトリ）

## 技術・設計
HTML/CSS/JavaScript、Node.js HTTP API、SQLiteを使用しています。各アプリの入力検証、データ永続化、CSV出力を実装しました。バス位置情報と予定時刻は区別し、画像AIの推定を真正性や実勢価格として扱いません。

## 注意事項
OCRは初回に無料の言語モデルをダウンロードします。画像認識にはローカルOllamaとモデル（例：gemma3:4b）が必要です。外部データには欠損・遅延があり、アレルギー表示、避難指示、収集日は公式情報や現物を確認してください。実際の外部API通信・カメラ・OCR・画像AIの通しテストは制限環境では未実施です。ローカル・データ処理の自動テスト8件を実行しました。

## 出典
英語版READMEに公式データソースと利用上の制限を記載しています。
