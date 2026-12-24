---
title: "Grok Bot を Discord とつなぐ非公式 OSS ブリッジ「grokbot-discord-bridge」公開"
summary: "開発者の idris 氏が、Discord のメンションや DM、スラッシュコマンドを Grok Bot の Routine へつなぐセルフホスト型ブリッジを MIT ライセンスで公開した。"
tags: ["OSS", "Discord", "連携"]
updated: 2026-12-25
published: 2026-12-25
xPost: https://x.com/idris404x/status/2136028776173830365
sources:
  - url: https://github.com/idris404/grokbot-discord-bridge
    title: "idris404/grokbot-discord-bridge (GitHub)"
  - url: https://x.com/idris404x/status/2136028776173830365
    title: "idris (@idris404x) on X"
---

開発者の idris 氏（@idris404x）が日本時間12月24日18時18分ごろ、Grok Bot と Discord を接続するオープンソースのブリッジ「grokbot-discord-bridge」を GitHub で公開しました。xAI とは無関係の非公式コミュニティプロジェクトで、MIT ライセンスです。

## できること

動作環境は Node.js 24 以上の常時稼働マシンです。Discord のメンション、DM、スラッシュコマンドを Grok Bot の Webhook 起動 Routine へ転送します。サーバー・チャンネル・ロール・DM ごとの許可リスト（allowlist）、インライン返信、スレッド、ファイル添付、リアクション、リマインダー、画像の読み取りに対応しています。会話マッピングと DM のペアリング承認は SQLite に保存されます。

## MCP 連携

MCP 連携は、ブリッジと同じホスト上なら stdio（`mcp-stdio`）が既定で、トンネルや公開 URL は不要です。リモート構成向けには ngrok や Tailscale Funnel、Railway や Fly.io での Streamable HTTP（`/mcp`）運用のガイドも用意されています。

## 導入

README と `GROKBOT-INSTALL.md` には、Grok Bot へ貼り付けて導入を進められるセットアップ用プロンプトが掲載されています。Discord へのログインや2FA、サーバーへの導入承認、Routine や MCP コネクタの承認は人間側で行う設計です。
