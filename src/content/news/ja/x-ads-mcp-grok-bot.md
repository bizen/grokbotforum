---
title: "X、公式の「X Ads MCP」を公開。Grok Bot からチャットで X 広告を出稿・運用"
summary: "X Business が公式の「X Ads MCP」を公開した。Grok Bot に X Ads プラグインを追加して X アカウントでサインインするだけで、チャットから広告キャンペーンの作成・ターゲティング・レポート確認まで行える。新規作成は下書き保存で、有効化するまで課金されない。"
tags: ["公式", "MCP", "プラグイン"]
updated: 2026-12-30
published: 2026-12-30
xPost: https://x.com/ivan_ji_/status/2137653967308161051
sources:
  - url: https://business.x.com/en/products/mcp
    title: "X Business: X Ads MCP: run your X Ads from any agent"
  - url: https://docs.x.com/x-ads-api/mcp
    title: "X Developer Docs: X Ads MCP"
  - url: https://x.com/XBusiness/status/2137595509032272310
    title: "Business (@XBusiness) on X: X Ads MCP 発表投稿"
  - url: https://x.com/ivan_ji_/status/2137653967308161051
    title: "Ivan Ji (@ivan_ji_) on X: agentic ads manager の説明投稿"
  - url: https://x.com/elonmusk/status/2137710156620169245
    title: "Elon Musk (@elonmusk) on X"
---

X Business（@XBusiness）が日本時間12月29日2時04分ごろ、AI エージェントから X 広告を操作できる公式 MCP サーバー「X Ads MCP」を発表しました。

xAI のエンジニアリングリードである Ivan Ji 氏（@ivan_ji_）は同日5時56分ごろ、この投稿を引用し、「Ads Manager をエージェント型の広告管理画面へ変えていく」と説明しました。宣伝したい内容、ターゲット層、予算をチャットで Grok Bot に伝えるだけで広告の設定ができるといいます。イーロン・マスク氏（@elonmusk）も同日9時39分ごろ、「This is the way to advertise」とX Business の投稿を引用しています。

## Grok Bot での接続方法

公式プラグイン「X Ads」（[x.ai/bot/plugin/59384947](https://x.ai/bot/plugin/59384947)）を追加するか、Connected apps（grok.com/connectors）から X Ads を選んで X アカウントでサインインするだけで使えます。開発者アプリの作成は不要です。

エンドポイントは `https://ads-api.x.com/mcp`（Streamable HTTP、OAuth 2.0 PKCE）です。書き込みを防ぎたい場合向けに、読み取り専用モード（`https://ads-api.x.com/mcp?read_only=true`）も用意されています。

Grok Build（Settings > Plugins または `/add-plugin x-ads`）のほか、Claude、ChatGPT、Cursor、Codex など、Streamable HTTP と OAuth 2.0 に対応する他の MCP クライアントからも接続できます。

## 対応する操作

提供されるツールは100以上で、公式ドキュメントでは101ツール、X Business の FAQ では104のライブツールと記載されています。

カバーする範囲は、キャンペーンや広告グループ（ラインアイテム）の作成・編集・一時停止・有効化、予算・スケジュール・配信面・ターゲティングの設定、オーディエンス規模の推定、カスタムオーディエンスや配信除外リスト（Do Not Reach）の管理、画像・動画のアップロード、広告プレビュー、レポート取得、ピクセルとコンバージョン計測の設定、リード獲得フォームの作成・書き出し、非承認広告への異議申し立てまで多岐にわたります。

## 安全設計と利用条件

新規作成したキャンペーンと広告グループはすべて下書き（draft）として保存され、明示的に有効化するまで広告費は発生しません。読み取り専用モードを使えば、サーバー側で書き込み操作がブロックされます。

利用には ads.x.com の X 広告アカウントへのアクセス権が必要です。グローバルで利用でき、追加料金や Developer API クレジットは不要で、通常の広告費のみがかかります。既存のチーム権限や代理店権限もそのまま引き継がれます。
