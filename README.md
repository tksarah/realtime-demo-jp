# Realtime 2 日本語Kanbanミーティングアシスタント

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Go](https://img.shields.io/badge/Built_with-Go-blue)
![WebRTC](https://img.shields.io/badge/Uses-WebRTC-blueviolet)
![OpenAI API](https://img.shields.io/badge/Powered_by-OpenAI_API-orange)

このデモは、OpenAI Realtime API と `gpt-realtime-2` を使い、日本語の会議音声でKanbanボードを更新するミーティングアシスタントです。複数の参加者が同じWebRTCルームに入り、会議中の「着手しました」「ブロックされています」「完了しました」といった発話をもとに、共有ボードがリアルタイムに更新されます。

実装はGoアプリケーションです。Pion WebRTC、Gorilla WebSocket、Opusのエンコード/デコード、Realtime APIのWebRTC接続、Function callingを使っています。サーバーは参加者の音声をミックスしてOpenAI Realtime peerへ送り、モデルの関数呼び出しでKanbanカードを作成・移動・更新します。

![screenshot](./public/screenshot.png)

> [!IMPORTANT]
> このデモには認証やアクセス制御が組み込まれていません。サーバーが起動している間、アプリURLに到達できる人は誰でも会議ルームに参加できます。公開ネットワークではそのまま使わないでください。

## Dockerで起動する

デモ環境はUbuntuベースの単一Dockerコンテナを想定しています。

1. OpenAI APIキーを用意します。

   - OpenAI APIを初めて使う場合は、[OpenAI Platform](https://platform.openai.com/) でアカウントとAPIキーを準備してください。
   - サーバーは環境変数 `OPENAI_API_KEY` を直接読みます。`.env` ファイルは自動では読み込みません。

2. Dockerイメージをビルドします。

   ```bash
   docker build -t realtime-meeting-assistant-ja .
   ```

3. コンテナを起動します。

   ```bash
   docker run --rm -p 3000:3000 \
     -e OPENAI_API_KEY=<your_api_key> \
     realtime-meeting-assistant-ja
   ```

4. ブラウザで [http://localhost:3000](http://localhost:3000) を開きます。

### Docker環境変数

- `OPENAI_API_KEY`: 必須。OpenAI APIキーです。未設定の場合も画面は開きますが、音声によるKanban更新は無効になります。
- `OPENAI_REALTIME_MODEL`: 任意。既定値は `gpt-realtime-2` です。
- `PION_NAT1TO1_IP`: 任意。NAT配下や外部公開デモで、Pion WebRTCの1:1 NAT IPを明示したい場合に設定します。

アプリはコンテナ内で `:3000` にバインドします。ホスト側のポートを変えたい場合は、`-p 8080:3000` のように指定してください。

## デモの進め方

1. [http://localhost:3000](http://localhost:3000) を開きます。
2. **ルームに参加** を押します。
3. ブラウザのカメラ・マイク許可を承認します。
4. 日本語でボード上の作業状況を話します。
5. 同じURLを別タブや別端末で開くと、別参加者として同じ会議ルームに入れます。
6. 終了時は **退出** を押すと、そのブラウザのメディアトラックを停止します。

ヘッドホンの利用を推奨します。スピーカー音量が大きいと、会議音声のミックスにエコーが入り、意図しないボード更新として解釈されることがあります。

### 日本語発話例

初期状態では、デモ向けのKanbanカードが **未着手** 列に入っています。例えば次のように話してください。

1. 「顧客デモ環境の準備を始めました。」
2. 「音声認識の精度確認がネットワーク問題でブロックされています。」
3. 「Docker配布手順の整備は完了しました。」
4. 「議事録共有の自動化にリスクタグを追加してください。」
5. 「会議中のアクションアイテム整理に、担当者確認が必要というメモを追加してください。」
6. 「新しく、デモ後アンケートの集計タスクを作ってください。」

カード移動はアニメーションで表示され、完了時には演出が出ます。メモ更新時には短いプレビューが表示されます。

## アシスタントの動作

Realtime 2のアシスタントは、日本語の会議発話をKanban操作として解釈します。

- 明示的な依頼や具体的な進捗報告からカードを作成します。
- 「始めました」「作業中です」は **進行中** に移動します。
- 「ブロックされています」「依存しています」「待ちです」は **ブロック** に移動し、必要に応じてタグやメモを追加します。
- 「完了しました」「対応済みです」「リリースしました」は **完了** に移動します。
- タグ追加では既存タグを残します。
- 会議の相づち、締めの挨拶、音声確認など、ボード操作ではない発話は無視します。

内部APIでは既存実装との互換性のため、列名は `Backlog`、`In Progress`、`Blocked`、`Done` のまま保持しています。ブラウザUIではそれぞれ **未着手**、**進行中**、**ブロック**、**完了** として表示します。

## ローカルGo実行

Dockerを使わずにUbuntu上で直接起動する場合は、Go 1.24以上、`pkg-config`、Opus開発ライブラリが必要です。

```bash
sudo apt-get update
sudo apt-get install -y build-essential pkg-config libopus-dev
export OPENAI_API_KEY=<your_api_key>
go run .
```

別ポートで起動する場合:

```bash
go run . -addr :8080
```

## カスタマイズ

- 初期カード: `initialKanbanBoardCards` in `kanban.go`
- Realtime 2への指示: `sessionInstructions` in `kanban.go`
- モデルへ公開する関数: `kanbanTools` in `kanban.go`
- 既定Realtimeモデル: `OPENAI_REALTIME_MODEL`。未設定時は `gpt-realtime-2`
- ブラウザUI: `index.html`
- HTTPバインドアドレス: `main.go` の `-addr`

## ライセンス

このプロジェクトはMITライセンスです。詳細は [LICENSE](LICENSE) を参照してください。
