---
title: "Grok Bot がアプリを作って公開まで：1.11.3 で Apps、Outlook のメール起点ルーティン、OneNote"
summary: "Grok Bot が Web アプリを作り、ホスティングやデータベース、ログインごと公開できるようになった。12月14日付の changelog 1.11.3（1.11.2 を含む）では、Outlook のメール着信で動くルーティンや OneNote 連携、X Premium での Bot コンピューター提供も入った。"
tags: ["アップデート", "公式", "Apps"]
updated: 2026-12-16
published: 2026-12-16
xPost: https://x.com/bot/status/2132582066567123369
sources:
  - url: https://x.com/bot/status/2132582066567123369
    title: "Grok Bot (@bot) on X"
  - url: https://docs.grok.com/grok-bot/apps
    title: "Apps | SpaceXSI Docs"
  - url: https://grok.com/product/bot/changelog
    title: "Grok Bot changelog（1.11.3 / 1.11.2）"
  - url: https://x.com/elonmusk/status/2132729718835425443
    title: "Elon Musk on X"
---

Grok Bot 公式アカウント（@bot）が日本時間12月15日6時ごろ、「Grok Bot can now build and deploy apps」と投稿しました。ホスティング、データベース、ユーザーのサインインが最初から入った Web アプリを、Bot に作らせて公開できます。イーロン・マスクも同日「Make and manage apps with Grok @Bot」とポストしています。

## 仕組み

公式ドキュメントの Apps ページによると、流れはこうです。

- チャットで「アプリを作って」とはっきり頼むと、Bot が Grok Build の Cloud Agent に作業を渡す
- 新しい Origin リポジトリでゼロから作るほか、既存の GitHub リポジトリをデプロイすることもできる
- できあがるとプレビューと公開ボタンのあるトレイが出る。公開時に URL を選び（あとで変更可）、セキュリティチェックが走る
- チェックに通れば公開リンクが出る。通らなければ直すべき点が一覧で返ってくる。自分で公開を押すまで外には出ない
- データベースが要るアプリには Postgres が自動で用意される
- APIキーなどのシークレットは入力を求められるが、エージェントには値が見えない

公開範囲は「招待した人」「チーム」「公開」の3つです。個人プランでは、サインインなしの公開アプリも作れます。Teams と Enterprise では公開共有が初期状態でオフになっていて、管理者が Apps ダッシュボードでオンにします。

## 1.11.3 のほかの変更

changelog では 1.11.3 と 1.11.2 が同じ12月14日付で載っています。アプリまわりでは、Publish カード、App secrets カード、ライブラリの Apps セクションが追加されました。パスワード保護した公開アプリには、生成されたパスワードが Secrets カードに表示されます。

アプリ以外で目についたものです。

- 接続した Outlook アカウントに新しいメールが届いたら、すぐルーティンが動く
- OneNote を接続して、ノートブック、セクション、ページの読み書きができる
- X Premium プランの人にも、週ごとの上限つきで Bot コンピューターとルーティンが使える。上限に達したら SuperGrok にアップグレードできる
- 個人の Bot も、チームなしでスキルを覚えて持っておける（ライブラリに表示）

## 1.11.2 の主な変更

- チャットで「yes」と言うだけで、開いている承認カード1枚を承認できる（Yes や Pay を押すのと同じ）
- Outlook のメールと Greenhouse から添付ファイルをダウンロードできる
- 音声チャット中に、選んだ画面を見ながら話せる
- 通話の引き継ぎで Bot がこちらに電話をかけるとき、自分の国の番号からかけてくる
- チーム管理者が招待リンクを無効にできる

前回の [1.11.1](/news/grok-bot-v1-11-1/) で入った Point and Chat の不具合修正も、1.11.2 に含まれています。
