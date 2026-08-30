<!--
  雛形: iPhone / iPad 向け SwiftUI アプリ
  使い方: プロジェクトのルートに CLAUDE.md としてコピーし、[[ ]] の箇所を実際の内容に書き換える。
  参考にした代表作: KiiReader（文章読み上げアプリ）
-->

# プロジェクト概要

- 何のためのアプリか: [[例: 取り込んだ文章を端末標準音声で読み上げるアプリ]]
- 想定利用者: [[例: シニアの方、長文を耳で確認したい方。大きな文字と分かりやすい操作を重視]]
- 最重要の前提: **外部の音声サービスやAPIキーを使わず、基本機能は端末内で完結する。**

# 技術スタック

- 言語: Swift 6（Concurrency / strict concurrency を意識）
- UI: SwiftUI
- 永続化: SwiftData
- 音声: AVFoundation（AVSpeechSynthesizer 等）
- ドキュメント: PDFKit / Vision（画像PDFのOCR）/ Natural Language
- テスト: XCTest / XCUITest
- 対応: iOS [[ 最低対応バージョン ]] 以上 / iPhone・iPad

# よく使うコマンド

```bash
# ビルド（スキーム名・プロジェクト名は実際のものに）
xcodebuild -scheme [[ Scheme ]] -destination 'platform=iOS Simulator,name=iPhone 15' build

# テスト
xcodebuild test -scheme [[ Scheme ]] -destination 'platform=iOS Simulator,name=iPhone 15'

# フォーマット / Lint（導入している場合）
swiftformat .
swiftlint
```

（Xcode GUI でのビルド・実機確認が主。CLI が使えない環境ではその旨を伝える。）

# コーディング規約 / 方針

- SwiftUI は状態管理を明確に。`@State` / `@Observable` / `@Query`（SwiftData）の役割を混在させない。
- 重い処理（OCR・PDF解析・長文合成）は async/await でメインスレッドをブロックしない。
- ユーザー向け文言は日本語で、専門用語を避ける。ローカライズ対象は文字列カタログにまとめる。
- View は小さく分割し、ロジックは View から切り出す（テスト可能に）。

# アクセシビリティ（このアプリの肝）

- **大きな操作領域、VoiceOver、高コントラスト、ダークモード**への対応を必ず維持する。
- Dynamic Type（文字サイズ変更）でレイアウトが崩れないこと。
- 再生位置の自動保存・続きから再生など、利用者の状態が失われない設計を壊さない。
- 文書ごとの設定（速度・声の高さ・音声選択・スリープタイマー）の保存仕様を維持する。

# やってはいけないこと

- 外部の音声API・クラウドOCR・解析サービスへ利用者の文章や個人情報を送信しない。
- APIキー・証明書・プロビジョニング情報・個人データをコードやGitに含めない。
- アクセシビリティ属性（accessibilityLabel 等）を外す変更をしない。
- テストやビルド警告を無視して「動いた」ことにしない。

# タスクの進め方（Claudeへの依頼のコツ）

1. 変更前に対象の View / Model と方針を短く提示（Plan Mode 推奨）。
2. ビルドが通り、関連する XCTest が通ることを確認してから完了とする。
3. 実機依存（AVFoundation の実機挙動、Bluetooth、画面ロック、長時間再生）は「シミュレータで確認、実機確認は要」と明記する。
