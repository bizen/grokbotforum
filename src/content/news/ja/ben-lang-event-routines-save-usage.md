---
title: "定期チェックのルーティンをイベント起動に。SpaceXSI の Ben Lang さんが使用量を節約するコツを紹介"
summary: "SpaceXSI の Ben Lang さんが、Grok Bot の使用量を節約するコツとして、メインの Bot に頼んで全部の Bot のルーティンをイベント起動に切り替えるよう X に投稿した。同じく SpaceXSI の romit さんは、自分たちの HR チームではトークンの使用量が94%減ったと書いている。"
tags: ["使い方", "使用量", "公式", "海外"]
updated: 2026-12-04
published: 2026-12-04
xPost: https://x.com/benln/status/2128488290630193591
sources:
  - url: https://x.com/benln/status/2128488290630193591
    title: "Ben Lang (@benln) on X"
  - url: https://x.com/romitmirchi/status/2128494660591263910
    title: "romit (@romitmirchi) on X"
  - url: https://x.com/bot/status/2127825509849743636
    title: "Grok Bot (@bot) on X"
---

SpaceXSI の Ben Lang さん（@benln）が日本時間12月3日22時55分、「Grok Bot の使用量を節約するコツ」として、メインの Bot に全部の Bot のルーティンを「これ」に切り替えてもらおう、と X に投稿しました。「これ」は、公式アカウント @bot が12月2日に出した「Grok Bot はイベントが起きた瞬間に動くようになった」という投稿です。

イベント起動のルーティンは [v1.4.0](/news/grok-bot-v1-4-0/) で入りました。メールの受信や Slack の投稿、新しいプルリクエストといったイベントが来たときだけ動くので、何も起きていないのにアプリを見に行く定期チェックの分を使わずに済みます。

同じく SpaceXSI の romit さん（@romitmirchi）は、自分たちの HR チームではトークンの使用量が94%減ったと投稿しています。やり方として挙げているのは次の3つです。

1. Bot をアップデートする
2. @bot の投稿をコピーする
3. Bot に貼り付けて「update our routines」と言う

これで、ルーティンが決まった時間に動くのではなく、何か起きたときだけ起動するようになる、と romit さんは書いています。94%は romit さんのチームの数字なので、どれだけ減るかはルーティンの中身によって変わります。毎朝のまとめのように時間で動かしたいものは、そのまま定期実行に残しておくのがよさそうです。
