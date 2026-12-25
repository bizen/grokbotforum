---
title: "Grok Bot がローカル MCP コネクタに対応、Blender や Unity など手元 PC のツールへ直接接続"
summary: "Grok Bot が自分の PC 上で動くローカル MCP サーバーやツールへの直接接続に対応した。クラウド公開やトンネルなしで Blender や Unity などを操作でき、接続は追加した端末の個人チャットに限定される。"
tags: ["新機能", "MCP", "デスクトップ"]
updated: 2026-12-26
published: 2026-12-26
xPost: https://x.com/kiaraplds/status/2135727970148847800
sources:
  - url: https://x.com/kiaraplds/status/2135727970148847800
    title: "Kiara (@kiaraplds) on X"
  - url: https://docs.grok.com/grok-bot/computer-and-apps#connect-an-app
    title: "Connect an app - Grok Bot Docs"
---

SpaceXSI の Field Engineer である Kiara 氏（@kiaraplds）が日本時間12月23日22時23分ごろ、Grok Bot で「Local Connectors」が使えるようになったと X で発表しました。

## これまでの制約

これまでカスタム MCP サーバーを Grok Bot につなぐには、リモートにホストするか、インターネットへトンネルを張る必要がありました。

## できること

ローカルコネクタにより、自分の PC 上で動くカスタム CLI スクリプト、localhost の Web サーバー、Blender、Unity、Unreal Engine、Roblox Studio などのローカル MCP ツール・サーバーへ、クラウドへ公開せず直接接続できます。使い方は、Grok Bot デスクトップアプリの「Connect apps」から「Add a custom connector」を選ぶ（またはチャットで追加して承認カードを確認する）形で、ローカルのコマンドまたは localhost サーバーを指定し、権限レベルを選びます。

公式ドキュメント（docs.grok.com/grok-bot/computer-and-apps#connect-an-app）にも、デスクトップアプリの「Add a custom connector」で Remote HTTPS または Command を選んでカスタムコネクタを追加する手順が記載されています。

## セキュリティと権限

- コネクタごとに独立した権限設定があり、ローカルのシェルやファイル、コンピュータ操作とは別枠で管理されます。実行前に確認を求める承認にも対応しています。
- 接続は追加した端末に紐づけられ、個人のチャットでのみ動作します。Team Bot、共有チャンネル、定期実行の Routine では動きません。
- 認証情報はクラウドではなく OS のキーチェーンに暗号化保存され、プレビューや出力からシークレットは自動で除去されます。
- Enterprise チーム向けには既定でオフになっており、管理者による許可リスト、権限の上限設定、OS サンドボックス、ペイロードを含まない監査ログ、Privacy Mode に対応しています。
