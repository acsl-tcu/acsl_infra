# 2026-11-16 ros2-structure (ホスト: ruth)

## 範囲
差分の基準点:
- rf_rover: 12ecea99 → **e128abde**
- drone2: e418898 → **ff6bff6**

### rf_rover
- 差分は docs の 4 ファイルのみ (#475)。config/ と tools/ に変更がないため、この軸で新しく見るものはない。指摘 0。

### drone2
- test/232 (#260) をはじめ #258–#266 が入った。config/packages の差分は 204 ファイル (+14.5k)。
- 3 本柱の走査は、Explore 3 本を並列に出して (Grep/Read のみ) 全件を対象に行った。

## 結果

### 柱1: module 解決 — 0 件
- `module:` は 259 件 (コメント 2 件を除く)。異なる文字列は 35 種。
- 35 種すべてが、実在するファイル + クラス + そのクラスの `def step(` に解決した。
  - 新しく増えたもの: pid_cascade の 4 クラス (Position/Velocity/Attitude/RatePID)、MocapCoopSLSensor、MocapMavrosSensor。
- reference の `type` 値もすべてコードが受け付ける値だった。
  - TimeVaryingReference: circle / lemniscate / expression / ptop / hover。
  - sl_trajectory: circle / p2p / hover。
  - zirei/*.yaml の expression 5 本と ptop_ned_1p0m の ptop も含む。

### 柱2: yaml 参照 — 0 件
- yaml 226 ファイルを対象に、パス参照 306 件がすべて実在した。
  - 内訳: extends 26 / include 145 / phase reference 126 / config_file 9。
- 短名の参照もすべて解決した (vehicle: 30 件で 9 種、backend、phase のツール名、estimator `type: direct`)。
- plot_log.py が固定名で参照する plot yaml 11 本も、すべて実在した。
- 参考 (指摘ではない): `include.reference` が指す先に `tools:` を持たない yaml がある。drone_main.py:504 は `tools` しか読まないため、この 13 件は効いていない (無害。同じ reference は phases 経由で読み込まれる)。例は px4/sitl_gazebo_hlc*.yaml:38-44 と ardupilot/sitl.yaml:58。いずれも既存の書き方で、今回の差分で新しく生じたものではない。

### 柱3: 契約 / readiness — 1 件 (PR 化)
- readiness: top-level 46 本を extends を辿って照合した。sensor の購読トピックと sensor_catalog の topic (kpro/kpro2/kpro3、load/load2/load3/payload) は全件一致した。
- tool の config キー: thrust_to_bodyrate / HLC 系 18 yaml / pid_cascade / mocap 系 / reference 44 yaml を照合した。綴り違いはなかった。
- **確証あり**: `px4/exp_onboard_imu_kpro2.yaml` / `_kpro3.yaml` で `MocapMavrosSensor` に `arm_check: true` と `timing_metadata: true` が抜けている。
  - 親の `exp_onboard_imu.yaml:91,93` には 2026-10-22 に追加されたが、子は sensor.tools を丸ごと書き直しているため継承されていない (`drone_main.py:103-114` の deep merge はリストを置換する)。
  - kpro2 のコメント (:40-41) は「topic 以外同一。合わせる」としている。
  - ほかの kpro2/kpro3 系 config 7 本はすべて `arm_check: true` を持っている。
  - → **draft PR https://github.com/acsl-tcu/project_drone2/pull/271**

## 開いた PR
- drone2 #271 `audit/ros2-structure-imu-kpro23-arm-check`
  - 内容: kpro2/kpro3 imu の arm_check と timing_metadata を戻す。config のみ、+10 行。
  - 変更の向き: arm 前に品質不良なら arm を拒否するだけで、飛行中の挙動は変わらない。
  - 検証: 静的のみ。キー名とインデントを照合した。
    - `python3 -I -c "import yaml..."` は deny された。拒否メッセージ原文: "Permission to use Bash has been denied because Claude Code is running in don't ask mode."
  - ラベル: 付けていない。ラベル系の操作は 08-08 の実測で全て deny だったため。

## 捨てた候補 / 不確実
- **sensor の結果を `@tool_contract` の inputs で宣言せずに取得している**: 該当は thrust_to_bodyrate.py:579、step_timing.py:21、sl_land_guard.py:68-69。
  - 宣言を強制するのは framework (common/、ローカル非存在) で、強制されるかどうかを確証できない。
  - これらの config で実際に飛行実績がある。
  - → 捨てる (要相談に入れるほどでもない)。
- **sl_land_guard**: config 上の `land_guard:` はすべてコメントアウトされており、どの経路でも無効。不整合は起こり得ない。
- **コメント `# hover | circle | lemniscate`**: p2p/ptop/expression が漏れている。docs の不足で、壊れてはいない → docs-drift の領分。

## 持ち越しの確認
- drone2 #257 は merge 済み。M54/M55 は #261 で解消。
- drone2 #230 (SL 離陸の `_z_stop` リセット漏れ): main で `on_activate()` が `_z_stop` も捨てるようになった (sl_takeoff_reference.py:203-216)。再離陸の経路は塞がった。
  - 残るのはフェーズ外の step 経路 (:251-259) で、ここでは今も `_z_stop` を捨てない。ただし休眠中は step が呼ばれない。
  - **実害は事実上ない → close 推奨**。
- drone2 の滞留 audit PR: #247/#248/#242/#241/#231/#230/#229/#228/#225 は open のまま。
  - #229 は docs-drift の 11-15 run で、main c6922ae と重複している疑いあり (close 推奨)。
  - #242 は close 推奨を継続。
- rf_rover の滞留 #465/#464/#463/#447/#446/#445/#443/#442/#441 は変化なし。

## 次回の基準線
rf_rover e128abde / drone2 ff6bff6
