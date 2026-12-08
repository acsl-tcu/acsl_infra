# 2026-11-22 backend-smoke: drone × SITL_OMNI (ホスト ruth)

## テーマ / 対象
- テーマ: backend-smoke (注入: deploy=drone, mode=SITL_OMNI, config=sitl.yaml)
- 起動コマンド (予定): `dup all SITL_OMNI sitl.yaml` — **今回は実行していない** (理由は下記)

## 調べたこと
1. `docker ps -a`:
   ```
   8c6eeca61e55  kasekiguchi/acsl-common:isaac-sim6-jazzy_x86  "bash -c 'source /op…"  2 days ago  Up 2 days (unhealthy)  isaac-sim
   ```
   過去 4 回 (7/24, 9/17, 10/31, 11/11) と違い、**isaac-sim コンテナが稼働中**。
   project_launch.sh の SITL_OMNI ガード (`docker inspect ... isaac-sim`) は今回は通る状態。
2. `docker logs --tail 40 isaac-sim` (非 follow): 利用者の **3 機協調吊り下げ (triangle) シーン**
   が載っている (`/World/coop/drone_1..3/Drone/Cable/Joints/root`、`[OmniSLBridge]`)。
   最終ログは 2026-11-19T07:19Z で、それ以前に `state read failed after rebind` /
   `Simulation view object is invalidated` が多発 (利用者セッション側の状態。smoke 起因ではない)。
3. 稼働 checkout `~/drone` は `feature/coop-offset-pd` で、triangle 系 config と
   `setup_isaac_three_drone_triangle.ipynb` に**未コミット変更**あり = 利用者が作業中。

## 判定: BLOCKED (ホスト使用中)
- isaac-sim は利用者が GUI で立てた作業セッション (協調 triangle シーン)。ここへ `dup all SITL_OMNI sitl.yaml`
  (単機 config) で drone2 コンテナを起こすと、利用者の bridge / シーンに接続して状態を乱す恐れがある。
  px4_hlc / fleet 稼働中を BLOCKED とした既存方針と同じ扱い。isaac-sim の停止・再起動もしない。
- しかも checkout は main ではなく利用者の WIP (未コミット変更あり)。live mount なので dup すると
  WIP コードで動き、「現バージョン (main) の検証」にもならない。checkout 切替はしない (利用者の作業を壊すため)。
- 以上により `dup` は 1 回も打っていない。起動したコンテナは無く、後始末も不要 (`docker ps` は isaac-sim のみで変化なし)。

## 確証指摘 / PR
- なし (PR 0 本)。

## 要相談 (継続)
- SITL_OMNI の無人 smoke は構造的に成立しない状態が続いている (GUI 手動で isaac-sim + scene 構築が前提。
  起動していれば今回のように利用者セッションであり触れない)。**rotation / targets.conf modes から外す**か、
  headless 経路 (`~/isaacsim/python.sh` + `isaac_sim/tests/run_sim.sh` の素材を使い、smoke 専用の
  別名コンテナ/ポートで動かす) を整備するか、管理者判断が必要。現状では台帳の「全許可 mode PASS」を恒久ブロックする。
- 付記: isaac-sim コンテナが `unhealthy` のまま 2 日稼働、11-19 に bridge の `state read failed after rebind`
  多発。利用者が把握していなければ確認を推奨 (監査では手を出していない)。

SMOKE_RESULT: BLOCKED
