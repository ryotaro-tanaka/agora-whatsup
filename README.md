# WhatsApp Interactive Button Replies → Google Sheets
(Green-API × Postman × Google Apps Script)

## 目的
Green-API を使って WhatsApp に送信した **インタラクティブボタンの回答**を、
Google Apps Script（Webアプリ）で受信し、
**Google Sheets に自動で記録する仕組み**を構築する。

- 外部サーバーなし（Apps Script のみ）
- ポーリングなし（Webhook ベース）
- 実運用・Upwork案件レベルで再利用可能

---

## 全体フロー（完成形）

WhatsApp（相手）
  ↓ ボタン選択 / テキスト送信
Green-API
  ↓ Webhook（HTTP POST）
Google Apps Script Web App（doPost）
  ↓
Google Sheets（Agora / ReplyLog）

---

## 使用技術
- Green-API（WhatsApp API）
- Postman（API検証）
- webhook.site（Webhook受信テスト）
- Google Apps Script（Webアプリ）
- Google Sheets

---

## Green-API でやったこと（重要）

### 1. インスタンス作成・認証
- WhatsApp アプリで QR をスキャンしてインスタンスを認証
- 無料（Developer）プランを使用

---

### 2. インタラクティブボタン送信（Postman）
Postman から以下 API を実行し、実際に WhatsApp へ送信。

sendInteractiveButtonsReply

例：
- ボタン：`Accept` / `Cancel`
- または `It’s Generic` / `It’s Branded`

※ この API は **送信専用**
※ ボタン用の「専用 receive API」は存在しない

---

### 3. ボタン回答の正体（重要な理解）
WhatsApp でボタンが押されると：

- Green-API 側では
  → **通常の受信メッセージ（textMessage / extendedTextMessage）**
  として届く

つまり：
- send 用 API：sendInteractiveButtonsReply
- receive 用 API：incomingMessageReceived（通常メッセージ）

---

### 4. Postman で受信確認（検証フェーズ）

#### receiveNotification API
- 受信通知キューから 1 件取得
- null が返る場合は **設定ミス**

ハマりポイント：
- `incomingWebhook` が OFF だと
  → 受信通知が一切生成されない

---

### 5. 解決策（超重要）
Green-API Instance Settings で以下を有効化：

- Receive webhooks on incoming messages and files = YES

これを ON にしてから：
- receiveNotification が返る
- webhook.site にも通知が届く

※ 設定反映に数分かかることあり

---

## webhook.site での確認
Apps Script 実装前に、Webhook URL を webhook.site に設定。

確認できた内容：
- typeWebhook: incomingMessageReceived
- senderData.sender（chatId）
- messageData.text / extendedText
- timestamp / idMessage

→ 「Webhook で確実に受信できる」ことを先に保証

---

## Google Apps Script 実装

### Webアプリの役割
- Green-API からの HTTP POST を受信
- doPost(e) が自動実行される
- JSON を解析し Sheets を更新

---

### 使用シート

#### 1. Agora（メイン作業シート）
WhatsApp 返信結果を反映するシート。

列例：
- chatId
- status（Awaiting Reply / Replied）
- replyText
- replyAt

#### 2. ReplyLog（ログ）
Webhook で受信した **全イベントを記録**。

- デバッグ
- 実運用時の証跡
- 二重処理・未マッチ確認用

---

### Apps Script の処理概要

1. doPost(e) で Webhook を受信
2. incomingMessageReceived 以外は無視
3. メッセージ本文を抽出
   - textMessage
   - extendedTextMessage（リンク付き）
4. ReplyLog に必ず記録
5. Agora シートで
   - chatId が一致
   - status = Awaiting Reply
   - 一番下（最新）
   の行を更新
6. status → Replied
7. idMessage を使って二重処理防止

---

## デプロイ手順（忘れやすい）

1. Apps Script → デプロイ → 新しいデプロイ
2. 種類：ウェブアプリ
3. 実行ユーザー：自分
4. アクセス：全員
5. 発行された /exec URL を Green-API に設定

---

## 動作確認手順（最短）

1. WhatsApp からメッセージ or ボタン回答を送信
2. ReplyLog に行が追加される
3. Agora の Awaiting Reply 行が Replied に変わる

---

## よくあるトラブルと対処

### receiveNotification が null
→ incomingWebhook が OFF

### Webhook が来ない
→ デプロイ URL / Green-API 設定を再確認

### Sheets が更新されない
→ シート名（Agora）がコードと一致しているか確認

---

## まとめ（半年後の自分へ）
- Green-API の受信は **設定が9割**
- ボタン回答は「普通のテキスト」
- Apps Script Webアプリは doPost が入口
- ReplyLog が動いていれば大体成功

この README を読めば、同じ仕組みはすぐ再構築できる。
# agora-whatsup
