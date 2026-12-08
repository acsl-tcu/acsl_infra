# 2026-11-21 backend-smoke: drone × SITL_AP (ruth)

## 対象
- deploy: drone (`/home/sekiguchi/drone`)、mode: SITL_AP、config: `sitl.yaml` (→ `ardupilot/sitl.yaml`)
- 起動コマンド: `dup all SITL_AP sitl.yaml` (注入どおり)
- checkout の状態: HEAD は `feature/coop-offset-pd` ecabebe で、利用者の未コミット変更あり (triangle 系 config と notebook)。
  切り替えずにそのまま実行した (切り替えると利用者の作業ツリーを書き換えるため)。参考: origin/main = 38453c4。
  SITL_AP の経路で使う config (ardupilot/sitl.yaml, sensor/none, estimator/direct, hover/takeoff/landing_reference_enu, controller/pid) は未コミット変更の対象外。

## 事前確認
- `docker ps`: `isaac-sim` だけ稼働中 (Up 40h, unhealthy)。fleet (drone2_N) と px4_hlc は無い。
- `ss -ulnp`: 14540/14550/14580/5760 系の衝突ポートは無い → BLOCKED 条件に当たらない。

## 結果 (2/2 PASS)
| 回 | ardupilot_sitl | mavros2 | drone2 |
|----|----------------|---------|--------|
| 1 | 起動。`Flight battery` は 90s 待って出ず WARNING (既知) | `Got HEARTBEAT`、FCU ArduCopter V4.5.7、IMU detected | `Drone ready: config_name=sitl, backend=mavros, dt=0.02, hz=50`、warmup OK、`/mavros/state received`、SET_MESSAGE_INTERVAL 全 OK、traceback なし |
| 2 | 同上 | `Got HEARTBEAT` | 同上 (`/mavros/state received (1.20s after init)`)、traceback なし |

- arm・takeoff・コンソールの操作は一切していない (bringup の確認まで)。
- 後始末: 各回とも `docker rm -f drone2 mavros2 ardupilot_sitl` で消した。終了時の `docker ps -a` は isaac-sim (利用者のもの、触っていない) だけ。

## 確証のある指摘
なし。PR も無し。

## 要相談 (既知・継続)
- `Flight battery` の sentinel が docker logs に構造的に出ないため、毎回 90s を空費している。修正には project_launch.sh (管理者ファイル) の変更が要る (7/23 以降と同じ)。
- `Contract: saturation missing=['cascade.state']` の WARN が出る。init 時の良性 WARN で、Ready には到達している。自動修正しない。
- `XMLPARSER Error realpath failed` (Fast DDS が既定の XML を探す時のもの) は良性。

SMOKE_RESULT: PASS

---
**昇格台帳**: base `654e4f35a7e6` — 残り mode: SIM (全 PASS で昇格 = gpull common 展開可)
