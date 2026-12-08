# 2026-12-03 backend-smoke: drone × SITL_OMNI (host: ruth)

## テーマ / 対象
- deploy = drone (`/home/sekiguchi/drone`)、mode = SITL_OMNI、config = sitl.yaml
- 起動コマンド: `dup all SITL_OMNI sitl.yaml` (2 回実行)
- 稼働 checkout の状態: ブランチ `test/isaac-verify-293-seq` (HEAD 488d84e5)、未コミット変更あり
  (config/omni/swarm_plateau.yaml、isaac_sim/notebooks/*.ipynb など)。利用者の作業ツリーなので checkout の切り替えはしていない。

## 事前確認
- `docker ps`: 稼働中のコンテナなし (fleet、px4_hlc、isaac-sim のどれも動いていない) → 利用者セッションとの衝突はなし
- `project_launch.sh:389-390` の SITL_OMNI ガード (`docker inspect -f '{{.State.Running}}' isaac-sim`) は前回 (11-11/11-22) と同じ

## 結果
2 回とも同じ結果。ガードで exit し、drone2 コンテナは起動しなかった:
```
DUP 8:  : all : SITL_OMNI sitl.yaml
drone2_x86
 [ERROR] isaac-sim container is not running.
   Isaac Sim は GUI 操作前提のため dup では自動起動できません。
   別端末で先に以下を実行してください:
     1. disaac
     2. ./isaac_sim/run_scene_setup.sh omni/sitl.yaml
     3. Isaac Sim 内で omni_drone_bridge.py を実行
```
- 実行後の `docker ps -a` は空 → 片付けるものはなかった
- drone2 の bringup (`Drone ready`) は確認できていない。現行版の起動失敗ではなく、検証の前提 (Isaac Sim GUI + scene 構築を人が行うこと) が無人環境では満たせない

## 確証指摘 / PR
- なし (PR は開いていない)

## 要相談 (継続)
- SITL_OMNI は GUI を手で操作する前提なので、無人の夜間 smoke では毎回 BLOCKED になる
  (07-24, 09-17, 10-31, 11-11, 11-22 に続いて今回で 6 回目)。そのため、昇格台帳の「全許可 mode が PASS」条件をずっと満たせない。
  - 案 a (推奨): rotation.txt / targets.conf の drone modes から SITL_OMNI を外す
  - 案 b: headless で bringup する経路を整える (disaac の headless 版、scene 構築を GUI なしで実行、ガードの緩和)。
    素材として `isaac_sim/tests/run_sim.sh` と `~/isaacsim/python.sh` がある
- ガードメッセージの「手順3: bridge を手動実行」は古い (今は scene setup 末尾の omni_bringup.py が bridge を自動で起動する)。
  project_launch.sh は管理者専用のファイルなので触っていない

SMOKE_RESULT: BLOCKED
