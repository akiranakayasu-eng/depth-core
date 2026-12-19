# depth-core

[日本語](#日本語) | [English](#english)

## 日本語

深度カメラ（Azure Kinect、Orbbec、Xtion など）を、どのアプリからも同じ形で使うための共通の核です。**状態: 設計の骨組み（コードはまだありません）。**

- 機種ごとの読み取り → 較正 → 複数台の統合（会場座標、メートル）→ 人と物の検出 → 配信（WebSocket と OSC/UDP）を担当します。
- 機種の SDK は Windows・Linux 向けで Electron の外で動く必要があるため、アプリ（[nodebase](https://github.com/akiranakayasu-eng/nodebase) を使うもの、Rust、Max、Python）とは別の常駐プログラムとして作ります。
- アプリ側の受け手は nodebase のノード（`sense.body.*` など）です。このリポジトリにアプリ名・アプリ固有の処理は入れません。アプリの違いは受け手側のプラグインで足します。
- 約束（プロトコル）の下書き: [docs/protocol-v0.md](docs/protocol-v0.md)。
- 載せないもの: 人が映った録画（骨格・点群・深度の実データ）、IP アドレスや Wi-Fi の情報、機種 SDK の再配布物。試験には合成データを使います。
- ライセンス: MIT。

## English

The shared core that lets any app use depth cameras (Azure Kinect, Orbbec, Xtion, …) in one common shape. **Status: design skeleton (no code yet).**

- It covers per-device capture → calibration → multi-camera fusion (venue coordinates, metres) → person and object detection → delivery (WebSocket and OSC/UDP).
- Device SDKs target Windows and Linux and must run outside Electron, so this is built as a separate resident program, apart from the apps (those using [nodebase](https://github.com/akiranakayasu-eng/nodebase), Rust, Max, Python).
- The receiving side in an app is a nodebase node (`sense.body.*` etc.). This repository contains no app names or app-specific logic; app differences are added as plugins on the receiving side.
- Draft of the protocol: [docs/protocol-v0.md](docs/protocol-v0.md).
- Not included: recordings of people (real skeleton, point-cloud or depth data), IP addresses or Wi-Fi details, redistributed device SDKs. Tests use synthetic data.
- License: MIT.
