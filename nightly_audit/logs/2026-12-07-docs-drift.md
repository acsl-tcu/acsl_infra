# 2026-12-07 docs-drift (host: ruth)

## 結果
- **確証指摘: 0 件 / 開いた PR: なし** (指摘ゼロは成功扱い)
- 要相談: 2 件 (新規)。前回からの持ち越し: 1 件 (M52)

## 調べた範囲 (前回の基準線からの差分)
| repo | 前回の基準線 | 今回 (origin/main) | 差分 |
|---|---|---|---|
| project_rf_rover | e128abde | e128abde | なし |
| acsl_infra | e581b29 | e581b29 | なし |
| project_drone2 | 38453c4 | d0805509 | 169 ファイル (+26047/-803)。削除は `config/reference/sl_settle_ned.yaml` の 1 件だけで、リネームはない |

drone2 で確認したこと:
- md の差分 (README / AGENTS / CLAUDE / docs/*.md / README_triangle*.md)。大半は過去の監査 PR (#225 #241 #247 #285 ほか) の merge によるもの
- **新規の `gcs/README.md`** (197 行) を全部照合した。
  - `make_plan.py` のサブコマンド (search/transport/presets) と `--size`: 実在
  - places.yaml の地名 (ebisu, shibuya, shibakoen): 実在
  - `gcs/plans/`: 実在
  - `qgc_bridge.py` のフラグ (`--udp-out` `--tcp-bind` `--tcp-port` `--endpoint` `--no-restore` `--no-ros`): 実在
  - `isaac_sim/scripts/set_coop_origin.py` と `lib/terrain.py`: 実在
  - sensor_catalog の `coop_route` (/coop/transport_route): 実在
  - **乖離はなかった**
- README の Xmobi 節 (#280 は merge 済み):
  - `./setup x_mobility` → setup:86 に実在
  - `dup all Xmobi rl.yaml` → project_launch.sh:479 に実在
  - `config/xmobility/{normal,rl}.yaml` → 実在
  - → 前回の保留「Xmobi 記述は #280 待ち」は**解消**。usage 行 (project_launch.sh:560) にも Xmobi が入った
- 新しく入ったスクリプト・config (swarm_plateau 系、ferry/capture/depot、set_swarm、set_coop_*、run_swarm_plateau_headless 等) の先頭コメントにあるファイル参照
  - 抽出して実在を確認した: diag_coop_bridges.py / diag_coop_com.py / attach_motion.py / omni_sl_bridge.py / sl_landing_coop.yaml / hlc_sl_coop_iso_px4_exp.yaml / hlc_sl/README.md など
  - 全部実在した
- 消えた仕組みのキー名 (settle_unload / unload_time / regulate_z / preload.regulate) を md・yaml・py で検索した
  - membrane_recovery の `unload_time` は別 Tool のキーで、現役
  - docs/coop_pretension_state.md:93 の `preload.regulate` は、日付付き (2026-10-22) の状態記録の中にある
  - → どちらもドリフトではない

## 要相談 (自動修正の対象外: 書き直しが一意でない、または仕様の解釈が要る)
1. `config/reference/sl_settle_ned_onboard.yaml:2`
   - 書かれていること:「sl_settle_ned.yaml (exp_esp32_sl と共用, cableL 1.0) のコピーで cableL だけ違う」
   - 問題: コピー元の `sl_settle_ned.yaml` は 8bcf6cc0 で削除された。exp_esp32_sl の settle は `reference/sl_circle_ned.yaml` に移っている
   - PR にしなかった理由: 正しい直し方が一意でない (行を消すか、「旧 … (削除済み)」と書き換えるか)
   - 本体 (exp_onboard_sl*.yaml から参照されている) は現役
2. `config/reference/sl_circle_ned.yaml:1,8-10`
   - 書かれていること: 見出しは「flight フェーズ専用」。使い方には「takeoff/settle/landing の参照 … には一切影響しない」とある
   - 問題: 2026-12-01 から exp_esp32_sl.yaml の `phases.settle.reference` もこのファイルを指している。ファイル内にも `settle:` ブロックが追加されたので、説明が実態と食い違う
   - PR にしなかった理由: 説明の書き直しには仕様の解釈が要る
3. (持ち越し) M52 `docs/REQUIRED_SENSORS.md:42`
   - 書かれていること:「35 本」
   - 問題: 本数の数え直しに判断が要る

## 状態の更新
- 滞留していた audit 系の draft PR は drone2 で **0 件** (`gh pr list --search "audit in:head"` の結果は空)。#285 #286 #225 #241 #247 #248 #271 #230 は merge 済み
- 次回の基準線: **rf_rover e128abde / drone2 d0805509 / acsl_infra e581b29**

## 権限
- deny はなかった。素の git / grep / ls / gh pr list はすべて通った
