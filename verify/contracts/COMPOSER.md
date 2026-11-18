# COMPOSER 側の `__HARNESS__` 契約

> 2026-11-18 に `../CLAUDE.md` から移した。共通の走らせ方・2 パス構成は `../CLAUDE.md`、契約の一般形は `../harness/contract.md`。

### COMPOSER 側の契約（composer.html 末尾）

```js
window.__HARNESS__ = { version:1, kind:'canvas2d', canvas:'#harness-shot', ready, seek, render, info }
```

ANIMATOR と同じ形だが、フィクスチャの作り方が違う。

1. **`?harness=1` の窓でしか動かない。** `HARNESS_ON` が鍵で、同じ鍵で
   `scheduleAutosave()` / `saveAutosaveCells()` / `checkAutosaveRestore()` も止めている。
   **検証窓は `composer_autosave_v1` を一度も開かない**（実測確認済み）。

2. **素材はその場で生成して、実際の IMPORT 経路に流す。**
   `chMakeCell()` が決定論PRNGで PNG data URL を作り、`chBuildPayload()` が PROJECT_v2 を組んで
   `loadJSON()` に渡す。＝ `parseTrackFromJSON` の読み込み側も一緒に検証される。
   画像デコードの完了は `ready()` が `img.decode()` で待つ（待たないと空フレームが撮れてしまう）。

3. **トラック構成が検証範囲そのもの**（`CH_FIX`: 960×540 / 24fps / 48コマ）:

   | トラック | 型 | 何を踏むか |
   |---|---|---|
   | BG | image | Z=+240（奥）。カメラパンの視差が小さい側 |
   | CHAR | anim | **別解像度 480×270**（基点ずれ検出）・8セル×6コマ・**idx5 は空セル**・イーズ3種（`ez` / `ei`-`eo`ベジェ / `hold`） |
   | NULL | null | 親チェーン（FGの親） |
   | FG | image | Z=−150（手前）・**親あり**・アルファ合成 |
   | CAMERA | camera | パン/ドリー/回転/ズーム → 深度別パララックス＋Zソート |

4. **`render()` は `drawFrame()` を直接コンポ解像度1:1で叩く**（`drawCurrentFrame()` ではない）。
   FXチェーン（SATSUEI）・ドラフト再生・FINAL PREVIEW の分岐を通さない素の合成を撮るため。
   **＝現状 FX は検証対象外**。掛けたくなったら `?harness=1&fx=1` のような分岐で
   別ラベルの config を足すのが素直（WebGL経路なので baseline は環境依存が強くなる）。

#### 予算（COMPOSER・2026-08-05 実測）

| 項目 | 実測 | 上限 | 何を捕まえるか |
|---|---|---|---|
| `maxTTFFms` | 384〜391ms | 800 | 起動＋素材生成＋IMPORT＋デコード |
| `maxLongestFrameMs` | 145〜152ms | 300 | 最長フレーム（起動時のスクリプト評価が主） |
| `maxVramBytes` | 7.78MB | 12MB | 素材画像のRAM。BG/FG各2.07MB＋CHAR7枚×0.52MB |
| `allowedPixelRatio` | 0.000% | 0.02% | ANIMATOR と同じ理由で極小 |

負のコントロール: `getKfValue` のイーズ量を 5% 変える（`*ez` → `*ez*0.95`）と
6コマ中4コマが 0.035〜0.227% で FAIL する。**キーフレーム上のコマ（f0 / f24）は
イーズの影響を受けないので 0% のままなのが正常** — 全コマが落ちる想定をしないこと。

#### 新しいコマ位置（seek）を足すとき（COMPOSER）

`timeMs → frame` は `floor(t*24/1000)`。誤差を避けるため `frame*1000/24` がちょうど整数になる
値を選ぶ（0 / 375 / 750 / 1000 / 1250 …）。`c05_f30_empty` は CHAR の空セル区間（frames 30〜35）、
`c04_f24_hold` は `hold` キーの区間、`c06_f44_fade` は `op` フェード区間を踏むために置いてある。
