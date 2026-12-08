# 2026-11-18 backend-smoke: drone × SIM (pid.yaml) — ホスト ruth

## 結果
**BLOCKED** — 利用者の fleet コンテナが稼働中のため、`dup all SIM pid.yaml` は実行していない。

## 事前確認 (起動前)
- `docker ps`:
  - `drone2_1` / `drone2_2` / `drone2_3` (image `kasekiguchi/acsl-common:image_drone2_x86`) が **Up 14 hours**
- `docker inspect drone2_1`: NetworkMode=`host`、`/home/sekiguchi/drone/{packages,config,common,launcher}` を **live マウント**
- `docker logs --tail 15 drone2_1`: `Druth.drone_node_dr1` が稼働中 (SL landing 段3 → `Console: disarm` →
  `Phase: disarm -> standby`)。HLC-SL timing ログが出続けている = ノードは生存・利用者が使用中
- 稼働 checkout `~/drone` は `feature/three-drone-triangle-teacher-takayama` + 未コミット変更
  (`isaac_sim/notebooks/setup_isaac_three_drone_triangle.ipynb` 変更, `Untitled.ipynb` 未追跡)
- `ss -ulnp`: PX4 系ポート (14540/14580 等) の占有は無し

## BLOCKED と判断した理由
- smoke 側の drone2 も host network ROS2 で起動するため、利用者のノードと topic 空間を共有し干渉し得る。
- fleet は稼働 checkout を live マウントしており、main への checkout 切替は稼働中コードの差し替えになる。
- 利用者コンテナの停止・削除は監査の権限外。よって起動しない (10/17-19 と同じ運用判断)。

## 確証指摘 / PR
- なし (検証未実施)

## 要相談
- fleet 稼働が連日続く場合、drone SIM smoke を別 ROS_DOMAIN_ID / 別 checkout (例: ソースクローン側) で
  隔離実行できる経路があるとローテが止まらない。harness 側での対応を要相談。

SMOKE_RESULT: BLOCKED
