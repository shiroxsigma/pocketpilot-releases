# ✦ PocketPilot AI

> **AI agents in your pocket** — スマホからPCのAIエージェントを操縦する

PCで動く **Claude Code / Codex** などのAIエージェント（CLI）を、同じWi-Fiにつないだ
スマホのブラウザから操作するための Windows アプリです。`PocketPilot.exe` ひとつで動きます。

## ダウンロード

**[最新版の PocketPilot.exe をダウンロード](https://github.com/shiroxsigma/pocketpilot-releases/releases/latest/download/PocketPilot.exe)**

- これまでの版と変更内容: [Releases](https://github.com/shiroxsigma/pocketpilot-releases/releases)
- 各リリースには `PocketPilot.exe.sha256`（ファイルが正しいか確かめるハッシュ値）も付いています
- リリースページの「Source code (zip / tar.gz)」は GitHub が自動で付けるもので、
  中身はこのリポジトリ（LICENSE と README）だけです。アプリのソースコードは含まれていません

## 必要なもの

- Windows 10 / 11（64bit）
- 使いたいAIエージェントのCLIが、そのPCにインストール・ログイン済みであること
  - Claude Code（`npm i -g @anthropic-ai/claude-code`）
  - Codex（`npm i -g @openai/codex`）
  - ほか Antigravity CLI / Hermes / Pi にも対応
- スマホから使う場合は、PCとスマホが同じWi-Fiにつながっていること

Python などの追加インストールは不要です。

## はじめかた

1. `PocketPilot.exe` を好きなフォルダに置く（設定やデータは exe と同じフォルダに保存されます。
   `C:\Program Files` のような書き込めない場所は避けてください）
2. ダブルクリックで起動
   - 初回は Windows の「PC を保護しました」（SmartScreen）が出ることがあります。
     「詳細情報」→「実行」で起動できます
   - スマホから使う場合、初回だけファイアウォールの許可（管理者確認）が出ます
3. 黒いウィンドウに **QRコード** と URL が表示されるので、スマホのカメラで読み取る
4. 開いたページをスマホのホーム画面に追加しておくと、次からはタップするだけで使えます

黒いウィンドウを閉じると PocketPilot も終了します。

## 主な機能

- タブごとに **フォルダ × AIエージェント × 権限モード** を選んで、複数の作業を並行
- スマホ向けの入力欄・キー（Esc / Tab / 矢印 / Ctrl+C など）・画像の添付
- 役割を決めて、あるAIの結果を別のAIに引き継ぐ（`⇄`）
- 使用量の上限に近づいたら知らせて、別のAIに引き継げる
- **設定画面**（右上の「設定」）
  - 役割: 役割ごとの担当AIと権限、引き渡し順
  - プロバイダー: 接続先を追加する `open_claude-名前.bat` などを
    **ドラッグ&ドロップ**、または画面から作成。他のPCの bat をそのまま持ってこられます
  - 一般: ポート番号・LAN公開・既定の作業フォルダ・CLIの場所など

## アップデート

設定 →「一般」→「アップデート」の **更新を確認** を押すと、このページの最新版と比べます。
新しい版があれば **ダウンロードして更新** で、ダウンロード → ハッシュ値の検証 → 入れ替え →
再起動まで自動で行います（実行中のタブはいったん終了します）。

手動で更新する場合は、新しい `PocketPilot.exe` を古いものに上書きするだけです。

## 保存されるもの

exe と同じフォルダに作られます。別のPCに移すときは、これらを一緒にコピーしてください。

| ファイル | 中身 |
|---|---|
| `.token` | ログイン用の合言葉（URL の `?t=` 部分）。**他人に見せないでください** |
| `settings.json` | 設定画面の「一般」の内容 |
| `roles.json` | 役割の設定 |
| `config\providers\*.bat` | 追加した接続先。APIキーを含むことがあるので取り扱いに注意 |

## 安全のために

- PocketPilot は、URL を知っている人がこのPCでコマンドを実行できるツールです。
  QRコードや URL（`?t=...`）は他人に共有しないでください
- LAN公開は同じネットワーク内からのアクセスを想定しています。ルーターでポートを外部に開放しないでください

## ライセンス

[MIT License](LICENSE)
