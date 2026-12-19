# Xtion Pro Live: software options and point-cloud interaction (v0, 2026-12-19)

[日本語](#日本語) | [English](#english)

## 日本語

事実は出典つき、推測は「推測」と書く。nuitrack.com はこのクラウドから開けず、価格・試用の制限は未確認。

| 候補 | 取れるもの | OS | 保守・ライセンス | nodebase への載せ方 |
|---|---|---|---|---|
| OpenNI2 + NiTE2（旧 PrimeSense） | 深度、骨格（NiTE2） | Windows。Mac/Linux は PrimeSense Sensor モジュールが別に要る | OpenNI2 は Apache-2.0 だが、フォークは 2022 年や「保守終了」の表記。NiTE2 は元の配布先から取れず、ROS の質問でも入手と動作の失敗が報告されている | 今の `xtion_bridge`（自作、深度のみ）に骨格を足す道。入手できる保証がなく**おすすめしない** |
| Nuitrack | 骨格・手（深度から） | Windows・Linux・Android・iOS（beta）。Mac の記載なし | 2025 Q2 に 0.38.2。商用は有料（センサー単位または年額の報告、価格は未確認）。Xtion は「Asus Xtion」と記載、Pro Live の明記なし | 橋渡し（depth-core）が受けて同じ JSON の `bodies` に出す。有料・クローズなので、試すなら試用で |
| MediaPipe（Xtion の RGB を使う） | 手 21 点・全身 33 点（RGB のみ。深度は使わない） | ブラウザ（Win/Mac） | コードは Apache-2.0。モデルファイルの条件は公式で要確認 | 基盤の `sense.hand`（PR #183）がそのまま使える。ただし Xtion の RGB は 320×240（12/18 の試験）で、手の精度は**推測で低い**。ウェブカメラの方が向く |
| 深度だけから人体・手を推定する公開モデル | 2D 全身（論文 2025）など | 研究コード | 公開コードの有無は未確認。リアルタイムの実績も未確認 | 今は採らない（見守りのみ） |
| 自作の特徴量（今の `xtion_bridge`） | 人の有無、重心、速さ、前景マスク、点群 | Windows | 自作・MIT | **現状で十分な用途**: 位置・動きの量・ゾーンでの連動（ダンス連動の S1〜S3）。骨格や手は取れない |

結論（推測を含む）: Xtion は **点群と前景（位置・動きの量）を取るセンサー**として使い、骨格や手の細かい動きは Azure Kinect か、ウェブカメラ＋MediaPipe に任せる。Xtion で骨格が必要なら Nuitrack の試用を 1 度だけ試す。

### 点群のインタラクティブ
- 方式（推測。実験で確かめる）: (1) 3D のゾーンに点が入った量で連動（TouchDesigner の例: Orbbec の点群のフィルタと 3D 検出ゾーン）、(2) 点群そのものを描き、近づいた点を動かす（点を粒子にする）、(3) 点群の占有ボクセルから「広がり」「高さ」「2 人の距離」を特徴にする。
- 置き場: 受け手の `sense.pointcloud.*`（占有量・ゾーン・重心・広がり）を nodebase に、点の描画は nodebase の 3D 描画（three.js）に。点群そのものは重いので depth-core が間引き（ボクセル）して 2 進で配信する。
- 道具: Open3D（MIT）・PCL（BSD）は depth-core の中で較正・統合・間引きに使える候補（推測。今回の検索では実績を確認できず）。TouchDesigner は点群の演出に実績があるが、基盤の外のソフトで、有料（非商用は無料の版あり、未確認）。

### 出典
- NiTE2 の入手: https://answers.ros.org/question/254827/getting-skeleton-tracker-work-on-asus-xtion-pro-live/
- OpenNI2 フォーク: https://github.com/structureio/OpenNI2 の関連（structure.io/openni）、https://structure.io/openni/
- Nuitrack: https://github.com/3DiVi/nuitrack-sdk （0.38.2、25Q2、対応 OS と対応機種）
- Nuitrack の価格の報告（古い、第三者）: https://3dclub.orbbec3d.com/t/openni-vs-astra-sdk/1849
- MediaPipe Hands: https://ar5iv.labs.arxiv.org/html/2006.10214
- 深度のみの姿勢推定（2025）: https://scholarworks.sogang.ac.kr/item/4b9c0096-316e-4154-84aa-d46d39a8289f
- 点群×TouchDesigner: https://derivative.ca/community-post/tutorial/how-i-build-interactive-installations-depth-cameras-touchdesigner/74384

## English

Facts carry sources; guesses are labelled. nuitrack.com cannot be opened from this cloud session, so price and trial limits are unverified.

| Option | Gives | OS | Maintenance / licence | How it plugs into nodebase |
|---|---|---|---|---|
| OpenNI2 + NiTE2 (ex-PrimeSense) | depth, skeleton (NiTE2) | Windows; Mac/Linux need the separate PrimeSense Sensor module | OpenNI2 is Apache-2.0 but forks are dated 2022 or "no longer maintained"; NiTE2 could not be downloaded from its original host and a ROS thread reports failures getting it working | Would add skeletons to the current `xtion_bridge` (depth only). No guarantee of obtaining it: **not recommended** |
| Nuitrack | skeleton, hands (from depth) | Windows, Linux, Android, iOS (beta); no macOS mention | 0.38.2 in 2025 Q2; commercial use is paid (per sensor or annual per reports; price unverified); lists "Asus Xtion", Pro Live not named | depth-core receives it and emits the same JSON `bodies`. Paid and closed: try the trial only |
| MediaPipe (on the Xtion's RGB) | hand 21 points, body 33 points (RGB only, no depth) | browser (Win/Mac) | code Apache-2.0; model-file terms need checking officially | nodebase `sense.hand` (PR #183) works as is. But the Xtion RGB is 320×240 (12/18 test), so hand accuracy is **probably poor (guess)**; a webcam suits better |
| Public depth-only body/hand models | 2D body (2025 paper) etc. | research code | code release and real-time use unverified | not adopted now (watch only) |
| Own features (current `xtion_bridge`) | presence, centroid, speed, foreground mask, point cloud | Windows | own, MIT | **Enough for**: position, amount of motion, zone-triggered links (dance-link S1–S3). No skeleton or hands |

Conclusion (partly a guess): use the Xtion as a **point-cloud and foreground (position / motion amount) sensor**; leave skeleton and fine hand motion to Azure Kinect or webcam + MediaPipe. If the Xtion must give a skeleton, try a Nuitrack trial once.

### Point-cloud interaction
- Ways (guess; to be tested): (1) link to how many points enter 3D zones (a TouchDesigner example filters an Orbbec cloud and builds 3D detection zones); (2) draw the cloud itself and push points near a body (points as particles); (3) take spread, height and distance between two people from the occupied voxels.
- Where: receiving nodes `sense.pointcloud.*` (occupancy, zones, centroid, spread) in nodebase; drawing in nodebase's 3D view (three.js). The cloud is heavy, so depth-core thins it (voxels) and delivers it in binary.
- Tools: Open3D (MIT) and PCL (BSD) are candidates inside depth-core for calibration, fusion and thinning (guess; no track record confirmed in this search). TouchDesigner has precedent for point-cloud visuals but is outside the base and commercial (a free non-commercial edition, unverified).

### Sources
Same URLs as the Japanese section.
