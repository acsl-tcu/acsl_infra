# 2026-12-01 backend-smoke — drone × SITL_GZ_PX4 (ruth)

## 結果: BLOCKED (検証は実施せず)

### 理由
事前確認の `docker ps` で、利用者の fleet コンテナが稼働していた:

```
7a39211ae5ac   kasekiguchi/acsl-common:image_drone2_x86   ...   19 hours ago   Up 19 hours   drone2_5
ed7fca01644f   kasekiguchi/acsl-common:image_drone2_x86   ...   19 hours ago   Up 19 hours   drone2_4
2e78b0cb38dc   kasekiguchi/acsl-common:image_drone2_x86   ...   19 hours ago   Up 19 hours   drone2_3
4baa9d5576be   kasekiguchi/acsl-common:image_drone2_x86   ...   19 hours ago   Up 19 hours   drone2_2
45764da2569f   kasekiguchi/acsl-common:image_drone2_x86   ...   19 hours ago   Up 19 hours   drone2_1
```

- drone2_1..5 は host network かつ live mount で動く fleet 構成。`dup all SITL_GZ_PX4` で
  起動するコンテナ (drone2) は名前・ポート (PX4 SITL の 14540/14580 系、DDS) が衝突し、
  利用者セッションを壊すおそれがある。
- `ss -ulnp` では 7002-7007 / 9400 / 9414-9423 等の UDP が bind 済みで、利用中であることを
  裏付けている (PX4 の 14540/14580 はまだ bind されていない)。
- `docker logs --tail 5 drone2_1` を見ると、HLC timing のログが出たあと `Console: disarm` で
  終わっていた。ノード (`drone_node_dr1`) はまだ動いており、利用者が操作した跡がある。
- 稼働 checkout (`~/drone`) は `feature/swarm-plateau` で、未コミットの変更があり作業中。
  checkout の切替もコンテナ削除もしていない。

### 実施したこと
- `docker ps` / `ss -ulnp` による事前確認のみ。`dup` は実行していない。コンテナの起動・削除も、
  git の操作もしていない。

### 確証指摘 / PR
- なし

### 要相談
- fleet が長時間 (今回は 19 時間) 動いたままだと backend-smoke が BLOCKED になり続ける
  (10/17-19、11/18、11/29、11/30 に続く)。fleet 稼働中は harness 側でその晩をスキップする、
  または smoke を別の名前空間・ポートで動かす仕組みを入れるかどうか、要相談。
- SITL_GZ_PX4 の前回 PASS は 11/20。既知の 14540 待ちによる約 90 秒の空費は未解消
  (別件の要相談)。

SMOKE_RESULT: BLOCKED
