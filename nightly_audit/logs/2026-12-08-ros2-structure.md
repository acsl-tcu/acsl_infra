# 2026-12-08 ros2-structure (ホスト ruth)

## 範囲
- 基準線 (11-27 run): rf_rover e128abde / drone2 38453c4。
- rf_rover: `git log e128abde..origin/main` は空。**差分なしのため走査不要**。
- drone2: 38453c4..d0805509。
  - 変更ファイル: config 43 / tools 35。
  - 主な PR: #283 #286 #288 #289 #290 #292-#299。

## 柱1 (module: 解決)
- config 内の `module:` 登録を全件抽出した (`[a-z0-9_]` で取りこぼし対策済み)。
- 基準線以降の新規は4件。いずれも実ファイル + クラス + `def step(` に解決した。
  - `estimator.load_share_estimator.LoadShareEstimator` (:60, step :117)
  - `reference.depot_return_reference.DepotReturnReference` (:51, step :186)
  - `reference.sequence_reference.SequenceReference` (:87, step :136)
  - `reference.ferry_reference.FerryReference` (:85, step :683)
- **既存分を含めて欠落なし。**

## 柱2 (yaml 参照)
- 変更された config 20 本から `*.yaml` のパス参照を抽出した。
- 実在を確認したのは、パス形式の一意な参照先 46 件。**全件実在**。
- 削除された `reference/sl_settle_ned.yaml` を参照しているのは、`sl_settle_ned_onboard.yaml:2` のコメントだけ (docs-drift で既出)。include / reference の参照は無い。

## 柱3 / 後追い変更の取りこぼし (メモの重点観点)
c00dfd7f で、参照の `regulate_z` / `preload.regulate` / `scale_with_share` が HLC-SL へ移った。これを受けて、HLC-SL を使う制御器 yaml を全部当てた。

- 移行済み: hlc_sl_coop / hlc_sl_coop_ferry / hlc_sl_coop_membrane / hlc_sl_triangle。
- **取りこぼし (確証 → PR)**: `controller/hlc_sl_membrane_recovery.yaml`。
  - `omni/coop_sl_membrane_recovery.yaml` で flight の HLC-SL として使われる。
  - 参照は `sl_coop_flight_membrane.yaml` で、`base` は deep merge (`sl_coop_reference.py:106-124`) なので、移行前は ki 0.5 の積分が効いていた。
  - 移行後は既定の `z_integral_gain 0.0` (`hlc_sl_controller.py:413`) になり、積分が無効になっている。
- 影響なしと判定した構成:
  - 他の reference yaml で `base:` を使うのは membrane だけ。
  - `sl_coop_flight_ned.yaml` (実機協調) と `sl_circle_ned.yaml` (単機円) には、元から regulate 系のキーが無い。
  - 残っている `unload_time` は `membrane_recovery.yaml` のもので、MembraneRecoveryReference 自身が使うキー。

## 開いた PR
- **drone2 #300 (draft)**: https://github.com/acsl-tcu/project_drone2/pull/300
  - 内容: `hlc_sl_membrane_recovery.yaml` に、`hlc_sl_coop_membrane.yaml` と同じ値を追加した (config のみ)。
    - `z_integral_gain 0.5`
    - `z_integral_limit 0.5`
    - `preload_regulate {ki 0, kp 0, force_max 3.0}`
  - 検証:
    - 静的に行ったこと: 親の制御器 yaml と入れ子の形が同じことを確認した。
    - 実施できなかったこと: yaml パースと SIM。過去の実測で python3 と docker run は deny のため。PR 本文に明記した。
  - ラベル `nightly-audit`: 付けていない。過去の実測 (08-08) でラベル系が全 deny のため。

## 要相談 (PR にしない)
- **M59**: `config/reference/.sl_ref_ned.yaml.swp` (vim のスワップ、12KB) がコミットされている。
  - 範囲 38453c4..d0805509 のどこかのコミットで入った。
  - 削除には `git rm` が要るが、夜間環境では deny。手動で消して `.gitignore` に `*.swp` を足すことを推奨する。
- **M60**: `sim/coop_sl.yaml` (SIM のスモーク、extends `hlc_sl.yaml`) の flight は `sl_coop_flight.yaml` を使う。
  - 移行前は参照の `regulate_z ki 0.5` が効いていた。移行後は単機 SL の制御器 `controller/hlc_sl.yaml` に z_integral が無く、無効になっている。
  - SIM plant にはモデル誤差が無いので実害は小さい。
  - 単機の制御器 yaml (他の構成と共有) に協調の積分を足すかは設計判断なので、要相談とする。
- 持ち越し (未解消、今回は再検証していない): M56 (HLC NED yaw 微分符号) / M57 (drone_main:556 のフォールバック) / M58 (rl_cmd_sensor の contract)。
  - #283 は merge 済み。M58 が解消したかは次回確認する。

## 捨てた候補
- triangle で z 積分の既定フェーズが `[flight]` から `[flight, settle]` に変わった件: c00dfd7f の意図的な変更 (コミットメッセージに記載)。
- 新しい制御器の preload_regulate.force_max 既定 2.0 と、膜の予張力 2.0 の頭打ち: `F0 > fmax` のときだけ警告・頭打ちになり、等しい場合は影響しない。recovery では PR の中で 3.0 にそろえた。

## 次回の基準線
- rf_rover e128abde / drone2 d0805509
