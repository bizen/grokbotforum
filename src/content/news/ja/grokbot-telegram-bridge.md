---
title: "Grok Bot を Telegram の DM・グループチャットへつなぐ OSS ブリッジ「grokbot-telegram-bridge」公開"
summary: "開発者の Ashe Oro 氏が、Grok Bot を Telegram の DM やグループチャットで家族・チームと共有できる Python 製 OSS ブリッジを MIT ライセンスで公開した。"
tags: ["OSS", "Telegram", "連携"]
updated: 2026-12-26
published: 2026-12-26
xPost: https://x.com/Ashe_Oro/status/2136438372696564207
sources:
  - url: https://github.com/Ashe-Oro/grokbot-telegram-bridge
    title: "Ashe-Oro/grokbot-telegram-bridge (GitHub)"
  - url: https://x.com/Ashe_Oro/status/2136438372696564207
    title: "Ashe (@Ashe_Oro) on X"
---

開発者の Ashe Oro 氏（@Ashe_Oro）が日本時間12月25日21時26分ごろ、Grok Bot を Telegram の DM やグループチャットで使えるようにするオープンソースのブリッジ「grokbot-telegram-bridge」を GitHub で公開しました。xAI とは無関係の非公式コミュニティプロジェクトで、MIT ライセンスです。

開発の動機は、Grok Bot に標準の Telegram 連携がなく、家族で1つのアシスタントをグループチャット内で共有したかったためとしています。同氏自身は、体調を崩した娘たちの服薬記録に活用しているとのことです。

## できること

Telegram の DM とグループチャット（グループ内では @メンションまたは返信で応答）に対応しています。写真・動画・音声・ファイルの双方向送受信、ローカルでの音声文字起こしにも対応しています。ペアリングコードによる参加承認と、admin / member のロール分離を搭載しており、admin はエージェントの全機能を操作できる一方、member はチャットできてもボットのツールや実行マシンには触れられない設計です。

## 動作環境と導入

ユーザーのノート PC や外部ホスティング（Vercel、Cloudflare、VPS など）ではなく、Grok Bot の常時稼働 Linux コンピュータ上で動く Python 製リレーとして設計されており、受信には Webhook 起動の Routine を使用します。既存の Grok Bot にリポジトリ URL を渡してセットアップを依頼するプロンプトが README に用意されており、専用の Grok Bot を新しく作成して BotFather の設定から順に案内する流れになっています。
