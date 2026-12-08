# 2026-12-02 backend-smoke — drone × SITL_AP (ホスト: ruth)

## テーマ / 対象
- deploy = drone (`/home/sekiguchi/drone`), mode = SITL_AP, config = sitl.yaml
- 起動コマンド (予定): `dup all SITL_AP sitl.yaml` — **実行していない**

## 事前確認 (docker ps)
```
drone2_5 kasekiguchi/acsl-common:image_drone2_x86 Up About an hour
drone2_4 kasekiguchi/acsl-common:image_drone2_x86 Up About an hour
drone2_3 kasekiguchi/acsl-common:image_drone2_x86 Up About an hour
drone2_2 kasekiguchi/acsl-common:image_drone2_x86 Up About an hour
drone2_1 kasekiguchi/acsl-common:image_drone2_x86 Up About an hour
isaac-sim kasekiguchi/acsl-common:isaac-sim6-jazzy_x86 Up 10 hours (unhealthy)
```
- `drone2_1` / `drone2_5`: NetworkMode=host、`launch_drone2.sh omni/swarm_plateau.yaml <N>` で起動。
- `docker logs --tail 5 drone2_1` で HLC timing が 01:46 台まで継続出力 = 利用者の swarm_plateau
  セッションが**稼働中**。
- 稼働 checkout はブランチ `test/isaac-verify-293-seq` + 未コミット変更 (config/omni/swarm_plateau.yaml 等)。

## 判断: BLOCKED
- smoke の drone2 も host network ROS2 で、稼働中 fleet と topic 空間・ポートを共有し干渉し得る。
  SITL_AP (ArduCopter SITL + MAVROS) は MAVLink UDP ポートも使う。
- fleet を止める / checkout を main に切替えるのは利用者の稼働中作業の破壊になるため行わない。
- 既知の運用ルール (fleet 稼働中は smoke BLOCKED; 10/17-19, 11/18, 11/29, 11/30, 12/1 と同判断)。
  **5晩連続で BLOCKED**。

## 確証指摘 / PR
- なし (検証未実施)。PR は開いていない。後始末対象のコンテナも起動していない。

## 要相談
- 夜間に fleet (drone2_1..5 + isaac-sim) が常駐しているため drone 系 smoke が連日実施できない。
  (a) 夜間に fleet を停止する運用、(b) smoke を別ホスト / 別 ROS_DOMAIN_ID + 非 host network で
  隔離する経路、(c) fleet 稼働日は drone 系を rotation からスキップ、のいずれかを検討したい。

SMOKE_RESULT: BLOCKED
