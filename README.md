# ME SKI 3D ⛷️

A downhill ski racing game set in Hokkaido, built with Three.js — **all in a single HTML file**. No build step, no dependencies to install: open `index.html` and race.

**Play:** https://hiroshi789789.github.io/me-ski-3d/

## Features

- **2–6 racers** — pick your field size (default 3). AI racers draw a random skill level every race, so sometimes they beat you.
- **A brand-new random course every race** — gate positions, bend direction, obstacles, jump ramps, snowfall and light are regenerated per race (seed shown on screen), so memorizing the course doesn't work.
- **3 difficulties that change the course itself** — Easy: 10 gates, gentle offsets, 1 ramp. Normal: 12 gates, 2 ramps. Hard: 14 gates, big offsets, tight rhythm, 3 ramps, steep final pitch.
- **750 m Hokkaido course** — red/blue gates (miss = +2 s), jump ramps, a working gondola ropeway crossing the course, sulfur steam vents, layered snow ridges.
- **3 languages** — 繁體中文 / English / 日本語. Best times saved per difficulty.
- **3 cameras** — wide field view (default, resets every race), close chase, first person.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Steer | ← → or A / D | ◀ ▶ buttons |
| Tuck (speed) | ↓ or S (hold) | TUCK (hold) |
| Camera | C | 🎥 button |
| Pause | P | ⏸ button |
| Mute | M | 🔊 button |

## Tech

- Three.js (inlined), procedural terrain/mountains, instanced conifer trees, fixed-step physics (120 Hz) with render interpolation, synthesized WebAudio sound.
- Everything — library, fonts, 3D model, textures — is embedded in the one `index.html` (~2.3 MB). Zero external requests at runtime.

## Credits

- Conifer tree models and snow PBR textures: [Free Game 3D Assets](https://3d.freegameui.net) (CC0 1.0).
- Fonts: Luckiest Guy, Space Grotesk (SIL Open Font License).
- Three.js (MIT).

## License

Code: MIT (see `LICENSE`). Embedded CC0 assets remain CC0.

---

# ME SKI 3D ⛷️（繁體中文）

北海道滑雪競速遊戲，用 Three.js 打造，**全部在單一 HTML 檔案裡**。不用建置、不用裝套件，打開 `index.html` 就能玩。

**線上玩：** https://hiroshi789789.github.io/me-ski-3d/

## 特色

- **2–6 人競賽**：人數可調（預設 3 人）；AI 每局隨機抽實力，有時候會贏過你。
- **每局隨機新賽道**：門旗位置、彎道方向、障礙、跳台、降雪與光線每局重新生成（畫面顯示種子編號），背版無效。
- **三難度＝賽道配置不同**：初級 10 門／偏移小／1 跳台；中級 12 門／2 跳台；高級 14 門／偏移大／節奏緊／3 跳台／末段陡坡。
- **750m 北海道雪道**：紅藍門旗（漏門 +2 秒）、跳台、跨越賽道的纜車、硫磺蒸氣、多層雪嶺。
- **三語介面**：繁體中文／English／日本語；最佳成績分難度保存。
- **三種鏡頭**：廣角全場（預設，每局重置）、近距追隨、第一人稱。

## 操作

| 動作 | 鍵盤 | 觸控 |
|---|---|---|
| 轉向 | ← → 或 A／D | ◀ ▶ 按鈕 |
| 低姿加速 | ↓ 或 S（按住） | TUCK（按住） |
| 切換鏡頭 | C | 🎥 按鈕 |
| 暫停 | P | ⏸ 按鈕 |
| 靜音 | M | 🔊 按鈕 |

## 技術與授權

Three.js（內嵌）、程序化山脊地形、實例化針葉樹、120Hz 固定步長物理＋渲染插值、合成音效。函式庫、字體、3D 模型、紋理全內嵌於單一 `index.html`（約 2.3MB），執行時零外部請求。針葉樹模型與雪地紋理由 [Free Game 3D Assets](https://3d.freegameui.net) 提供（CC0 1.0）；程式碼 MIT 授權（見 `LICENSE`）。

---

# ME SKI 3D ⛷️（日本語）

北海道を舞台にしたダウンヒル・スキーレースゲーム。Three.js 製で、**すべて単一の HTML ファイル**に収まっています。ビルド不要、`index.html` を開くだけで遊べます。

**プレイ：** https://hiroshi789789.github.io/me-ski-3d/

## 特徴

- **2〜6 人レース**：人数調整可能（デフォルト 3 人）。AI は毎レース実力がランダムで、ときどき勝てません。
- **毎回新しいランダムコース**：ゲート位置、カーブの向き、障害物、ジャンプ台、降雪や光まで毎回再生成（シード番号表示）。コースの暗記は通用しません。
- **3 段階の難易度はコース自体が変化**：初級 10 ゲート／1 ジャンプ台、中級 12 ゲート／2 ジャンプ台、上級 14 ゲート／大きなオフセット／3 ジャンプ台／終盤の急斜面。
- **750m の北海道コース**：赤青ゲート（ミスで +2 秒）、ジャンプ台、コースを横切るゴンドラ、硫黄の蒸気、重なる雪の稜線。
- **3 言語対応**：繁體中文／English／日本語。ベストタイムは難易度別に保存。
- **3 種のカメラ**：ワイド（デフォルト、毎レースリセット）、近距離チェイス、一人称。

## 操作

| 動作 | キーボード | タッチ |
|---|---|---|
| 方向転換 | ← → または A／D | ◀ ▶ ボタン |
| タック（加速） | ↓ または S（長押し） | TUCK（長押し） |
| カメラ切替 | C | 🎥 ボタン |
| 一時停止 | P | ⏸ ボタン |
| ミュート | M | 🔊 ボタン |

## 技術とライセンス

Three.js（インライン化）、プロシージャル地形、インスタンシングされた針葉樹、120Hz 固定ステップ物理＋レンダリング補間、合成サウンド。ライブラリ、フォント、3D モデル、テクスチャはすべて単一の `index.html`（約 2.3MB）に埋め込まれ、実行時の外部リクエストはゼロです。針葉樹モデルと雪テクスチャは [Free Game 3D Assets](https://3d.freegameui.net)（CC0 1.0）。コードは MIT ライセンス（`LICENSE` 参照）。
