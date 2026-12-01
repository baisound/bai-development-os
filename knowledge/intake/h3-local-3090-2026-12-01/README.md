# H3 ローカル（RTX 3090）テスト結果 — KnowledgeOS 候補（第5バッチ）

作成： 2026-12-01。状態： 候補（CANDIDATE）。ACTIVE 化はしていない。
投入先： `knowledge/intake/h3-local-3090-2026-12-01/candidates/`
経緯： bai-local-image で MiniMax H3（ローカル動画モデル）を PC B（RTX 3090 24GB・RAM 32GB）で動かす検証（2026-11-28〜12-01）。量子化版の比較、768p より上の解像度、15 秒より長い動画、キャラクターの顔の一致を試した。オーナーの指示（2026-12-01「H3テスト結果ページ結果はナレッジとして BAI-Development-OS へ」）で、結果ページ（非公開 Artifact「H3 テスト結果」）の内容をナレッジ候補として残す。形式は第1〜第4バッチと同じ（TASK-005 §5.1 の必須フィールドを YAML フロントマターに写した Markdown）。
個人情報は含めていない。

## ファイル一覧

| ID | タイトル | Type | 根拠 |
|---|---|---|---|
| K20 | H3 を RTX 3090 で動かす実測：量子化版・1080p 2 段・長くつなぐ（Continuum） | BENCHMARK | 2026-12-01 PC B の 4 テスト（同一画像・seed・設定） |
| K21 | 動画の顔が別人になる原因は開始画像：生成前に原画と開始画像を照合する | FAILURE_CASE | テスト A/B/C の全件不合格（オーナー指摘 2026-12-01）と原因の切り分け |
| K22 | 原画だけを参照にすると本人には寄るが画風も引き継ぐ：実写案件には実写の正本参照が要る | LESSON_LEARNED | テスト D（原画 4 枚のみ参照）の項目別判定 |
| K23 | H3 周辺の動作不良と回避：絵文字で止まるキュー、読めない拡大部品、3090 で動かない Sage パッチ | TROUBLESHOOTING | 2026-12-01 の実障害 3 件と回避後の完走 |

## 正本の所在

- 設計書：bai-local-image `docs/implementation/H3_QUANT_LONG_HIRES.md`
- 実ファイル：PC B `M:\BAI_AI\共有\_claude_work\h3quant\`（REPORT.md、graphs\、fix\、genga\、phone\h3-results.html）
- 結果ページ（非公開）：https://claude.ai/artifact/BAb1U5MqvptSbew278baor
