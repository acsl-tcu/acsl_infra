# 2026-11-17 branch-cleanup (host: ruth)

## 結果サマリ
- **自動整理: 0 件** (整理条件を満たす checkout なし)。PR は作らない (テーマ仕様)。
- 権限 deny: なし (素の1コマンドで全手順が通った)。
- **最重要の注意**: `~/drone` (deploy) が **マージ済み `verify/membrane-landing-gate` (#272 MERGED) に置き去り** + 作業ツリー汚れ + drone2 コンテナ 4 本起動中 → 手を付けず要相談。

## 調べた範囲 (targets.conf 全 5 行)

| checkout | 現在ブランチ | origin/main との関係 | 作業ツリー | 判定 |
|---|---|---|---|---|
| ~/GitHub/sb/acsl_infra | main | = origin/main (e581b29) | untracked: nightly_audit/logs の 3 件 (11-14/15/16 のレポート) | OK (main) |
| ~/GitHub/sb/project_rf_rover | main | = origin/main (e128abde) | クリーン | OK (main) |
| ~/GitHub/sb/project_drone2 | main | = origin/main (3a1500e) | クリーン | OK (main) |
| ~/rover (deploy) | main | = origin/main (e128abde) | untracked: isaac_sim/config/layouts/workspace_ss.json, isaac_sim/notebooks/Untitled.ipynb, rosbag/ | OK (main。untracked は前回から継続) |
| ~/drone (deploy) | **verify/membrane-landing-gate** | マージ済み (`git branch --merged origin/main` に出る、#272 MERGED) | ` M isaac_sim/notebooks/setup_isaac_membrane_surface.ipynb` / `?? isaac_sim/notebooks/Untitled.ipynb` | **注意 (汚れ + コンテナ起動中)** |

detached HEAD: なし。

起動中コンテナ (`docker ps`): `isaac-sim` (Up 24h, unhealthy), `drone2_1`〜`drone2_4` (Up 25h)。

## 要相談 (変更は一切加えていない)

### 1. ~/drone がマージ済み作業ブランチに置き去り (deploy)
- 現在ブランチ `verify/membrane-landing-gate` (9cbb0df) は origin/main にマージ済み (#272)。
- しかし整理条件を 2 つ満たさない:
  - 作業ツリーが汚れている: `M isaac_sim/notebooks/setup_isaac_membrane_surface.ipynb`, `?? isaac_sim/notebooks/Untitled.ipynb`
  - drone2 コンテナ 4 本 + isaac-sim が起動中 (25h)
- → 「~/drone は verify/membrane-landing-gate で未コミット変更あり。notebook の変更を commit / stash / 破棄するか手動で判断し、**コンテナ停止後に** `git switch main` で戻すこと」。
- stash も 4 件ある (下記 4)。11-15 に notebook 出力を stash した形跡があるので、同じ扱いでよいかも含めて人が判断すること。

### 2. ~/drone のマージ済みローカル枝 (祖先として取り込み済み、`-d` で消せる)
`git branch --merged origin/main` に出る (main / 現在ブランチを除く) 8 本:
`feat/hlc-tilt-failsafe` (#275), `feat/omni-actuator-raw-wrench` (#273), `feat/takeoff-landing-yaw-hold` (#274),
`fix/landing-slack-gate-hard` (#266), `fix/settle-handover-single-hlc` (#270), `fix/settle-hold-measured-xy` (#269),
`fix/settle-touchdown-thrust` (#268), **`fix/membrane-staged-landing` (#265 は OPEN のまま)**。
- コンテナ起動中の deploy なので今回は削除していない。停止後に `git branch -d` で消せる。
- **#265 (fix/membrane-staged-landing) は PR が OPEN だが、コミットはすでに main の祖先** (後続 PR に含まれて入った)。close してよいか確認推奨。

### 3. squash/rebase マージ済みで `-d` が効かない枝 (`-D` は使わない方針なので人手で)
- project_rf_rover: `audit/docs-drift-dup-config-mandatory` (#475 MERGED, リモート gone)
- project_drone2: `audit/ros2-structure-coop-load-odom-readiness` (#257 MERGED, リモート gone)
- ~/drone: `feature/coop2-iso-offset` (#259 MERGED, リモート gone), `feature/coop2-iso-load-share` (#258 MERGED),
  `fix/coop2-iso-offset-dir-on-ground` (#262 MERGED), `fix/coop2-iso-stop-on-touchdown` (#263 MERGED)

### 4. ~/drone の未マージ枝と stash
- 未マージ: `feat/coop-load-mass-estimator` (#221 draft OPEN), `feat/coop-staged-landing-config` (#267 OPEN),
  `feat/rl-sim-configs` (#278 OPEN), `fix/coop-ext-force-units` (#227 OPEN),
  `feat/hlc-firmware-c` (PR なし), `feature/voice_recognition` (PR なし)
- stash 4 件:
  - `stash@{0}` membrane notebook outputs (handover run 2026-11-15) — verify/membrane-landing-gate
  - `stash@{1}` membrane notebook outputs before cleanup (2026-11-15) — verify/membrane-landing-gate
  - `stash@{2}` coop notebook outputs (rigid run 2026-11-15) — feat/coop-staged-landing-config
  - `stash@{3}` WIP on feature/omni-sl-align (ed08094) — **9 run 連続で残っている**

### 5. リモートのマージ済み枝 (情報のみ。リモート削除はしない)
- project_rf_rover: `origin/feature/jinnryuu-tougou-476` (前回 5 本 → 1 本)
- project_drone2: `origin/feature/membrane-main-sync-takayama`, `origin/feature/teacher-membrane-takayama`,
  `origin/fix/membrane-staged-landing`, `origin/fix/settle-handover-single-hlc`, `origin/fix/settle-hold-measured-xy`,
  `origin/fix/settle-touchdown-thrust`, `origin/verify/membrane-landing-gate`
- acsl_infra: なし

## 前回 (11-06) からの差分
- 解消: ~/drone `feat/required-sensors-gate`・`fix/sitl-px4-config-pass`、~/rover `feat/required-sensors-gate` (squash 済み 3 本) は消えている。
- 新規 stash: 11-15 の notebook 出力 3 件 (`stash@{0}`〜`{2}`)。
- 新規: ~/drone が main 以外 (verify/membrane-landing-gate) に置き去り。ローカル枝が 20 本に増えた (祖先マージ済み 8 / squash 済み 4 / 未マージ 6)。
- src 側のローカル audit/* は、上の squash 済み 2 本を除き、すべて OPEN draft PR の head (rf 9 本: #441-443,#445-447,#463-465 / drone2 10 本: #225,#228-231,#241,#242,#247,#248,#271)。

## 検証
- 変更を加えていないため、整理後の検証は不要。全 checkout の状態は上表のコマンド (`git status --porcelain --branch` / `git branch -vv` / `git branch --merged origin/main` / `git branch -r --merged origin/main` / `git stash list` / `gh pr list --state all`) の出力で確認した。
