# 2026-11-19 backend-smoke: drone × SITL_PX4 (ruth)

## 対象
- deploy: `/home/sekiguchi/drone`
- 起動コマンド: `dup all SITL_PX4 sitl_quadsim.yaml` (→ `px4/sitl_quadsim.yaml`)
- イメージ: `kasekiguchi/acsl-common:image_drone2_x86` (ID `89f08b655d0d`)。quadrotor_sim 用イメージ (`quadrotor_sim_x86`) は無いので、これで代用される (正常な代用表示)
- 稼働 checkout: `feature/three-drone-triangle-teacher-takayama` @ 8e11b68 (origin/main 38453c4 より 22 コミット遅れ。HEAD は main に取り込み済みで、main 側に無いコミットは無い)。未コミット変更は Isaac notebook 2 件だけで、drone2 ランタイムには関係しない。
  - 利用者の作業ブランチなので checkout は切り替えていない (方針: [[smoke-blocked-by-fleet]])。**そのため今回の検証対象は main HEAD ではなく 8e11b68 のコード**。#273〜#278 (HLC 傾斜フェイルセーフ・takeoff/landing yaw・OmniActuator・RL 系) は検証していない。SITL_PX4 の構成 (px4_sensor / direct / hover / pid→saturation) は、これらの変更の主な対象ではない。

## 事前確認
- `docker ps -a`: fleet `drone2_1..3` は Exited (0) 13 hours ago。稼働していないので BLOCKED の条件には当たらない。コンテナは消していない。
- `ss -ulnp`: PX4 系ポート (14540/14580 等) を使っているプロセスは無い。px4_hlc とは衝突しない。

## 結果 (2/2 PASS)
| run | quadrotor_sim | drone2 | traceback | 稼働継続 |
|---|---|---|---|---|
| 1 (02:30) | `QuadrotorSim ready: dt=0.005, hz=200` | `Drone ready: config_name=sitl_quadsim, backend=px4, dt=0.02, hz=50` | なし | 約 90 秒以上 Up |
| 2 (02:32) | 同上 | 同上 | なし | 約 35 秒以上 Up |

- 両 run とも `sensor readiness: px4_odom ← ['/fmu/out/vehicle_odometry']` を正しくロードしていた。
- 後始末: `docker rm -f drone2 quadrotor_sim` を各 run 後に実行した。fleet の Exited コンテナには触れていない。
- arm / takeoff などのコンソール操作は一切送っていない。

## 指摘
なし (PR なし)。

## 要相談 / 良性ログ (既知)
- `WARN Contract: saturation missing=['cascade.state']`: 既知。init 時のチェックで、cascade の入力は実行時に揃う。node は Ready に到達している。自動修正の対象外。
- `XMLPARSER Error realpath failed ... loadDefaultXMLFile`: FastDDS のデフォルト XML が見つからないという表示。動作には影響しない (過去の PASS run でも出ていた)。
- 稼働 checkout が main より遅れているため、smoke が main を検証できていない。fleet 作業中のホストでは今後も同じことが起こる。deploy checkout とは別に main 用の worktree を用意して smoke するか、などの運用は要相談。

## 権限メモ
- `git rev-list --left-right --count origin/main...HEAD`、`timeout 30 docker wait drone2`、`docker image inspect --format ...` はいずれも "Permission to use Bash has been denied because Claude Code is running in don't ask mode." で拒否された。代わりに `git log --oneline A..B`、`timeout N docker logs --tail 0 -f`、`docker images` を使った。

SMOKE_RESULT: PASS

---
**昇格台帳**: base `654e4f35a7e6` — 残り mode: SIM SITL_GZ_PX4 SITL_AP (全 PASS で昇格 = gpull common 展開可)
