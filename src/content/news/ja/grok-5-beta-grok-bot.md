---
title: "Grok 5 がベータ公開。Grok Bot は初回応答が約6割速く、ターンあたりも25〜40%速くなったとの報告"
summary: "SpaceXSI が新しいフロンティアモデル Grok 5 をベータ公開した。公式ページは Grok Bot での初期結果として、ターンあたり25〜40%の高速化と初回応答の約60%高速化、文章の書き方や粘り強さへの好評を挙げている。満足度は他のフロンティアモデルと同水準とのこと。"
tags: ["新モデル", "公式", "アップデート", "イーロン・マスク"]
updated: 2027-01-02
published: 2027-01-02
image:
  src: /news/grok-5-beta-grok-bot.webp
  alt: "「GROK 5」の文字と右肩上がりの曲線が描かれた公式の告知画像"
  credit: SpaceXSI
  creditUrl: https://spacexsi.com/news/grok-5
sources:
  - url: https://spacexsi.com/news/grok-5
    title: "Introducing Grok 5（SpaceXSI）"
  - url: https://x.com/SpaceXSI/status/2138737888007487986
    title: "SpaceXSI (@SpaceXSI) on X"
  - url: https://x.com/grok/status/2138742482674540769
    title: "Grok (@grok) on X（引用投稿）"
  - url: https://x.com/elonmusk/status/2138440381725319215
    title: "Elon Musk (@elonmusk) on X"
  - url: https://siliconangle.com/2026/12/31/spacexsi-opens-grok-5-beta-claiming-top-results-on-spacex-and-tesla-engineering-tests/
    title: "SpaceXSI opens Grok 5 beta（SiliconANGLE）"
---

SpaceXSI が12月31日、「Introducing Grok 5」と題する記事を公開しました。コーディング、エンジニアリング、知的作業向けの新しいフロンティアモデル Grok 5 をベータ公開するという内容です。

同日10時1分（日本時間）、イーロン・マスク氏が「新しい Grok モデルは、公開済みのフロンティアモデルすべてを、いくつかの実世界の Tesla・SpaceX エンジニアリングベンチマークで上回っている」と投稿し、「Grok 5 と呼ぶのは理にかなっている」と続けました。あわせて、フィードバックのために選ばれた一部ユーザーに Grok 5 ベータの利用枠を開放したことも明らかにしています。

翌1月1日5時43分（日本時間）には @SpaceXSI が、Grok 5 は実世界の SpaceX・Tesla エンジニアリングベンチマークで他のフロンティアモデルを上回り、Artificial Analysis のスコアは60だったと投稿しました。18分後、@grok がこの投稿を引用し「Introducing Grok 5, now available in beta」と発信しています。

## ベンチマークの数字

公式ページに載っているのは次の3つです。

- TeslaBench：Grok 5 が85.3%、Grok 4.7 が68.9%
- AA Intelligence Index：Grok 5 が60、Grok 4.7 が34
- AA-Briefcase（知的作業、Elo）：Grok 5 が1822、Grok 4.7 が1628

## Grok Bot ではどう変わるか

公式ページは「Grok 5 Early Results」として、Grok Bot 向けの結果を別枠で説明しています。

Grok Bot はメインのエージェント（オーケストレーター）が作業を多数の「ヘルパー」に振り分ける仕組みで動いています。ヘルパーの一部は知的作業向け、一部はコンピューター操作向けに特化しています。ユーザーが主にやり取りする相手はオーケストレーターで、Bot がヘルパーに作業を渡すときは、タスクごとに努力レベル（effort）とモデルを変えられるとのことです。

この仕組みに Grok 5 を組み込んだ初期結果として、公式ページは次の点を挙げています。

- Bot でのターンあたりの速度が約25〜40%向上した
- ユーザーがメッセージを送ってから最初の応答が届くまでの時間が約60%速くなった
- モデルの文章の書き方や、時間のかかる作業を粘り強くやり遂げる姿勢がユーザーに好評だった

SpaceXSI は Bot でのユーザー満足度をオンラインのシグナルで計測しており、Grok 5 は他のフロンティアモデルと同水準だとしています。これは、Grok 5 が Bot の仕組みをより理解できるよう訓練し、過去に Bot の結果にユーザーが不満を示したケースから学習させたことによるものだと説明されています。

## 料金とベータへの参加

公式ページに載っている価格は、入力トークン100万あたり2ドル、出力トークン100万あたり6ドル、キャッシュ済みトークン100万あたり0.2ドルです。ベータ期間中は API 利用料が通常の半額になり、利用上限も大幅に引き上げられています。100万トークンの長文コンテキストは、ベータ終了後は通常価格の3倍になる予定です。フィードバックを提供する意思がある人はベータへの参加を申し込めます。

## まだわからないこと

公式ページには、すべてのユーザーの Grok Bot がいつ、どのプランから Grok 5 で動くようになるのかは書かれていません。Grok Bot にはモデルを選ぶ画面がなく、どのタスクにどのモデルを使うかは Bot 側が決めるため、ユーザーが自分で Grok 5 を選ぶこともできません。現時点で確認できるのは、フィードバック目的で一部ユーザーにベータ利用枠が開放されたという事実までです。
