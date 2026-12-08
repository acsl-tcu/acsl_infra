# 2026-11-25 image-refresh (ホスト: ruth)

## 結果: **中止 (事前チェック不合格: ディスク空き不足)** — ビルド/push なし

## 事前チェック
- `df -h /` → `/dev/nvme1n1p3  1.5T  1.4T  29G  99% /`
  - 空き **29G < 40GB の閾値** → 手順 1 の規定どおり以降を中止。
- `docker images kasekiguchi/acsl-common:jazzy_x86` → IMAGE ID **654e4f35a7e6** (7.48GB)
- `docker inspect --format "{{.Created}}"` → CREATED **2026-11-14T02:36:32+09:00** (前回 11-14 run で push したもの)

## 未実施 (中止のため)
- `docker pull ros:jazzy` / `dbuild ... --no-cache` / 検証 / `dpush jazzy_x86` / `docker image prune -f`
- 旧/新 IMAGE ID: 旧 654e4f35a7e6 のまま (新規なし)。digest 更新有無・pkg 数・push 成否: 該当なし。
- 派生再ビルド: ベース更新が成功していないため harness 側も対象外のはず (run.log 参照)。

## 観測 (読み取りのみ)
- `docker images --filter dangling=true` で dangling イメージが **8 個** 残存:
  `e626420c3a38` 7.74GB / `a8a52c9c775b` 7.53GB / `77f18ab2c7d6` 16.6GB / `773bc19c7ced` 7.75GB /
  `517b4cb2fbd2` 8.17GB / `7edc3f0d8b91` 7.47GB / `8bcda5228a32` 7.58GB / `49cf96fd151d` 7.61GB
  (DISK USAGE は共有層を含む見かけ値。実回収量はこれより小さい可能性)。
  本テーマの prune は手順 6 (push 成功後) のみ実行するため、毎回 prune しているにもかかわらず
  溜まっている = harness の派生再ビルド (derived_images.conf 連鎖) 側で旧タグが dangling 化している可能性が高い。
- `docker system df` は拒否された。原文:
  > Permission to use Bash has been denied because Claude Code is running in don't ask mode.

## 要相談
1. **ディスク空き 29G (99% 使用)**。image-refresh が回らない。対処案:
   - `docker image prune -f` (dangling のみ・安全) を事前チェック前に実行してよいか、
     または harness の派生再ビルド後にも `docker image prune -f` を入れるか。
   - dangling 以外 (ビルドキャッシュ `docker builder prune` 等、ホーム配下の大物) の整理は人手判断。
   - 本 run では手順の順序を守り、prune は実行していない。
2. arm 側 (`jazzy` 無印) は別ホストでの運用が未整備。
