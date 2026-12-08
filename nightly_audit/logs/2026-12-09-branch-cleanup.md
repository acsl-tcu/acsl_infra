# 2026-12-09 branch-cleanup (ホスト: ruth)

## 調べた範囲
targets.conf の全 5 行 (path はすべて存在):
src `acsl_infra` / `project_rf_rover` / `project_drone2`、deploy `~/rover` / `~/drone`。
`docker ps` の結果は空で、起動中のコンテナは無い。

| checkout | 現在ブランチ | 汚れ | origin/main との差 | 結果 |
|---|---|---|---|---|
| acsl_infra | main | untracked のみ (nightly_audit/logs/*) | 一致 e581b29 | 整理不要 |
| project_rf_rover | main | なし | 一致 e128abde | 祖先マージ済みのローカル枝 0 本 |
| project_drone2 | main | なし | 一致 d0805509 | **マージ済み枝を 8 本 `-d` で削除** |
| ~/rover | main | untracked のみ (workspace_ss.json, Untitled.ipynb, rosbag/) | 一致 e128abde | 整理不要 |
| ~/drone | **test/isaac-verify-293-seq** | **M 7 件 + untracked 1 件** | **未マージ 13 commit** | 触らない (要相談) |

## 実施した整理 (project_drone2 のみ)
`git branch -d` で、`origin/main` の祖先になっている audit 枝 8 本を削除した。
- audit/docs-drift-coop-guide-rope-payload (#241)
- audit/docs-drift-coop-payload-cable-mass (#247)
- audit/docs-drift-robot-ns (#225)
- audit/docs-drift-triangle-chase-notebook (#285)
- audit/ros2-structure-imu-kpro23-arm-check (#271)
- audit/ros2-structure-membrane-recovery-preload-cap (#286)
- audit/ros2-structure-pf2-sl-coop-param-comment (#248)
- audit/ros2-structure-sl-takeoff-zstop-reset (#230)

検証: 削除後の `git status --porcelain --branch` は `## main...origin/main` のみ。
`git branch` の一覧から 8 本とも消えている。git が削除を拒んだ枝は無かった。

## 要相談
1. **~/drone が `test/isaac-verify-293-seq` に居る。この枝は未マージで、作業ツリーも汚れている。**
   - 枝の中身は Isaac 検証用の一時 commit (「★一時」) と、#293 / #298 / #299 の merge。PR は無い。
     `origin/main..HEAD` の先頭部分:
     ```
     488d84e5 Merge remote-tracking branch 'origin/fix/landing-auto-disarm' into test/isaac-verify-293-seq
     08950d1a test: ★一時 Isaac の検証 — 巡航を地面 -115 の 10m 上 (z -105) に下げ ...
     e4f232fb test: ★一時 Isaac の検証 — PLATEAU の街を読まず床だけにし ...
     20b6f744 test: ★一時 Isaac の検証 — 探索機 95 機 (set_swarm.py) と機体カメラを作らず ...
     ```
   - 汚れ: config/omni/swarm_plateau.yaml、gcs/plans/transport_shibuya_to_ebisu.plan、
     isaac_sim/notebooks/*.ipynb 5 件 (M)、Untitled.ipynb (??)。
   - 元にした #293 (fix/sl-integrals-in-controller)、#298 (fix/landing-auto-disarm)、
     #299 (feature/swarm-plateau) はすべて MERGED。検証が済んだら main に戻してよいはず。
     汚れを commit / stash / 破棄するかは人が決める。
   - 前回 (11-28) は `feature/swarm-plateau` に居た。その枝は #299 でマージ済みになった。
2. **~/drone に git worktree が 3 つ残っている。** 場所は
   `/tmp/claude-1000/-home-sekiguchi-drone/212e8608-.../scratchpad/` の `w293` / `wdis` / `wsp`。
   それぞれ fix/sl-integrals-in-controller、fix/landing-auto-disarm、feature/swarm-plateau を
   checkout しているため、この 3 本は worktree を外すまで `-d` できない。
   /tmp 側が消えたときは `git worktree prune` が要る。
3. **~/drone のローカル枝** (今回は整理条件を満たさないので触っていない)
   - 祖先マージ済み (main 以外): 20 本。前回の 12 本から増えた。3 本は上の worktree が使っている。
     ~/drone が main に戻ってクリーンになれば、`-d` で消せる。
   - upstream が gone の枝: feature/coop2-iso-offset、feature/sl-flight-anchor。
   - stash 4 件は前回から変わらない。omni-sl-align は 11 run 連続で残っている。
4. **project_drone2 (src) に残る祖先未マージの audit 枝**
   - CLOSED (未マージ): hlc-xd28 (#229)、hlc-sl-ext-force-path (#231)、coop-rope-defaults (#228)、
     mlq-revert-note (#242)。削除には `-D` が要るので、人が判断する。
   - squash 済み: coop-load-odom-readiness (#257)。`-d` は効かない。
   - OPEN: membrane-recovery-z-integral (#300)。残しておく。
5. **project_rf_rover (src) のローカル audit 枝 10 本**
   - 9 本は OPEN の draft PR が付いている (#441 #442 #443 #445 #446 #447 #463 #464 #465)。
     レビュー待ちなので残す。
   - audit/docs-drift-dup-config-mandatory (#475) は squash 済みで `-d` は効かない。
6. **~/rover** の `pr477` (レビュー用) は前回から変わらない。
7. **リモートに残っているマージ済み枝** (参考。リモートは削除しない)
   - drone2: 今回ローカルで消した audit 8 本の origin 側。ほかに feat/xmobility-infra、
     feature/coop-offset-pd、feature/membrane-main-sync-takayama、feature/swarm-plateau、
     feature/teacher-membrane-takayama、fix/hlc-sl-mL-missing-keeps-preload、
     fix/membrane-staged-landing、fix/rl-cmd-sensor-split-twist-frame、fix/sl-integrals-in-controller。
   - rf: origin/feature/jinnryuu-tougou-476 (前回と同じ)。
   - infra: 無し。

## 権限
今回の run で deny は 0 件。
