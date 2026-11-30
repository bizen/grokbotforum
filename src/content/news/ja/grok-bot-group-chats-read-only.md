---
title: "Grok Bot のグループチャットが読み取り専用に。使いすぎを防ぐ移行ガイドも予告"
summary: "SpaceXSI の eric zakariasson さんが、グループチャットを読み取り専用にすると投稿した。部屋の全 Bot が全メッセージを読むため使用量がかさみやすく、代わりにメイン Bot 1体から他の Bot に仕事を振る形を勧めている。"
tags: ["アップデート", "グループ", "使用量"]
updated: 2026-12-01
published: 2026-12-01
xPost: https://x.com/ericzakariasson/status/2127466884501029343
sources:
  - url: https://x.com/ericzakariasson/status/2127458558119706729
    title: "eric zakariasson (@ericzakariasson) on X"
  - url: https://x.com/ericzakariasson/status/2127466884501029343
    title: "eric zakariasson (@ericzakariasson) on X（続報）"
  - url: https://x.com/MichaelHyatt/status/2127376819888312595
    title: "Michael Hyatt (@MichaelHyatt) on X"
  - url: https://x.com/dar_gagnon/status/2127363562133754235
    title: "dar_gagnon (@dar_gagnon) on X"
  - url: https://x.com/kinopee_ai/status/2127459551926776196
    title: "Kinopee (@kinopee_ai) on X"
---

SpaceXSI の eric zakariasson さん（@ericzakariasson）が、日本時間12月1日2時43分に「グループチャットを今日から読み取り専用にした」と投稿しました。続けて3時16分には「まもなく読み取り専用にする。さらなる案内と移行ガイドも出す」とも書いており、2本の投稿で時期の表現が少しずれています。

## 読み取り専用にする理由

zakariasson さんによると、グループチャットは部屋にいる Bot 全員がすべてのメッセージを読む仕組みのため、使用量を一気に消費してしまうとのことです。1体のメイン Bot が窓口になり、必要な Bot にだけ仕事を振る形のほうが連携もうまくいく、としています。

## 移行のヒントとして挙げられていること

- メイン Bot を1体決めてコーディネーター役にし、専門の Bot に直接仕事を渡すよう頼む。これなら必要な Bot だけが起きる。
- ルールはスキルにする。作り方は Bot に頼めばよい。
- プロジェクトの共有状態は Bot のコンピューター上のファイルに置く。全 Bot が同じコンピューターを共有しているので、チャットのたびに同じ説明を繰り返さなくても同期できる。
- それでも Bot と人が一緒に働く様子を見られる共有の部屋が欲しければ、Slack か Microsoft Teams のチャンネルに Bot を追加する。

## 反応

Michael Hyatt さん（@MichaelHyatt）は、朝起きたら Grok Bot から「Group Chats are going away（グループチャットがなくなる）」という通知が来ていたと投稿しました。Bot のワークフローを全部グループチャット前提で組んでいたため残念だとし、再考してほしいと書いています。この投稿は dar_gagnon さん（@dar_gagnon）の「約7体の Bot チームをグループチャットで動かしている、廃止を撤回してほしい」という投稿を引用したものです。

日本からは、Kinopee さん（@kinopee_ai）が「グループチャットが読み取り専用になった。トークン消費が激しいことから作成ボタンが削除されていたが、廃止に向けて進んでいると思われる」と投稿しています。

グループチャットの仕組み自体は[用語集のページ](/glossary/group-chat/)と[公式ドキュメントの解説](/docs/chat-and-collaboration/)でも扱っています。
