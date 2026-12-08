# 2026-11-26 docs-drift (host: ruth)

## 調べた範囲
- 前回の基準線: rover `e128abde` / drone2 `ff6bff6` / infra `e581b29` (2026-11-15 run)
- **project_rf_rover / acsl_infra**: origin/main は基準線から変わっていない (`git diff --stat` が空)。走査は不要だった。
- **project_drone2**: `ff6bff6..38453c4` の 76 ファイル、+7843 行。主な追加物:
  - 膜の協調搬送 (#272): config、`README_membrane_surface.md`、notebook、record/replay スクリプト
  - 三角梁 (#281): `tools/simulation/README_triangle*.md`、`README_teacher_share.md`、notebook 3 冊
  - RL/X-Mobility の config (#276/#278): `config/xmobility/`、`*_rl.yaml`
  - HLC の傾斜フェイルセーフ、takeoff/landing のヨー、OmniActuator の raw wrench (#273〜#275)
- 照合したもの:
  - 新しい md 4 本に出てくるパス・ノート・スクリプト・コマンド
  - 新しい config 15 本の先頭コメントと `include:`/`phases:`/`extends:` の参照先 (Explore に fan-out)
  - `SITL_OMNI_MULTI` (`project_launch.sh:440-476`、N 引数あり) と `disaac` (`acsl_infra/commands/scripts/disaac`) が実在すること

## 確証指摘 → PR
| # | リポ | 指摘 | PR |
|---|---|---|---|
| 1 | project_drone2 | `tools/simulation/README_triangle_chase.md:10` が削除済みの `record_triangle_chase.ipynb` を指している。18e3d4d でこのノートを `triangle_chase_movie.ipynb` に統合したとき、同じ README の 4 行目と 13 行目は直したが 10 行目だけ残った。「`triangle_chase_movie.ipynb` 前半Aの記録開始セル」に直した。 | https://github.com/acsl-tcu/project_drone2/pull/285 (draft) |

- 検証: 直し先のノートが実在することを `ls` で確認した。前半A「1. Play中・arm前に記録開始」セルがあることを Read で確認した。変更は md だけなので、ビルドへの影響はない。
- ラベル `nightly-audit` は付けていない。過去の実測でラベル系の操作は deny と分かっているので、今回は試していない。

## 捨てた候補・要相談
- `config/controller/hlc_xmobility.yaml:2` の「#277 の rl_hybrid.yaml」: リポ内に該当ファイルがない。ただしこれは PR 番号つきの出典注記で、パス参照ではない。**指摘にしない**。
- `config/xmobility/{normal,rl}.yaml:20` の「X-Mobility ランチャー (project_launch.sh / Xmobi)」: 現在の main にはまだ実装がない。open PR #280 (`feat/xmobility-infra`) が入れる予定のものなので、ドリフトではなく先行記述。**#280 の merge 後に再確認する**。
- `project_launch.sh:478` の usage 行に `SITL_OMNI_MULTI` が載っていない (:499 の help には載っている)。管理者が保守するデプロイ用ファイルなので**要相談** (軽微)。
- `README_triangle.md:10,70` などの `/home/student/deploy_test/...` はホスト上の作業パスで、リポ内の参照ではない。対象外とした。
- M52 (REQUIRED_SENSORS.md の「35 本」) は前回からの持ち越しで、引き続き要相談。

## 滞留 draft (drone2)
#271/#248/#247/#242/#241/#231/#230/#229/#228/#225/#221 が open のまま。前回、#229/#242/#228/#230 は close を推奨した (変化なし)。

## 権限メモ
- 今回は `git grep -n <pat>` と `git grep -n -l <pat>` (pathspec なし、ツリー指定なし) も deny された。
  拒否メッセージ原文: "Permission to use Bash has been denied because Claude Code is running in don't ask mode."
  代わりに Explore (Grep/Read) と `git show <commit> -- <path>` を使った。
- `git checkout -b`、`git add`、`git commit -F`、`git push -u`、`gh pr create --draft --body-file` は許可された。

## 次回の基準線
rover `e128abde` / drone2 `38453c4` / infra `e581b29`
