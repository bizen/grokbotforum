---
title: "n13u 氏、Grok Bot から Tailscale 経由でリモート PC の Orca Bots へタスクを渡す方法を解説"
summary: "Sapporo Engineer Base 運営の n13u 氏（@_n13u_）が、クラウド上の Grok Bot からリモートの開発用 PC で動く Orca Bots にタスクを渡す仕組みをブログで解説した。以前の `terminal send` 方式の問題点と、必要な Orca のバージョン、つまずきやすい設定をまとめている。"
tags: ["活用事例", "開発", "日本発"]
updated: 2026-12-28
published: 2026-12-28
xPost: https://x.com/_n13u_/status/2137064475618590853
sources:
  - url: https://www.n13u.dev/ja/blog/detail/PrDeeAOnZLSyrsGe
    title: "n13u: Orca BotsとGrok Botの連携：Grok BotからリモートのOrca Botへタスクを渡す"
  - url: https://x.com/_n13u_/status/2137064475618590853
    title: "n13u (@_n13u_) の X 投稿"
---

Sapporo Engineer Base（chot_inc）の n13u 氏（@_n13u_）が12月27日、クラウド上で動く Grok Bot から、Tailscale でつないだリモートの開発用 PC 上の Orca Bots にタスクを渡す構成をブログで解説しました。

## 背景：Orca Bots でできること、Orca Bots だけでは弱い点

Orca Bots は、コーディングエージェント向けのターミナルマルチプレクサ「Orca」の機能の一つで、チャット UI と、Claude Code などのコーディングエージェントを使う Work Item のタスク管理を備えています。一方で Orca Bots だけでは、Markdown や図を見たり管理したりする面では Grok Bot より弱く、VPN 経由のモバイル接続も不安定になりがちだといいます。

## 以前のやり方とその問題

これまでは、Grok Bot から Tailscale 経由で `terminal send` を使ってテキストを直接送り、`terminal read` で出力をポーリングして確認する方法を使っていました。この方式では、どのリポジトリ・ターミナルを宛先にするかの管理が難しく、シェルのクォートのエスケープが崩れたり、画面バッファが途中で切れたり、作業中の入力と衝突したりする問題があったとのことです。

## 新しいやり方：Orca Bots 経由

新しい方法では、Grok Bot が `orca orchestration send` を使い、件名・本文・種別を持つ構造化メッセージをリモート PC 側の `bot:<bot名>` 宛てに送ります。本文は `--body-file` で渡し、`--chat new` を付けて各タスクをメインのチャットから切り離します。

## 役割分担

- **Grok Bot**：オーナーからの依頼を受け取り、構造化されたブリーフを作成して Orca Bot に送り、返ってきた結果を確認してオーナーに報告する。
- **Orca Bot**：ブリーフを Work Item として受け取り、対象リポジトリに対して workspace とワーカーのエージェントを並列で立ち上げ、構造化されたレポートを inbox に返す。
- **ワーカー**：Orca のワークツリー上で実装・テスト・プレビューの更新を行う。
- 同じ Tailnet 上にあるスマートフォンからも、開発 PC でホストされている Storybook などのプレビューを確認できます。

## 必要な環境とつまずきポイント

n13u 氏が記事で挙げている注意点は次のとおりです。

- Orca は 1.4.3xx 系が必要で、送信側は 1.4.314、受信側は 1.4.304 で動作確認済み。1.4.255 には `bot` サブコマンドと `--on` オプションがなかった。
- 送信側（Grok Bot のクラウド上の Linux VM）には、リモート PC とペアリングしたローカルのヘッドレス Orca ランタイムを `orca serve --bind 127.0.0.1 --port 6768 --refuse-public` で動かしておく必要がある。
- 宛先の指定は `--environment` ではなく `--on <リモート環境名>` を使う。エージェントから `--environment` を使うとメッセージが届かない。
- `--from` のハンドル指定は必須で、省略すると `invalid_argument` が返る。
- Grok Bot のクラウド上の Linux VM は定期的に入れ替わるため、Tailscale の再認証が必要になることがある。

## 残る課題

n13u 氏は、Grok Bot と Orca Bots がまだ共通のコンテキストデータベースを共有しておらず、段階を経るごとにコンテキストが劣化しうる点を、残る課題として挙げています。
