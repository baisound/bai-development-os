---
asset_id: H3-K22-CANON-REF-STYLE-LEAK
revision: 1
title: 原画だけを参照にすると本人には寄るが画風も引き継ぐ：実写案件には実写の正本参照が要る
knowledge_type: LESSON_LEARNED
status: CANDIDATE
maturity: OBSERVATION
enforcement: ADVISORY
scope: 参照画像つきの動画生成（H3 ref2va など）で、キャラクターを原画に合わせる作業
applicability:
  role: [Orchestrator, Builder]
  project_tags: [video-production, character-consistency, h3, live-action]
source_trust: EMPIRICAL（テスト D 1 本、0・24・72・110 コマ目の顔を原画と比較）
sensitivity: INTERNAL
confidence: MEDIUM（1 本のみ）
provenance: 2026-12-01、オーナー選択「原画だけで動画を試す」
evidence_refs:
  - PC B h3quant\fix\faces_genga_vs_D_f0_24_72_110.png、fix\graphs\D_genga.json、D_prompt.txt
  - 原画：Higgsfield エレメント「バイサウンド」（char_w00）の 4 枚（全身 2、三面図、狐面）
freshness:
  created_at: 2026-12-01
  updated_at: 2026-12-01
  review_due: 2027-03-01
relations:
  - K21（開始画像が原因の失敗）
  - K15（第4バッチ：参照渡しでの実写静止画）
  - bai-local-image docs/integration/KREA2_ADOPTION_V4_JA.md（実写の参照画像づくりの候補）
checksum: 未付与（正式取込時に canonical SHA-256 を算出する）
---

# 原画だけを参照にすると、本人には寄るが画風も引き継ぐ

## 条件

開始画像なし。参照は原画 4 枚のみで、顔は原寸で参照する。1344x768、5 秒、seed 271828、int8、参照用 Turbo LoRA ref2v v0.1。v1.2 は開始画像方式の専用なので使わない。プロンプトは「実写」と指定し、顔が大きく映る構図にした。生成は 1 回だけ。

## 結果

| 項目 | 判定 |
|---|---|
| 顔の輪郭 | 似ている |
| 目の形 | 似ている。4 コマとも崩れない |
| 目の色と左右 | 合っている。落ち着いた灰と赤茶 |
| 狐面・赤い房・耳飾り・立ち襟と留め具 | 合っている |
| 画風 | **アニメ調**。「実写」の指定より原画の影響が勝った |

これまでのテストで、いちばん原画に近い結果になった。

## 教訓

1. 顔を合わせるには、作り直した中間画像より**原画そのものを参照にする**ほうが強い。
2. ただし参照は画風も運ぶ。実写の案件（V08 は「全部実写、アニメの絵を生成の参照にしない」）では、原画を直接参照にできない。**原画から実写の正本参照を作り**、本人だと判定されたものだけを参照に使う。
3. 実写の正本参照の作り方は、Krea 2 導入設計 v4（キャラ LoRA と 12 条件の本人判定）に沿って進める（2026-12-01 オーナー方針）。合格した静止画をテスト D と同じ条件で H3 に渡し、本人の顔と実写の画風が両立するかを確かめる。
