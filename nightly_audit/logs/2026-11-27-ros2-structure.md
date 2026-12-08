# 2026-11-27 ros2-structure (ホスト: ruth)

## 調べた範囲
| リポ | 差分の範囲 | 中身 |
|---|---|---|
| rf_rover | `e128abde..origin/main` | 差分なし、走査対象なし |
| drone2 | `ff6bff6..38453c4` | #272 膜、#273-#276/#278 RL・X-Mobility・HLC、#281/#282 三角梁 |

- drone2 の差分は packages/config の 67 ファイル。
- 走査は Explore 2 本 (柱1+2 / 柱3) で行い、指摘はメインループで裏取りした。

### 網羅
- **柱1**: 新規・変更 config の module 登録 24 件 (13 クラス)。全件が実ファイル・クラス・`step()` に解決。
  - `SLLandingReference` は `LandingReference` 継承。
- **柱2**: yaml 参照 33 件。全件解決。
  - 内訳: base 1 / extends 4 / include 11 / phase reference 17。
  - vehicle 参照 10 件も解決。
  - `config/xmobility/` への移動で、旧トップレベル `normal.yaml`/`rl.yaml` を指す参照は残っていない。
- **柱3**: 新規 tool の producer/consumer キーは整合。
  - `membrane_fleet`、recovery の metadata、RL の `xd`/`yaw_d`/`velocity_d`。
  - config キーの綴り、topic/QoS、import も整合。

## 確証指摘 → PR
1. **drone2 #286 (draft)**: https://github.com/acsl-tcu/project_drone2/pull/286
   - 内容: `controller/hlc_sl_membrane_recovery.yaml` に `preload_dst_max: 5.0` が無い。
   - 6e72f8f (11-16) で drag_ff を足したとき、上限を 5N に広げたのは `hlc_sl_coop_membrane.yaml` だけだった。
   - recovery 設定 (`omni/coop_sl_membrane_recovery.yaml`) は controller だけ差し替え、reference (drag_ff 3.5 + 予張力 2.0) は継承する。そのため合計が既定の 3N/軸 で clip される。
   - #271 と同じ型の「親の後追い変更が子に伝わらない」問題。
   - 検証: キーが `@config_params` に宣言されていること、インデントを目視で確認。
   - 未実施: python (YAML パース) は deny のため実行できず。
   - ラベル `nightly-audit` は付与していない (ラベル系 deny の既知事項)。

## 要相談 (PR 化せず)
- **M56 HLCController の NED→ENU 変換で yaw の高階微分の符号を反転していない**
  - 該当: `hlc_controller.py:278-282` の `_xd_ned_to_enu`。`ENU yaw = π/2 − NED yaw` なので微分は全て反転すべき。
  - 現状は idx7 (dyaw) だけ反転し、idx11/15/19 (ddyaw/dddyaw/ddddyaw) はそのまま `Us.py:16` (`ddXd4 = in2[:,11]`) へ渡る。
  - 実害: #276 の `RLReference` (`rl_reference.py:189,191`) が非ゼロの ddyaw/dddyaw を出す。xmobility 構成 (`hlc_xmobility.yaml`、frame 既定 NED) で yaw の FF が逆符号になる。
  - 修正案: `for i in [7, 11, 15, 19]: out[i] = -out[i]`。
  - PR にしなかった理由: 制御則の挙動が変わる。さらにこの環境では python の py_compile も docker での lint も deny され、無検証になるため。
  - 拒否メッセージ原文: "Permission to use Bash has been denied because Claude Code is running in don't ask mode."
- **M57 `drone_main.py:556` のフォールバック参照**
  - `drone2.tools.reference.takeoff_reference.LandingReference` を指すが、実体は `landing_reference.py:35` にある。
  - reference が未設定のときだけ通るパス。drone_main は管理者のみが編集する。
- **M58 (軽微) `rl_cmd_sensor.py:34` の contract**
  - `cmd_vel` に `"path": "metadata.cmd_vel"` が無い (兄弟 sensor は全て path 付き)。
  - validator の挙動は common 依存で確認できない。#283 (open) が同じファイルを触っているので、そちらで併せて直すのが妥当。

## 捨てた候補
- `sl_coop_reference.py:1017-1019` の `_settle_c` 常に None: 死にコードで挙動は既に ds 基準。リファクタ止まり。
- `sl_takeoff_reference.py:262-267` の phase 外リセットで `_z_stop` 未クリア: `on_activate` (223) でクリア済み。#230 と同じで実害なし。
- `hlc_sl_membrane_recovery.yaml` の単機 HLC が膜の landing チューニングを持たない: その構成の landing は membrane_recovery_controller なので無影響。
- xmobility yaml の「project_launch.sh / Xmobi 参照」コメントの指す実体が無い: open #280 待ち (docs-drift 側の持ち越しと同じ)。
- `rl_reference.py:3` の docstring が `/drone2/cmd_vel` (実際の既定は `/cmd_vel`): docs 軽微。docs-drift 側へ回す。

## 次回基準線
rf_rover e128abde / drone2 38453c4
