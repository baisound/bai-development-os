---
asset_id: H3-K23-H3-TROUBLESHOOTING
revision: 1
title: H3 周辺の動作不良と回避：絵文字で止まるキュー、読めない拡大部品、3090 で動かない Sage パッチ
knowledge_type: TROUBLESHOOTING
status: CANDIDATE
maturity: OBSERVATION
enforcement: ADVISORY
scope: Windows の ComfyUI（v0.45.x）で H3 の拡大・長尺部品を使う作業
applicability:
  role: [Builder]
  project_tags: [comfyui, windows, h3]
source_trust: EMPIRICAL（2026-12-01 の実障害と、回避後の完走）
sensitivity: INTERNAL
confidence: HIGH
provenance: 2026-12-01、PC B
evidence_refs:
  - bai-launcher PR #8（ComfyUI 起動に PYTHONIOENCODING=utf-8、マージ済み）
  - bai-local-image docs/implementation/H3_QUANT_LONG_HIRES.md §4
freshness:
  created_at: 2026-12-01
  updated_at: 2026-12-01
  review_due: 2027-03-01
relations:
  - K20
checksum: 未付与（正式取込時に canonical SHA-256 を算出する）
---

# H3 周辺の動作不良と回避

| 症状 | 原因 | 回避 |
|---|---|---|
| キューが進まず、止めても終わらない | 2D 拡大部品（Comfyui_Minimax_h3_latent_Upscaler）が絵文字を表示し、cp932 のコンソールで UnicodeEncodeError が起きて prompt_worker が死ぬ | ComfyUI の起動環境に `PYTHONIOENCODING=utf-8` を入れる（ランチャーの apps.json）。止まったときは python.exe をタスクマネージャーで終了し、ランチャーから起動し直す |
| 拡大モデルが読めない（UnboundLocalError） | core の LatentUpscaleModelLoader（v0.45.5）が minimax_h3_latent_upscaler_2d_conv_v1 を読めない | custom node Comfyui_Minimax_h3_latent_Upscaler を使う |
| Continuum の雛形が 3090 で動かない | 雛形に入っている KJNodes の Sage Attention パッチ。Spectrum ノードは未導入 | 両方を外す。ComfyUI 本体の `--use-sage-attention` は有効のまま |
| 参照つき生成で Turbo が効かない・崩れる | Turbo v1.2 は開始画像方式の専用 | 参照つき（ref2va）では ref2v v0.1 を使う |

## 補足

- リモート操作の都合：PC A から共有フォルダと HTTP 経由で PC B に届いても、PC B のプロセスは止めたり起動したりできない。キューが固まったときの再起動はオーナーの手が要る。この前提で、長い生成の前に起動環境を直しておく。
