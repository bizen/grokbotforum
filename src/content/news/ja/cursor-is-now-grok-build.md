---
title: "Cursor が Grok Build に改称。ゼロから書き直し、Grok Bot と同じ基盤を再利用"
summary: "SpaceXSI が自社と Cursor のコーディング製品を Grok Build の名前にまとめた。デスクトップアプリをゼロから書き直しており、Grok Bot と同じクライアントフレームワーク dune を使ったことで約6週間で書き直しが終わったという。"
tags: ["公式", "アップデート", "連携"]
updated: 2026-12-01
published: 2026-12-01
image:
  src: /news/cursor-is-now-grok-build.webp
  alt: 黒からオレンジへのグラデーションを背景にした「GROK BUILD」のロゴとワードマーク
  credit: SpaceXSI（x.ai）
  creditUrl: https://grok.com/news/cursor-is-now-grok-build
sources:
  - url: https://grok.com/news/cursor-is-now-grok-build
    title: "Cursor is now Grok Build（grok.com）"
  - url: https://x.com/build/status/2127470300136964424
    title: "Grok Build (@build) on X"
  - url: https://x.com/poteto/status/2127474814063645003
    title: "Lauren Tan (@poteto) on X"
  - url: https://x.com/mattyp/status/2127471211676611049
    title: "Matt Palmer (@mattyp) on X"
---

SpaceXSI は2026年11月30日、SpaceXSI と Cursor のコーディング製品を「Grok Build」の名前にまとめると公式ページで発表しました。Cursor は Grok Build のデスクトップアプリという位置づけになり、ターミナル版の Grok Build TUI には Cursor のエージェントハーネスとサードパーティモデルが引き継がれています。IDE やエージェントのセッション、サードパーティモデルの扱いはこれまで通りです。

SpaceX は8月に Cursor の買収を完了しており、今回の改称でブランドが Grok の下にまとまりました。チャットアシスタントの Grok、開発者とチーム向けの Grok Build、一般的な知的作業向けの Grok Bot、音声・画像などの Grok API、エージェントファーストのコードリポジトリ Grok Origin という並びになります。

## ゼロからの書き直し

発表では Agents Window を作り直したことも紹介されています。起動が速くなり、使うメモリが少なく、レスポンスは3倍良くなったとしています。Web 版も同じ土台で動いており、この書き直し自体 Grok Build の Projects 機能を使って進められ、当初は数か月かかる見込みだったのが数週間で終わったとのことです。Agents Window は今日からオープンベータです。

Grok Build 公式アカウント（@build）も日本時間12月1日3時30分、「Today, Cursor becomes Grok Build. We also rewrote it from scratch. It's 3-10x faster and uses less memory.（今日、Cursor は Grok Build になる。ゼロから書き直しもした。3〜10倍速くなり、使うメモリも減った）」と投稿しています。

### Grok Bot との接点

Lauren Tan さん（@poteto）は、この書き直しについて「Grok Bot と同じクライアントフレームワーク（dune）を再利用したので、エージェントが素早く書き直せた」と投稿しました。@paulr_co さんが Projects 機能でエージェントの群れを動かして概念実証を作り、そこから着手して機能が揃うまで約6週間だったとしています。

Matt Palmer さん（@mattyp）は「Grok Build は Grok 専用という意味ではない」と補足しており、使うモデル自体はこれまで通り選べる点を説明しています。

## そのほかの新機能と移行

最近追加された機能として、マルチプレイヤー対応の Projects、作ったものをホストして URL で共有できる Apps、Agents SDK、ローカルとクラウド両方でのコンピューター操作、ノートパソコンを閉じても動き続ける SSH 上のエージェントが挙げられています。

Grok Build TUI では、サードパーティモデル、code mode と workflows、dynamic memory、エージェント同士のメッセージ、モバイルアプリからのリモート操作が使えます。`/import-claude` で Claude Code の設定を取り込めるほか、`/resume-claude`・`/resume-codex` で以前のセッションを再開することもできます。

12月7日からは、Slack や GitHub、Linear、Jira などで呼び出す際の表記が `@Cursor` から `@Build` に変わります。agent を呼び出す CLI や API を使った自動化はそのまま動くとのことです。
