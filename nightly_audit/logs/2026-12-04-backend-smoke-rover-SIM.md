# Nightly Audit 2026-12-04 — backend-smoke-rover-SIM

- ホスト: ruth
- deploy: rover (`/home/sekiguchi/rover`, HEAD `e128abde`)
- mode / config: `SIM` / `local.yaml`
- 起動コマンド: `dup all SIM local.yaml` (2 回実行)
- 安全: SIM のみ。console 操作 (start/target 等)・cmd_vel 送出は一切なし。

## 結果概要

2 回とも同じ結果で bringup 成功。traceback / 例外なし。

| container   | image                    | 状態 | 判定ログ |
|-------------|--------------------------|------|----------|
| rf_tf       | image_rf_rover_x86 (フォールバック) | Up | `robot_state_publisher: Robot initialized` |
| bcps_bridge | image_rf_rover_x86 (フォールバック) | Up | `bcps_bridge starting: base_url=http://127.0.0.1:8090/v1` → 接続リトライ (下記) |
| rover       | image_rf_rover_x86 (フォールバック) | Up | **`[Druth.robot_node]: Building nav ready: rid=1, floor=4, cid=15`** / `Executor: SingleThreadedExecutor` |
| nav2        | nav2_x86                 | Up | `lifecycle_manager_localization: Managed nodes are active` (map_server + amcl active、bld10_4F 528x1828 ロード) |

- rover: `required_sensors=[]` (local.yaml はセンサー不要モード)、`Estimator: AMCL`、`Planner: nav2 (ComputePathToPose)`、`Console server on port 7720`。
- 1 回目の起動から約 1 分後に取り直したスナップショットでもログは変わらず、遅れて落ちる例外もなかった。
- 後始末: 各回の後に `docker rm -f rover nav2 bcps_bridge rf_tf` を実行。最後に `docker ps -a` が空であることを確認した。

## 確証指摘

なし (PR なし)。

## 観測した WARN / 要相談 (いずれも起動失敗ではない)

1. **bcps_bridge が 127.0.0.1:8090 に接続できない (Connection refused) まま 5 秒ごとにリトライ**
   - SIM の接続先は `bcps_sim_server` (モック BOS)。これは building リポ側のサーバで、`dup all SIM` からは起動されない (`docs/BCPS_SIM_RUNTIME_MERGE.md`)。
   - 例外では落ちず、non-fatal な WARN リトライが続くだけ。rover ノードは ready に達している。
   - 判断: 外部依存で意図どおりの挙動とみて指摘にしない。SIM の smoke で bcps_sim_server も一緒に上げるかどうかは管理者判断 (要相談)。
2. `[BcpsInterface] doors_bcps.json が見つからない (env=bld10)` と `EV exit auto 判定不能 (cabin_size なし)` の WARN
   - 環境リポ側のデータ不足。コードは不明扱いまたは orient で続行するよう設計されている。指摘にしない。
3. 全コンテナで `XMLPARSER Error realpath failed ... loadDefaultXMLFile`
   - 既知事項 (FASTRTPS_DEFAULT_PROFILES_FILE がホストパスのままで、コンテナ内では FastDDS XML が適用されない)。管理者判断待ちのため今回は扱わない。
4. `Contract: ... missing/mismatched` の WARN は、取得した範囲のログには出ていない。

## 実施できなかった検証

- 受動トピック確認 (`docker exec rover bash -c "... ros2 topic list"`) は権限で拒否された。拒否メッセージの原文: "Permission to use Bash has been denied because Claude Code is running in don't ask mode." (任意項目のため、判定には影響しない)
- `targets.conf` の `cat` と `logs/` の `ls` も同じメッセージで拒否された。targets.conf は Read ツールで読んだ。
- `cd ~/rover && source .acsl/bashrc && dup ...` の複合コマンドも拒否された。素の `dup all SIM local.yaml` を単独で打つと、PATH 上の dup で実行できた。

## 捨てた候補

- bcps_bridge の接続リトライ → 外部サーバ (bcps_sim_server) が無いことによる想定内の WARN。プロセスは健全。
- イメージ名フォールバック表示 (`rover_x86 does NOT exists. Use image_rf_rover_x86`) → 仕様上の正常表示。

SMOKE_RESULT: PASS

---
**昇格台帳**: base `654e4f35a7e6` — 残り mode: isaacsim (全 PASS で昇格 = gpull common 展開可)
