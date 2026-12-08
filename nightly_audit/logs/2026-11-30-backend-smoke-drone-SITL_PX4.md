# 2026-11-30 backend-smoke drone × SITL_PX4 (ホスト: ruth)

## テーマ / 対象
- deploy = drone (`/home/sekiguchi/drone`), mode = SITL_PX4, config = sitl_quadsim.yaml
- 起動コマンド (未実行): `dup all SITL_PX4 sitl_quadsim.yaml`

## 事前確認 (dup 前)
`docker ps` の結果:
```
drone2_5   kasekiguchi/acsl-common:image_drone2_x86        Up About an hour
drone2_4   kasekiguchi/acsl-common:image_drone2_x86        Up About an hour
drone2_3   kasekiguchi/acsl-common:image_drone2_x86        Up About an hour
drone2_2   kasekiguchi/acsl-common:image_drone2_x86        Up About an hour
drone2_1   kasekiguchi/acsl-common:image_drone2_x86        Up About an hour
isaac-sim  kasekiguchi/acsl-common:isaac-sim6-jazzy_x86    Up About an hour (unhealthy)
```
`ss -ulnp`: QGroundControl が 0.0.0.0:14550 を保持。python3 (pid 1266853, 1073329) が
9400-9425 / 7001 / 7005 等を bind している (fleet + Isaac Sim ブリッジと見られる)。
稼働 checkout はブランチ `feature/swarm-plateau` で、未コミットの変更がある (利用者が作業中)。

## 判断
- 利用者の fleet セッション (drone2_1..5 + isaac-sim + QGC) が稼働中。`dup all SITL_PX4` は
  稼働 checkout を共有し、コンテナ名 (drone2) やポートが衝突するおそれがあり、利用者の実験を
  壊しかねない。過去と同じ運用 (10/17-19, 11/18, 11/29) に従い、**dup しない**。
- 既存コンテナの rm、checkout の切替はどちらもしていない。
- 起動しなかったので後始末は不要 (監査では何も起動していない)。

## 確証指摘 / PR
- なし (検証自体を実施していない)。

## 要相談
- fleet が夜間も稼働したままだと、drone の smoke が続けて BLOCKED になる
  (11/18, 11/29, 11/30)。夜間に fleet を止める運用にするか、smoke を fleet と衝突しない
  別 checkout / 別コンテナ名で回す経路を作るか、相談したい。
- SITL_PX4 の直近の PASS は 11/19 (2/2)。

SMOKE_RESULT: BLOCKED
