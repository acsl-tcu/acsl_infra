# Nightly Audit 2026-12-05 — backend-smoke-rover-isaacsim (host: ruth)

## 対象
- deploy = rover (`/home/sekiguchi/rover`, HEAD `e128abde`)
- mode = isaacsim / config = omni_bld10.yaml
- 起動コマンド: `dup all isaacsim omni_bld10.yaml` (注入どおり一字一句)
- base: `kasekiguchi/acsl-common:jazzy_x86` = `654e4f35a7e6`
  - 使用イメージ: `image_rf_rover_x86` (`efccbc2c85da`), `nav2_x86` (`2e9502795cf6`), `yolo_x86` (`14fae579984f`)
- 開始前 `docker ps -a` は空 (ホスト空き)。

## 安全
- SIM 用バックエンドの bringup のみ。Isaac Sim 本体は起動していない (`dup all isaacsim` は起動しない仕様)。
- console (port 7720) へは一切接続していない。cmd_vel / start / target 等の駆動指令は送っていない。

## 結果: 2 回とも bringup 成功
起動されたコンテナは 6 つ: rf_tf / bcps_bridge / rover / nav2 / yolo / rover_gtlog。
`docker logs --tail N <c>` で確認した ready ログ (run1 / run2 とも同一):

| container | ready ログ |
|---|---|
| rover | `[Druth.robot_node]: Building nav ready: rid=1, floor=4, cid=15` → `Executor: SingleThreadedExecutor` |
| nav2 | `[lifecycle_manager_localization]: Managed nodes are active` (map bld10_4F_slice 5521x5572 読込) |
| rf_tf | `[robot_state_publisher]: Robot initialized` |
| yolo | `[yolo_person_node]: [yolo] model ready` (yolo11n.pt) |
| rover_gtlog | `gt_logger: /rover_gt_odom と /amcl_pose を記録 → /tmp/gt_log.csv` |
| bcps_bridge | `bcps_bridge starting: base_url=http://127.0.0.1:8090/v1` |

- Python traceback / 例外: なし。`Contract:` WARN: なし (rover ログ全体を確認)。
- 新規要素: #473 の required_sensors readiness が rover ログに出ている
  (`sensor readiness: rtx_lidar / camera / rover_odo`)。宣言どおり登録され、起動を妨げていない。

### 既知の良性 WARN (FAIL にしない。過去レポートと同じ)
- bcps_bridge: `127.0.0.1:8090` へ Connection refused → 5s リトライ (bcps_sim_server 未起動)
- rover: `doors_bcps.json が見つからない (env=bld10)` / `EV exit auto 判定不能 (cabin_size なし)`
- 全コンテナ: FastDDS `XMLPARSER Error realpath failed` (既知 — memory: FastDDS profile がコンテナで未適用、要管理者判断)
- yolo: `/root/.config/Ultralytics/rover.yaml 不在 → ノード既定トピックで起動` (引数でトピック指定済のため影響なし)
- `image rover_x86 does NOT exists. Use image_rf_rover_x86` 等のフォールバック表示

### 未実施 (受動検証の任意項目)
- `ros2 topic list/hz` によるトピック確認は未実施 (`docker exec` / `din` を使ったコンテナ内実行は
  過去レポートで deny 実績あり。今回は試していない)。Isaac Sim が起動していないため、センサートピックは
  いずれにせよ来ない。

## 確証ある指摘
なし。PR なし。

## 捨てた候補
なし (上記 WARN はすべて既知・良性)。

## 後始末
`docker rm -f rover_gtlog yolo nav2 rover bcps_bridge rf_tf` を run ごとに実施し、最後に `docker ps -a` が空であることを確認した。

SMOKE_RESULT: PASS

---
**🎖 昇格**: rover の全 mode (SIM:local.yaml,isaacsim:omni_bld10.yaml) が base `654e4f35a7e6` 由来で PASS。派生イメージは Hub へ push しない方針 — 各ホストは `gpull common` で取り込む (pull + setup full のローカル再ビルド)
