# 2026-11-28 branch-cleanup (host: ruth)

## 結論
- **自動整理 0 件** (switch 0 / `branch -d` 0)。PR なし (テーマ仕様どおり)。
- ソース 3 リポと ~/rover は `main` = `origin/main`。detached HEAD はなし。
- **~/drone は `feature/swarm-plateau` (#290 OPEN) にいる。未マージのコミットが 38 件あり、作業ツリーも汚れていて、drone2_1〜5 が起動中 (9 分前に起動)** → 進行中の作業なので一切触っていない。
- 権限 deny はゼロ (すべて素の 1 コマンドで実行)。

## 調べた範囲
| checkout | 現在ブランチ | 汚れ | origin/main との関係 | 判定 |
|---|---|---|---|---|
| ~/GitHub/sb/acsl_infra | main (e581b29) | untracked は nightly_audit/logs/*.md のみ | 一致 | 対象外 |
| ~/GitHub/sb/project_rf_rover | main (e128abde) | クリーン | 一致 | 対象外 |
| ~/GitHub/sb/project_drone2 | main (3895298) | クリーン | 一致 | 対象外 |
| ~/rover (deploy) | main (e128abde) | untracked 3 件 (workspace_ss.json, Untitled.ipynb, rosbag/) | 一致 | 対象外 (main にいる) |
| ~/drone (deploy) | feature/swarm-plateau (1c0d4f0) | M 5 件 + untracked 1 件 | 未マージ 38 commit | **要相談** |

`docker ps`: drone2_1〜drone2_5 (Up 9 minutes, image_drone2_x86) と isaac-sim (Up 2 days, unhealthy)。rover のコンテナはなし。

## 要相談

### ~/drone
1. **`feature/swarm-plateau` に置かれていて、未マージで、汚れている。** これは置き去りではなく進行中の作業 (#290 OPEN)。前回 11-17 に置き去りだった `verify/membrane-landing-gate` からは、すでに切り替わっている。
   - 未マージの先頭: `1c0d4f0 fix: 協調機の追従カメラをデポ → 積込地点の後ろ…` / `be0fe40 feat: PLATEAU 100 機シーンの録画 → 再生 → カット別レンダ` / `554be3c Merge branch 'feature/swarm-props'…` (計 38)
   - 汚れ: `gcs/plans/transport_shibuya_to_ebisu.plan`、`isaac_sim/notebooks/{setup_isaac_coop_drone,setup_isaac_sl_drone,setup_isaac_three_drone_triangle,swarm_plateau_movie}.ipynb` の変更、untracked の `isaac_sim/notebooks/Untitled.ipynb`
   - 対応案: 作業が終わったら commit または破棄し、コンテナを止めてから main に戻す。
2. **祖先としてマージ済みのローカル枝が 12 本** (前回は 8 本)。コンテナ起動中なので今回は削除していない。止まっていれば `-d` で消せる:
   feat/hlc-tilt-failsafe, feat/omni-actuator-raw-wrench, feat/takeoff-landing-yaw-hold, feature/coop-offset-pd, feature/isaac-plateau-fisheye, feature/three-drone-triangle-teacher-takayama, fix/landing-slack-gate-hard, fix/membrane-staged-landing (#265 は CLOSED、中身は main に入っている), fix/settle-handover-single-hlc, fix/settle-hold-measured-xy, fix/settle-touchdown-thrust, verify/membrane-landing-gate
3. **squash マージ済みで `-d` が効かない枝が 4 本** (前回から変化なし): feature/coop2-iso-load-share (#258), feature/coop2-iso-offset (#259, remote gone), fix/coop2-iso-offset-dir-on-ground (#262), fix/coop2-iso-stop-on-touchdown (#263)。消すなら手動で `-D` が必要。
4. **未マージのローカル枝**: feat/coop-staged-landing-config (#267 OPEN), fix/hlc-sl-mL-missing-keeps-preload (#288 OPEN), feat/coop-load-mass-estimator, feat/hlc-firmware-c, feature/voice_recognition, fix/coop-ext-force-units (最後の 4 本は直近 40 件の PR 一覧に該当がない)。
5. **stash 4 件** (前回から変化なし): 11-15 の notebook 出力 3 件と `feature/omni-sl-align` の WIP (10 run 連続で残っている)。

### project_drone2 (ソース)
6. `audit/ros2-structure-hlc-xd28` (#229) と `audit/ros2-structure-hlc-sl-ext-force-path` (#231) は **PR が CLOSED (未マージ)** で、ローカルにそれぞれ未マージの commit が 1 件ずつ残っている (5a8618c / 8609737)。`-d` は効かない。不要なら手動で削除する。
7. `audit/ros2-structure-coop-load-odom-readiness` (#257 squash マージ済み, remote gone) は `-d` が効かない (前回から変化なし)。
8. 参考: #288 `fix/hlc-sl-mL-missing-keeps-preload` は、夜間 PR #286 (membrane recovery の preload_dst_max) と主題が近い。重複していないか見るときに確認する。
9. ほかの audit/* は OPEN の draft PR の head (#225, #228, #230, #241, #242, #247, #248, #271, #285, #286)。

### project_rf_rover (ソース)
10. `audit/docs-drift-dup-config-mandatory` (#475 squash マージ済み, remote gone) は `-d` が効かない (前回から変化なし)。ほかの audit/* 9 本は OPEN draft (#441〜#447, #463〜#465)。

### ~/rover (deploy)
11. ローカル枝 `pr477` (31c949c2, #477 feature/SLAM-471 OPEN のレビュー用 checkout と思われる) が新しく増えた。未マージなので残している。main 上に untracked が 3 件あるが、main にいるので対象外。

## リモートのマージ済み枝 (情報のみ。リモートは削除していない)
- project_drone2: origin/feature/coop-offset-pd (#284 MERGED), origin/feature/membrane-main-sync-takayama, origin/feature/teacher-membrane-takayama, origin/fix/membrane-staged-landing (#265 CLOSED、中身は main に入っている)
- project_rf_rover: origin/feature/jinnryuu-tougou-476。PR はなく、先端は main の HEAD (e128abde) と同じ (新しく切ったばかりで commit がない枝と思われる。削除は勧めない)
- acsl_infra: なし

## 前回 (11-17) からの差分
- ~/drone: `verify/membrane-landing-gate` に置き去り → `feature/swarm-plateau` で作業中に変わった。祖先マージ済みの枝は 8 → 12 本。
- rf のリモートのマージ済み枝は、前回の 1 本から `feature/jinnryuu-tougou-476` に入れ替わった。
- drone2 のソース: CLOSED のまま残っている audit 枝 2 本 (#229, #231) を今回初めて記載した。
