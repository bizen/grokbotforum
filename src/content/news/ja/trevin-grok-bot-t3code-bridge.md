---
title: "Trevin Chow 氏、Grok Bot と手元の T3 Code をつなぐ Bot テンプレート「T3 Code Bridge」を公開"
summary: "Trevin Chow 氏（@trevin）が、Grok Bot から MCP 経由で手元の T3 Code サーバーにつなぐ公開テンプレート「T3 Code Bridge」を発表した。Claude Code や Codex などすでに契約しているモデルを、Grok Bot 側から呼び出せるようにする。"
tags: ["テンプレート", "MCP", "開発"]
updated: 2026-12-28
published: 2026-12-28
xPost: https://x.com/trevin/status/2137039425867845663
sources:
  - url: https://x.com/trevin/status/2137039425867845663
    title: "Trevin Chow (@trevin): Giving your Grok Bot superpowers with T3Code"
---

Trevin Chow 氏（@trevin）が日本時間12月27日13時14分ごろ、X の記事機能で「Giving your Grok Bot superpowers with T3Code」を公開しました。あわせて、Grok Bot を手元の T3 Code サーバーに MCP でつなぐ公開 Bot テンプレート「T3 Code Bridge」も発表しています。

接続は T3 の設定画面（Settings > Connections）にある streamable HTTP のリレー URL を使い、OAuth 2.1・PKCE・使い捨てのペアリングコードで承認します。追加の API キーやローカルのブリッジスクリプト、Tailscale のルール設定は不要で、発行されたトークンはおよそ30日間有効です。

## 作った理由

Grok Bot はメモリ・カレンダー・メール・Slack につながった常時稼働のクラウド Bot を使えますが、サードパーティのモデルを呼ぶには Grok の契約に上乗せの料金がかかり、すでに払っている Claude Code や Codex のプランより割高になります。Grok Bot を手元の T3 Code につなぐことで、Claude Code、Codex、Grok Build、Gemini（Antigravity）、GitHub Copilot といった既存のモデル契約や、ローカルのスキル・プラグイン・リポジトリを Grok Bot から使えるようにする、というのが狙いです。

## 4つの使い方

記事では次の4つの使い方が紹介されています。

1. **Grok Bot の会話をそのまま複数モデルの合議にかける**：Grok Bot が同じプロンプトを `scratch: true` と厳格な JSON の `outputSchema` を指定して T3 Code 上の Claude・Codex・Gemini に並列で投げ、一致点と相違点をまとめて各 T3 スレッドへのリンクを添え、scratch スレッドは自動で片付けます。12月27日に T3 Code 0.1.18-nightly で行ったライブテストでは、Claude Opus 5.6 が8.2秒、gpt-6.1-sol を動かす Codex が18.7秒で完了しました。
2. **どの Grok Bot からもローカルのスキル・プラグインを使う**：各 T3 スレッドは、使っているマシン上のローカルスキル・プラグイン・リポジトリをそのまま引き継ぎます。複数 Bot 構成では、役割ごとの Bot（戦略担当、エンジニアリング担当、PRトリアージ担当など）が T3 Code Bridge にタスクの実行を頼み、結果を依頼元の Bot に戻せます。
3. **クラウドでの議論からローカルでの実装・批評ループへ**：Grok Bot 上のカレンダー・メール・Slack・メモから始まった作業を、承認後にローカルのリポジトリへ渡します。Grok Bot は主担当の T3 スレッドを1つ立て、T3 の `delegate_task` を使って2ラウンドまで別モデルをローカルの批評役として呼び込めます。
4. **個人の複数マシンをまたいだマシン固有の作業**：Xcode シミュレーターのようにローカルのツールが必要な作業は、自分のマシン上でそのまま動かします。複数台のコンピューターをつないでいる場合、紐づけた環境は `environmentId` で特定のマシンを指定し、そのマシンがスリープ中なら別のマシンに回さずそのまま失敗します。

## 技術的なポイント

起動前に `orchestrator_capabilities` を確認して使えるモデルと effort のスキーマを把握し、再試行で重複スレッドができないよう `clientRequestId` を付けています。10分未満で終わる短い処理は非ブロッキングの `t3_thread_wait`（`untilOutput: true` 付き）を使い、それより長い処理はネイティブの `event_source` ルーチン「T3 active-thread watch」に引き継いで、スレッドが完了・失敗・入力待ちになったときだけ起こすようにしています。

## 注意点

- 接続先のデスクトップは T3 Code を動かしたまま起動しておく必要があります（著者は Mac Studio を使用）。
- 権限確認のプロンプトは MCP 経由では承認できないため、無人で走らせる場合は基本的にフルアクセスを許可する設定が必要になります。
- 最初の OAuth ペアリングはデスクトップで行うことが勧められています。ペアリング画面が小さい画面幅だとスクロールできないことがあるためです。
