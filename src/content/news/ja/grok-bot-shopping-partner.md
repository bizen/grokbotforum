---
title: "「Let Grok Bot bring you customers.」公式が EC 事業者向けのページを公開"
summary: "公式アカウント @bot が、自社のストアやカタログを Grok Bot に対応させるための事業者向けページ（grok.com/bot-shopping-partner）を案内した。Web Bot Auth による署名付きアクセスを許可し、カタログを追加すると Grok Bot が買い物客に商品を薦めてくれるという内容。"
tags: ["公式", "買い物"]
updated: 2027-01-01
published: 2027-01-01
xPost: https://x.com/bot/status/2138395103580532913
sources:
  - url: https://x.com/bot/status/2138395103580532913
    title: "Bot (@bot) on X"
  - url: https://grok.com/bot-shopping-partner
    title: "Let Grok Bot bring you customers. (grok.com)"
---

公式アカウント @bot が12月31日7時1分（日本時間）、「自分のストア、商品、開発ツールを Bot に対応させたい？ Grok Bot がサイトを閲覧できるよう許可して、カタログを追加すれば、Bot がお客さんを連れてくる」と投稿し、事業者向けページ [grok.com/bot-shopping-partner](https://grok.com/bot-shopping-partner) を案内しました。この投稿は1月1日早朝時点で約3,900件のいいねがついています。

ページの見出しは「Let Grok Bot bring you customers.」。人々はすでに Grok Bot に商品を探させ、薦めさせ、買わせている、だから Grok Bot に自社の商品を知ってもらい、買い物客に薦めてもらえるようにしよう、という内容です。

## ページに挙がっている3点

1. Grok Bot がチェックアウトの手順を進めて注文を完了する。
2. Bot のリクエストには署名が付くので、Grok Bot からのアクセスだと見分けられる。
3. カタログを追加すると、Grok Bot が新しい客に商品を見せる。

Grok Bot は Web Bot Auth という仕組みでリクエストに署名しています。ページは、CDN やボット管理ツール側でこのエージェントを許可するよう求めており、設定に使う Signature-Agent と Key directory の項目も載っています。

ページには架空の店「Northwind Supply」を例にしたデモ画面もあります。Grok Bot が新着商品を4つ紹介し、注文するかどうかを買い物客に聞く、という流れが示されています。

## 審査や費用は不明

申し込みに審査があるのか、費用がかかるのか、対応している国はどこか、といった点はページに書かれていません。

ECサイトが Grok Bot でどれだけ買い物しやすいかを採点するコミュニティ製 Bot も以前紹介しています（[関連記事](/news/store-grok-bot-ready/)）。今回の公式ページは、事業者側から Grok Bot にアクセスを許可する手順を示したものです。
