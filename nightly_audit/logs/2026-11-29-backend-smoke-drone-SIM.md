# 2026-11-29 backend-smoke — drone × SIM (pid.yaml) @ ruth

## 結論
**BLOCKED** — 利用者の fleet セッションが稼働中のため、`dup all SIM pid.yaml` を実行しなかった。

## 観測 (事前確認)
- `docker ps -a`:
  - `drone2_1`〜`drone2_5` (image `kasekiguchi/acsl-common:image_drone2_x86`) が Up 6 hours
    (StartedAt 2026-11-28T11:44Z)。NetworkMode = `host`。
  - `isaac-sim` (`isaac-sim6-jazzy_x86`) が Up 18 hours (unhealthy)、NetworkMode = `host`。
- `docker logs --tail 5 drone2_1`: HLC-SL timing / 予張力 / `coop flight t=2.0` のログを出力中で、
  ノードは生存 (Isaac Sim 上の協調牽引作業中)。
- `~/drone` checkout は `feature/swarm-plateau` + 未コミット変更 (notebooks, gcs plan)。

## 判断理由
- smoke の drone2 も host network の ROS2 ノードで、利用者のノードと topic 空間を共有するため干渉し得る。
- 稼働 checkout を main に切り替えると、live マウントされている稼働中コードを差し替えてしまう。
- 既存の運用判断 (fleet 稼働中は BLOCKED。10/17-19, 11/18 と同じ) に従った。
  コンテナの停止・削除や checkout の切替はしていない。

## 指摘 / PR
- 指摘なし、PR なし。
- 起動したコンテナはないので、後始末も不要。

## 要相談
- fleet/Isaac セッションが夜間も続くことが多く、drone の smoke が BLOCKED になりやすい
  (今回で fleet 起因 5 回目)。利用者セッションと分離した検証方法 (別ホスト、
  ROS_DOMAIN_ID を分けた非 host-network での SIM smoke、別 worktree での起動など) を検討してほしい。

SMOKE_RESULT: BLOCKED
