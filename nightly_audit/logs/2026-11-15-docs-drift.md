# 2026-11-15 docs-drift (host: ruth)

## 結論: 確証指摘 0 件 (PR なし)

## 調べた範囲 (前回基準線からの差分)
- **project_drone2** `e418898..ff6bff6`: #256 (前回 nightly PR) の merge と #257/#258/#259/#261-#264/#266。
  #260 で test/232-onboard_sl_exp ブランチ (onboard 実機 config 約 25 本、thrust_to_bodyrate 拡張など) が merge された。
  - docs の変更: `config/README.md` (#256)、`docs/REQUIRED_SENSORS.md` (36→35、前回の M52 を作者が修正)、
    `docs/sbc_onboard_setup.md` (MocapSensor の記述を MocapMavrosSensor `/vrpn/drone/pose` に変更、M54 対応)。
    新規 `docs/2026-09-11_px4_onboard_throttle_investigation.md` と `docs/px4_onboard_exp.parm`。
  - 新規 yaml の先頭コメントにある `dup all ...` 実行例約 30 箇所を照合した:
    - `EXP_AP px4/exp_onboard_*.yaml` 形式: `project_launch.sh:230` では "/" を含む引数はそのまま使われる。
      参照先の yaml はすべて実在する (bed1e8e で意図的に訂正済み)。
    - `SIM pid_cascade.yaml` → `sim/pid_cascade.yaml`、`SITL_GZ_PX4 sitl_gazebo_hlc_zirei.yaml` → `px4/`: いずれも実在する。
    - `extends:` の参照先 (例: `exp_onboard_hlc_kpro2.yaml:17`) も実在する。
  - investigation doc が参照する config (`ekf_dynamics_onboard/ned.yaml`、`hlc_px4_exp.yaml`、`hlc_predict.yaml`) はすべて実在する。
  - `sbc_onboard_setup.md` の `/vrpn/drone/pose` は `config/sensor_catalog.yaml:26` の mocap と一致する。
- **project_rf_rover** `12ecea99..e128abde`: 前回の nightly PR #475 が merge されただけ。新しい差分は無い。
- **acsl_infra** `9e0f8f6..e581b29`: #72 (派生イメージ再ビルド後の update_common) と #73 (base の project_common pin v0.8.0→v0.9.0)。
  `git grep "v0\.8\.0"` でヒットするのは `nightly_audit/logs/**` (対象外) だけで、本体の docs に旧 pin の記述は無い。

## 前回 PR の結果
- drone2 #256 と rover #475 はどちらも merge 済み。
- M52 (REQUIRED_SENSORS の本数) と M54/M55 (mocap トピック、readiness 名前空間) は作者が #261 などで解消した。

## 捨てた/要相談
- **M52 再燃 (要相談・軽微)** drone2 `docs/REQUIRED_SENSORS.md:42`「35 本」:
  #260 で px4/exp_onboard_* が増え、`^required_sensors:` を直接宣言している tracked yaml は現在 **43 本**ある。
  ほかに `extends:` で宣言を継承する yaml (kpro2/kpro3/dual/coop2 系) が多数ある。
  この文書は #255 時点の周知文であり、extends 継承分を数に入れるかも決まっていないため、正しい数は一意に定まらない。そのため PR にしない。
  数値を削るか「全て反映済み」だけを残すかは作者に判断してもらいたい。
- drone2 `project_launch.sh:177` は `MocapSensor: pose NOT received` を grep している。
  一方、onboard 構成の docs は MocapMavrosSensor の readiness 方式に変わった。
  これはドキュメントではなく実装 (deploy infra、編集不可) の問題なので、ros2-structure テーマで扱う候補として記録する。
- drone2 `config/README.md` のトップレベル config 一覧に、新しい px4/exp_onboard_* 群が載っていない。
  これは既知の網羅漏れで、追記には説明文の作成が必要なため対象外とする。
- 新規 investigation doc の過去コミット参照 (`059eb05` など) と gitignore 対象の `plot_flight_log.py` は、日付付きの記録なので指摘しない。

## 滞留 draft PR (drone2)
- #248 / #247 / #242 / #241 / #231 / #230 / #229 / #228 / #225 / #221 は DRAFT のまま。
- **#229 (HLC が 28 次元 xd を捨てる) は main の c6922ae/45dadc5「HLC が 28 次元 xd を受け付けず FF が落ちていたのを修正」で
  同じ問題が修正された可能性が高い。** 重複を確認したうえで close を推奨する。#242 と #228 も引き続き close 推奨。
- 既存の要相談 M9-M51 と M53 は、今回の差分では変化なし (再走査していない)。

## 次回基準線
rf_rover `e128abde` / drone2 `ff6bff6` / acsl_infra `e581b29`

## 権限メモ
- 拒否原文: "Permission to use Bash has been denied because Claude Code is running in don't ask mode."
  - `git grep -c "^required_sensors:" origin/main -- ... config/*.yaml` (pathspec にグロブ) → deny。
    グロブを外した同じコマンドは許可された。
- `git log` / `git diff --stat` / `git grep -n` / `gh pr list --json` は許可された。
