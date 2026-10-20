<div align="center">

# 山本 喜一郎 | Kiichiro Yamamoto

### 現場の困りごとを、動く仕組みに。

**組込み開発30年以上の経験 × AI・画像処理・業務自動化**<br>
Raspberry Piを使った現場システムから、iPhone／iPadアプリ、OCR業務ツールまで対応します。

[![GitHub](https://img.shields.io/badge/GitHub-kiilab--tech-181717?style=for-the-badge&logo=github)](https://github.com/kiilab-tech)
![Available](https://img.shields.io/badge/ご相談受付中-個人・中小企業向け-2ea44f?style=for-the-badge)

</div>

---

## 👋 はじめまして

組込みソフトウェア開発に30年以上携わり、ハードウェアに近い制御から、画面・データベース・運用まで一貫して取り組んできました。

現在はその経験を生かし、**AI・画像処理・Raspberry Pi・スマートフォンを組み合わせた、現場で本当に使える小さなシステム**を開発しています。

「何を作ればよいか、まだ整理できていない」という段階でも大丈夫です。専門用語をできるだけ使わず、目的や日々の作業を伺いながら、無理のない形に整理します。

> このリポジトリは作品紹介専用です。お客様の情報、認証情報、実運用データ、開発ソースコードは公開していません。

## 🔧 得意分野

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/AI活用-412991?style=flat-square&logo=openai&logoColor=white" alt="AI活用">
  <img src="https://img.shields.io/badge/業務自動化-0A7EA4?style=flat-square&logo=automattic&logoColor=white" alt="業務自動化">
  <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/OCR-3949AB?style=flat-square&logo=googledocs&logoColor=white" alt="OCR">
  <img src="https://img.shields.io/badge/電子工作-00979D?style=flat-square&logo=arduino&logoColor=white" alt="電子工作">
</p>

- 🧠 **AI・画像処理** — 顔認証、OCR、情報抽出、AI APIを使った試作
- 🥧 **Raspberry Pi・電子工作** — カメラ、タッチパネル、センサーを使った現場端末
- ⚙️ **業務自動化** — 手入力・転記・集計を減らす小規模ツール、CSV連携
- 📱 **iPhone／iPadアプリ** — Swift／SwiftUIによる、見やすく使いやすいアプリ
- 🧩 **組込み開発** — 制御、通信、障害対応、長期運用を意識した設計

---

## 🏆 代表作品

### 1. 顔認証 勤怠・入退室管理システム

![顔認証勤怠システムの実機画面](images/face-attendance-screen.png)

#### 概要

Raspberry Pi、USBカメラ、7インチタッチパネルを組み合わせた、持ち運び可能な入退室管理システムです。利用者は端末の前に立つだけで入室・退室を記録でき、音声で結果を案内します。

クラウドに依存せず端末内で顔認証を行うため、インターネット環境のない会場でも利用できます。管理者は同じネットワーク内のパソコンやタブレットから、利用者登録、履歴確認、集計、バックアップなどを行えます。

#### 使用技術

`Python` `Raspberry Pi 4 / 5` `OpenCV` `YuNet` `SFace` `PySide6` `Flask` `SQLite` `Open JTalk` `systemd`

#### 工夫した点

- 顔画像や特徴量を外部へ送らず、端末内で処理するオフライン設計
- 電源投入だけで起動し、現場担当者が迷いにくいタッチ操作と音声案内
- 二重記録防止、退室忘れ検出、権限管理、監査ログなど実運用を想定
- カメラ切断の検知、自己診断、安全なシャットダウン、バックアップを用意
- 認証精度だけでなく、設営・日々の管理・障害時の復旧まで含めて設計

#### Raspberry Pi 構成

![顔認証勤怠システムのRaspberry Pi構成図](images/face-attendance-architecture.svg)

> 🔒 個人情報保護と知的財産保護のため、ソースコードおよび実データは非公開です。画面と構成図は公開用資料です。

---

### 2. KiiReader — 文章読み上げアプリ

![KiiReaderのプレイヤー画面](images/kii-reader-screen.png)

#### 概要

入力・貼り付け・ファイルから取り込んだ文章を、iPhone／iPadの端末標準音声で聴くためのアプリです。大きな文字と分かりやすい操作を重視し、シニアの方、長文を耳で確認したい方、作業中や就寝前に文章を聴きたい方を想定しています。

#### 特徴

- 日本語文章の連続読み上げ、再生位置の自動保存、続きから再生
- TXT、Markdown、PDFの取り込みと、見出しからの目次作成
- 画像PDFの日本語OCR、長い文書の途中保存・再開
- 青空文庫のルビ、読み方辞書、読み上げ用Markdown書き出し
- 速度・声の高さ・音声選択・スリープタイマーを文書ごとに保存
- 大きな操作領域、VoiceOver、高コントラスト、ダークモードに対応

#### 使用技術

`Swift 6` `SwiftUI` `SwiftData` `AVFoundation` `PDFKit` `Vision` `Natural Language` `XCTest / XCUITest`

外部の音声サービスやAPIキーを使わず、基本機能は端末内で完結します。

#### 今後の予定

- 実機での長時間再生、画面ロック、Bluetooth利用時の検証
- さまざまなレイアウトのPDFに対するOCR精度と操作性の改善
- 利用者の声を反映したアクセシビリティと導線の磨き込み
- App Store公開に向けた最終調整

> 🔒 ソースコードは非公開です。掲載画像は公開用に個人情報を含まない内容へ差し替えます。

---

### 3. AI領収書OCR・確認システム

![AI領収書OCR・確認システムの原本画像と抽出結果](images/receipt-ocr-screen.jpg)

<sub>※ 画面内の領収書は、ポートフォリオ掲載用に作成した架空データです。</sub>

#### 概要

紙の領収書やPDFを読み取り、日付・支払先・合計金額・税額・インボイス登録番号などの入力候補を作るローカルWebアプリです。最終確定は人が原本と根拠を確認して行うため、OCR結果をそのまま登録してしまうリスクを抑えます。

#### AI・OCRの処理内容

1. JPG／PNG／PDFを安全に受け付け、重複や不正な形式を確認
2. 回転補正・傾き補正・二値化など、原稿に合わせた画像前処理
3. 日本語／英語OCRで文字、位置、信頼度を取得
4. 日付、金額、税額、支払先、登録番号などを候補として構造化
5. 候補の根拠行と信頼度を画面に表示し、人が修正・承認
6. 承認済みデータだけを検証し、会計連携用CSVとして出力

現在はローカルOCRとルールベース抽出で動作します。将来は低信頼度の項目だけをAIへ補助依頼できるよう、処理部分を差し替え可能な構成にしています。

#### 使用技術

`Python 3.11+` `Streamlit` `OpenCV` `Tesseract OCR` `PDFium` `SQLite` `SQLAlchemy` `Pydantic` `pytest` `ruff` `mypy`

#### 工夫した点

- 「AIの結果＝正解」とせず、人の確認・修正・承認を必須にする設計
- 抽出値ごとに根拠、信頼度、警告、処理方式の履歴を保存
- 承認済みデータの誤更新を防止し、変更前後と理由を記録
- 領収書画像、OCR全文、データベース、ログを公開・Git管理しない
- CSV数式インジェクションや文字コード問題も出力前に検証

> 🔒 ソースコード、領収書原本、OCR結果、データベースは非公開です。

---

### 4. ReceiptPilot — 生成AIでレシートを読み、家計簿・会計ソフトへ

![ReceiptPilotの確認画面。原本画像・判定理由・読み取った明細を並べて表示](images/receiptpilot-screen.jpg)

<sub>※ 画面内のレシートは、ポートフォリオ掲載用に作成した架空データです。</sub>

#### 概要

iPhoneで撮ったレシートを、画像を読める生成AI(Claude API)で読み取ります。自分で決めた「店名→費目」のルールと金額をもとに、**自動で確定してよいもの**と**人が確認すべきもの**を振り分けます。結果は家計簿CSV・Googleスプレッドシート・freee取込CSVへ出力できます。

上の「AI領収書OCR・確認システム」がローカルOCRで1枚ずつ丁寧に確認する設計なのに対し、こちらは**生成AIで読み取り、確認が必要なものだけを人に回す**設計です。

#### 工夫した点

- 「金額 × その店を知っているか」の2軸で判定します。3万円を超えるもの、明細と合計が合わないもの、日付がおかしいものは必ず人が確認します
- 自分ルールはAIの推測より常に優先されます。人が同じ確定を2回すると、ルール候補として提案します(使うほど確認が減る)
- 未確定のデータは、どの出力形式からも書き出されない「最終検証ゲート」を設けています
- 1枚の読み取りに失敗しても全体は止まりません。次回の実行で自動的に再挑戦します
- APIキーなしで試せるデモと、自動テスト(GitHub Actions)を用意しています

#### 使用技術

`Python` `Claude API (Vision)` `Streamlit` `Pillow` `pytest` `GitHub Actions` `Google Apps Script`

> ▶ **ブラウザで試せます**: [https://receiptpilot-demo.streamlit.app](https://receiptpilot-demo.streamlit.app)(架空レシートのお試し版。インストール不要)  
> 💻 Mac 版は、ダブルクリックで起動できるアプリにしてあります(ターミナル不要)  
> 📂 ソースコード: [kiilab-tech/receiptpilot](https://github.com/kiilab-tech/receiptpilot)

---

## 💼 対応可能な仕事

- Raspberry Piを使った受付・計測・監視・省力化システム
- カメラ画像の認識、検査、OCR、データ化の試作
- 手作業の入力・転記・集計を減らすPythonツール
- Excel／CSV／データベースを連携する業務支援ツール
- iPhone／iPad向けの小規模アプリ、社内用アプリ
- 既存プログラムの調査、改修、テスト、ドキュメント整備
- アイデア段階の技術相談、PoC（実現可能性を確かめる試作）

小規模なご相談、既存業務の整理、試作品からのスタートも歓迎します。ご予算や運用体制に合わせて、段階的な進め方をご提案します。

## 🤝 開発ポリシー

- **目的から考える** — 技術を使うこと自体ではなく、時間・ミス・負担を減らすことを重視します。
- **分かる言葉で共有する** — 専門用語をかみ砕き、判断が必要な点を早めに共有します。
- **小さく作って確かめる** — まず重要な部分を試作し、実際の使い勝手を確認しながら育てます。
- **現場で続けて使えるようにする** — 操作性、保守、バックアップ、障害時の復旧まで考えます。
- **安全に扱う** — 個人情報、認証情報、APIキーをコードや公開資料へ含めません。
- **品質を記録する** — テスト、要件、変更点、運用手順を文書として残します。

## 📩 お問い合わせ

ココナラ、クラウドワークス、ビザスク、noteなど、このページをご覧になったサービスのメッセージ機能からお気軽にご連絡ください。

GitHubからは、[kiilab-tech のプロフィール](https://github.com/kiilab-tech)をご覧ください。

ご相談時に、次の3点が分かる範囲であるとスムーズです。

1. 今、どの作業に時間や手間がかかっているか
2. 誰が、どこで、どのように使うものか
3. 希望時期やご予算の目安

内容が固まっていなくても、ヒアリングしながら整理できます。

---

<div align="center">

**最後までご覧いただき、ありがとうございます。**<br>
組込み開発の経験を土台に、AIを「現場で使える道具」にしていきます。

<sub>© 2026 Kiichiro Yamamoto. All Rights Reserved.</sub>

</div>
