# 2026-11-20 backend-smoke: drone × SITL_GZ_PX4 (host: ruth)

## 対象・範囲
- deploy: `/home/sekiguchi/drone` (checkout: `feature/coop-offset-pd` @ ecabebe、作業ツリーに利用者の未コミット変更あり → checkout 切替・stash はしていない)
- 起動コマンド: `dup all SITL_GZ_PX4 sitl_gazebo.yaml` (→ `px4/sitl_gazebo.yaml`)
- 事前確認: `docker ps` で稼働中は `isaac-sim` (host network、16h 稼働、unhealthy) のみ。drone2 fleet / px4_hlc は無し。`ss -ulnp` で 14540/14580/18570 は空き → 衝突なしと判断して実施
- 実機・駆動指令: なし (console 未接続、arm/takeoff は送っていない)

## 結果: 2/2 PASS
| run | px4_sitl | mavros2 | drone2 | 備考 |
|---|---|---|---|---|
| 1 | `Ready for takeoff!` | `CON: Got HEARTBEAT, connected. FCU: PX4 Autopilot` | `Drone ready: config_name=sitl_gazebo, backend=mavros, dt=0.02, hz=50` | traceback なし、`/mavros/state` 受信 1.00s |
| 2 | 同上 | 同上 | 同上 | traceback なし、`/mavros/state` 受信 0.20s |

- 使用イメージ: px4_sitl_x86 = e7f6dee4e7e1、mavros2_x86 = c954beff34a3 (10/29 時点の 2b92d376eb86 から更新済み・正常)、drone2 = image_drone2_x86 (正常なフォールバック表示)
- `[READY] SITL_GZ_PX4 ARM-READY -- PX4 preflight passed.` を 2 回とも確認
- 後始末: `docker rm -f drone2 mavros2 px4_sitl` で 2 回とも削除済み。終了時の `docker ps` は既存の isaac-sim のみ

## 確証指摘 / PR
- なし (PR は開いていない)

## 要相談 (既知・継続)
1. **UDP 14540 待ちで毎回 90 秒空費** — `project_launch.sh:303` `wait_for_udp_listen px4_sitl 14540 90 3`。PX4 は `udp port 14580 remote port 14540` で、14540 は送信先 (mavros2 側) なので px4_sitl 内では bind されない。今夜も 2/2 で `WARNING: UDP 14540 not listening in px4_sitl after 90s; continuing anyway` が出た。起動自体は成功する。修正案は待ちポートを 14580 にするか `Ready for takeoff!` 待ちに置き換えること。ただし `project_launch.sh` は管理者スコープなので自動修正しない (8/24・10/29 から未対応、行番号は 288 から 303 に移動)。
2. **Contract WARN** — `Contract: saturation missing=['cascade.state'] mismatched=[]`。今回も Ready には到達したので良性と思われる。契約宣言 (common 側) が絡むので自動修正はしない。
3. 良性のログ (指摘にしない): drone2 の `XMLPARSER Error realpath failed` (FastDDS のデフォルト XML 不在)、mavros の `VER: broadcast request timeout` / `CMD: Unexpected command 512`、PX4 の `Preflight: GPS Horizontal Pos Drift too high` (その後 Ready に到達)。

## 捨てた候補
- 上記 3 の各ログ: 起動成否に影響せず、2 回とも Ready に到達したため指摘にしない。

SMOKE_RESULT: PASS

---
**昇格台帳**: base `654e4f35a7e6` — 残り mode: SIM SITL_AP (全 PASS で昇格 = gpull common 展開可)
