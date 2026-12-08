# Nightly Audit 2026-12-06 — image-refresh (host: ruth)

## 結果: 成功 (再ビルド → 検証 → push → prune 全手順完了、deny ゼロ)

| 項目 | 値 |
|---|---|
| 事前 `df -h /` | 空き 409G (40G 以上 → 続行。11-25 の 29G 不足は解消) |
| 旧 IMAGE ID / CREATED | `654e4f35a7e6` / 2026-11-14T02:36:32+09:00 |
| `docker pull ros:jazzy` | **更新あり** (`Downloaded newer image`) digest `sha256:c7f97b40c5f31c00622bad14535a1fda6cc4d650f3c4c1b21e898cb68e68f75c` |
| 再ビルド | harness 注入の絶対パス版 `dbuild ... dockerfile.base_ros_x86 --no-cache` で成功 (02:30:39 開始 → 02:42:45 作成、約12分) |
| 新 IMAGE ID / CREATED | `312f641e87c3` / 2026-12-06T02:42:45+09:00 (今日、ID 変化あり) |
| 検証 `ros2 pkg list \| wc -l` | **345** (≥300 OK) |
| `dpush jazzy_x86` | 成功 — digest `sha256:312f641e87c374fab9fe794c4b8346ebad863a6e266ce24fc2f06b1e81d68bde` |
| `docker image prune -f` | dangling 11件削除 (旧 `654e4f35a7e6` 含む)、Total reclaimed space: 25.07MB (表示値。旧タグ層は他イメージと共有のため小さく出ている可能性) |

備考:
- ビルドログに compose 由来の `variable is not set` 警告と
  `[Warning] One or more build-args [BASE_IMAGE] were not consumed` が出るが従来通りで、ビルド結果に影響なし。
- CREATED 欄は `docker images` の新フォーマットに無いため `docker inspect --format {{.Created}}` で取得。

## 派生イメージ
派生再ビルドは harness が実施 (run.log 参照)。本テーマでは image_* 等を再ビルド・push していない。

## 要相談
- arm 版 `kasekiguchi/acsl-common:jazzy` (無印) は arm 側は別ホストでの運用が未整備 (このホストではビルド不可)。

## PR
なし (本テーマは PR を作らない)。
