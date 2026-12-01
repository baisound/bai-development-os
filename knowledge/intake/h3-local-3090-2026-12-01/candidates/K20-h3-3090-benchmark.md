---
asset_id: H3-K20-H3-3090-BENCHMARK
revision: 1
title: H3 を RTX 3090 で動かす実測：量子化版・1080p 2 段・長くつなぐ（Continuum）
knowledge_type: BENCHMARK
status: CANDIDATE
maturity: OBSERVATION
enforcement: ADVISORY
scope: MiniMax H3 を 24GB GPU・RAM 32GB のローカル PC で使う作業
applicability:
  role: [Orchestrator, Builder]
  project_tags: [video-production, local-ai, comfyui, h3]
source_trust: EMPIRICAL（PC B での実測 4 件、同一入力・同一設定）
sensitivity: INTERNAL
confidence: HIGH
provenance: 2026-12-01、PC B（RTX 3090 24GB、RAM 32GB、ComfyUI v0.45.5、--use-sage-attention、--disable-pinned-memory）
evidence_refs:
  - PC B M:\BAI_AI\共有\_claude_work\h3quant\REPORT.md と graphs\（g768_int8.json、g1080_int8.json、continuum_2x5.json）
  - bai-local-image docs/implementation/H3_QUANT_LONG_HIRES.md
freshness:
  created_at: 2026-12-01
  updated_at: 2026-12-01
  review_due: 2027-03-01
relations:
  - K23（ここで使った部品の不具合と回避）
checksum: 未付与（正式取込時に canonical SHA-256 を算出する）
---

# H3 を RTX 3090 で動かす実測

## 要旨

- PC B の H3 は**もともと量子化版**で動いていた（本体 int8 convrot 21GB、文章エンコーダ nvfp4 15.7GB、VAE int8）。int4/int8 まぜ版（15.9GB）は 3090 では速さ・VRAM・画質ともほぼ同じなので **int8 のまま**にする。まぜ版は 16GB の GPU 向け。int4 単独版は配布元に無く、NVFP4 の本体は Blackwell 専用。
- 「RAM も使う」は ComfyUI が自動でしている（VRAM に入らない分を RAM へ退避）。限界は RAM 32GB と `--disable-pinned-memory`。
- 768p より上：768p で作った途中状態（latent）を H3 専用の 2D 拡大部品で 1920x1088 に広げ、4 ステップ作り直す **2 段生成**で、描き込まれた 1080p が出る。
- 15 秒より長く：**H3 Continuum**（MIT）が途中状態ごと次のかたまりへ引き継ぐ。5 秒×2 で顔が保たれ、つなぎ目（5.1 秒）は止め絵では見えない。

## 実測（共通：1344x768、5 秒、seed 271828、Turbo 4 ステップ v1.2、euler）

| テスト | モデル | 時間 | VRAM 最大 | RAM 最大 |
|---|---|---|---|---|
| 768p 画像から動画 | int8 | 166 s | 23.0 GB | 20.9 GB |
| 768p 画像から動画 | int4/int8 まぜ版 | 169 s | 23.0 GB | 22.1 GB |
| 1080p 2 段（→1920x1088） | int8 | 582 s | 23.6 GB | 23.3 GB |
| Continuum 5 秒×2 | int8 | 374 s | 23.1 GB | 26.1 GB |
| 参照のみ（原画 4 枚、K22） | int8・ref2v Turbo v0.1 | 356 s | 21.9 GB | 22.1 GB |

## 使い方の目安

1. 試し：768p・Turbo（約 3 分／5 秒）。
2. 仕上げ：1080p 2 段は 768p の約 3.5 倍の時間。気に入った seed だけに使う。
3. 長尺：Continuum は 5 秒あたり約 3 分。RAM が 26GB まで上がるので、ほかの重いアプリを閉じてから回す。
4. 1080p 2 段の第 2 段 sigma：0.9035, 0.8000, 0.6316, 0.3158, 0.0000。デコードは VAEDecodeTiled（512/64/32/8）。
5. H3 の利用条件：米国・EU・英国・韓国では使えない。商用サービスでは「MiniMax H3」の表示が要る。
