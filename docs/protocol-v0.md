# depth-core protocol v0 (draft)

[日本語](#日本語) | [English](#english)

## 日本語

**下書き。** 今ある Kinect ブリッジの出力（実際に nodebase の `sense.body.*` が読んでいる形）を出発点にし、複数台・会場座標・物の検出を足す方向で固めます。

### 現状の形（Kinect ブリッジ、ws://PC:9101、約 30 コマ/秒の JSON）
- `present`、`n_fg`、`centroid`[x,y,z]、`velocity`[x,y,z]、`bbox_min`/`bbox_max`、`width`/`height`/`depth`、`nearest_z`、`mask`（80×72 ビットを base64）。
- `--skeleton` で `bodies: [{id, joints: {名前: [x,y,z,信頼度 0〜3]}}]`（32 関節）。関節名は `pelvis` … `ear_r`（左右は `_l`/`_r`）。
- 単位はメートル。カメラ座標（x 右、y 下、z 奥）。

### 足すもの（案）
- 層: L0 機種ごとの取り込み → L1 較正 → L2 統合（会場座標: メートル、y 上）→ L3 認識（人・物・ID・確かさ・最後に見た時刻・カバー範囲）→ L4 配信と録画再生。
- 機種差は L0 で隠す。アプリは機種を知らない。
- 配信は WebSocket（説明は JSON、点群は 2 進）と OSC/UDP（軽い値）。メッセージに `schema`（版）、`frame`、`t`（時刻）、`coord`（`camera` か `venue`）を持たせる。
- 遅れの目標は人の追従で 50 ms 級（未計測。最初の確認項目）。

## English

**Draft.** It starts from what the current Kinect bridge emits (the shape nodebase's `sense.body.*` already reads) and adds multi-camera, venue coordinates and object detection.

### Current shape (Kinect bridge, ws://PC:9101, JSON at about 30 frames/s)
- `present`, `n_fg`, `centroid` [x,y,z], `velocity` [x,y,z], `bbox_min`/`bbox_max`, `width`/`height`/`depth`, `nearest_z`, `mask` (80×72 bits, base64).
- With `--skeleton`: `bodies: [{id, joints: {name: [x,y,z,confidence 0..3]}}]` (32 joints), names `pelvis` … `ear_r` (`_l`/`_r` for sides).
- Metres, camera frame (x right, y down, z away).

### To add (proposal)
- Layers: L0 per-device capture → L1 calibration → L2 fusion (venue coordinates: metres, y up) → L3 recognition (people, objects, ID, confidence, last-seen time, coverage) → L4 delivery and recording playback.
- Device differences are hidden in L0; apps never know the device.
- Delivery over WebSocket (JSON descriptions, binary point clouds) and OSC/UDP (light values). Messages carry `schema` (version), `frame`, `t` (time) and `coord` (`camera` or `venue`).
- Latency target for person following: about 50 ms (unmeasured; the first thing to check).
