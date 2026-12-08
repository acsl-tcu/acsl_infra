# Nightly Audit 2026-11-14 — image-refresh (host: ruth)

## 結果: 成功 (再ビルド → 検証 → push → prune 全手順完了、deny ゼロ)

| 項目 | 値 |
|---|---|
| 事前 df -h / | 1.5T 中 195G 空き (87%) — 40GB 以上で続行 |
| 旧 jazzy_x86 | IMAGE ID `53a40d15104b` / CREATED 2026-11-03T02:37:37+09:00 |
| `docker pull ros:jazzy` | **更新あり** (`Status: Downloaded newer image for ros:jazzy`)、新 digest `sha256:00b8d47a6e6384a2834e3d01fa87ae767876543baa574f2d64a75c04ea33c698` |
| 再ビルド | `dbuild ros:jazzy jazzy /home/sekiguchi/GitHub/sb/acsl_infra/dockerfiles/dockerfile.base_ros_x86 --no-cache` 成功 (`Successfully built 654e4f35a7e6`)、02:30:39 開始 → 02:36:32 生成、約6分 |
| 新 jazzy_x86 | IMAGE ID `654e4f35a7e6` / CREATED 2026-11-14T02:36:32+09:00 (ID 変化・本日付 ✓) |
| 検証 `ros2 pkg list \| wc -l` | **345** (≥300 ✓) |
| `dpush jazzy_x86` | 成功、`jazzy_x86: digest: sha256:654e4f35a7e6cd01c2f722bb5a2c2a80f8583cb62b67f41af83d8bce293ea42d size: 4015` (ros:jazzy 由来層は Mounted from library/ros、新規 push 7層) |
| `docker image prune -f` | Total reclaimed space: **11.07GB** (旧 53a40d15104b を含む dangling のみ) |

## 備考
- ビルドログに compose 由来の `"PROJECT"/"ACSL_WORK_DIR" 等 variable is not set` 警告、`build-args [BASE_IMAGE] were not consumed` 警告が出るが従来どおりで、ビルド結果に影響なし。
- 稼働中コンテナには触れていない。jazzy_x86 以外のタグは push していない。
- 派生再ビルドは harness が実施 (run.log 参照)。

## 要相談
- arm 側 (`kasekiguchi/acsl-common:jazzy` 無印) は別ホストでの運用が未整備のため本運用では更新されていない。
