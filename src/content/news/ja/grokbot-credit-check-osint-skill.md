---
title: "Grok Bot でX上の人物やスタートアップの信用調査を自動化する OSINT スキル「Grokbot-Credit-Check」公開"
summary: "日本の開発者 Hikari∣LocalLLM⚡ 氏が、X・GitHub・法人情報などを突き合わせて信用スコアを出す Grok Bot 向け OSINT スキル「Grokbot-Credit-Check」を MIT ライセンスで公開した。"
tags: ["OSS", "スキル", "日本"]
updated: 2026-12-27
published: 2026-12-27
xPost: https://x.com/Hikari_07_jp/status/2136772403133116880
sources:
  - url: https://github.com/hikarioyama/Grokbot-Credit-Check
    title: "hikarioyama/Grokbot-Credit-Check (GitHub)"
  - url: https://x.com/Hikari_07_jp/status/2136772403133116880
    title: "Hikari∣LocalLLM⚡ (@Hikari_07_jp) on X"
---

日本の開発者 Hikari∣LocalLLM⚡ 氏（@Hikari_07_jp）が日本時間12月26日19時33分ごろ、X 上で活動する人物やスタートアップ企業の信用調査を行う Grok Bot 向けスキル「Grokbot-Credit-Check」を GitHub で公開しました。ライセンスは MIT です。投稿は公開から数時間で380件を超えるいいねと、50件を超えるリポストを集めています。

## 作った理由

同氏によると、DM で届く問い合わせの中には、取引先の3倍以上の割合で怪しい企業が含まれていたことがあるといいます。X の情報を広く調べられる Grok Bot の特性を活かしてこのスキルを作り、実際に地雷となる取引先を避けるのに役立ったと述べています。

## 仕組みと調査対象

Orchestrator と役割別のサブエージェント群（role-based subagent swarm）が、公開されている主張を一次情報と突き合わせる構成です。README によると、主な調査対象は次の通りです。

- X・GitHub・LinkedIn 上の経歴や関係者、過去のプロジェクト
- 法人登記や財務、公的資料
- インフラや DNS（共有 IP、CT ログ、Wayback Machine の変更履歴、求人情報、ドキュメントとマーケティング表記の整合性など）
- 料金プランや規約、SLA、実際のユーザーの反応

## 出力と使い方

レポートの冒頭には0〜10の Credibility Score（信用スコア）と、取引可否を示す1行判定（safe to transact／walk away）を置き、そのあとに一次情報に基づく根拠を並べます。

使うには、リポジトリの `SKILL.md` を Grok Bot（または Cursor）にインポートし、`/startup-credit-check <@handle, person, or startup name>` と入力します。

README には、公開されている一次情報のみを対象にしているため、ビジネス上・法的な判断の前には直接裏取りを行うよう明記されています。
