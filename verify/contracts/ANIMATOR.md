# ANIMATOR 側の `__HARNESS__` 契約

> 2026-11-18 に `../CLAUDE.md` から移した。共通の走らせ方・2 パス構成は `../CLAUDE.md`、契約の一般形は `../harness/contract.md`。

### ANIMATOR 側の契約（animator.html 末尾）

```js
window.__HARNESS__ = { version:1, kind:'canvas2d', canvas:'#harness-shot', ready, seek, render, info }
```

覚えておくべき設計判断は4つ。

1. **`?ro=1` の窓でしか動かない。**
   `ready()` は現在のコマを全部捨てて決定論フィクスチャを組むため、本窓で誤って呼ばれると
   作業が消える。`AUTOSAVE_OFF`（＝`?ro=1`）でない窓では例外を投げて何もしない。
   config の `html` が `animator.html?ro=1` なのはこのため。**外さないこと。**

2. **撮るのは stage の見た目ではなく専用キャンバス `#harness-shot`。**
   bg → onion → draw → guide を**作業解像度そのまま(1:1)**で合成した1枚を撮る。
   ズーム・ウィンドウサイズ・UIの配置換えに左右されず、**線1本の差がそのまま差分**になる。
   （stageのCSS表示を撮ると縮小リサンプルで1px線の回帰が消える）

3. **フィクスチャは `H_FIX` で完全固定。**
   作業解像度 1024×576 / fps24 / コマ8枚（うち idx5 は空ブロック）/ duration `[2,2,3,2,4,2,2,3]`
   ＝全20ティック / ONION prev2・next1 / 解像度枠＋セーフフレームON / zoom 0.5固定。
   絵は `hDrawTestArt()` が決定論PRNGで描く。**animator の描画プリミティブをひと通り踏む**のが狙い:
   ブレゼンハム直線（`drawLine`）・可変ドット・筆圧の半径補間（`drawLineRadius`）・
   1px固定ドット（`drawDot`）・バケツ（`floodFill`）・オニオンのティント合成・ガイド描画。

4. **`seek(t)` は再生と同じ `frameAtTick()` を使う。**
   tick→表示コマの対応は再生ループと共有の1関数。**ここがズレると検証が嘘になる**ので、
   play() 側の実装を書き換えるときは harness も一緒に効くことを意識する。

`info()` は Canvas2D なので GPU VRAM ではなく **ImageData の実RAM量**を返す。
予算キー互換のため `vramBytesEstimate` という名前で返している（`budget.maxVramBytes` が効く）。
7コマ × 1024×576×4B ＝ 約16.5MB が現在の実測。

#### 予算（ANIMATOR・2026-08-05 実測 → 約1.5〜2倍を上限に設定）

| 項目 | 実測 | 上限 | 何を捕まえるか |
|---|---|---|---|
| `maxTTFFms` | 266〜276ms | 800 | 起動〜初回描画。重い初期化の混入 |
| `maxLongestFrameMs` | 180〜185ms | 300 | 最長フレーム。**内訳は430KBのHTML/JS評価そのもの**（起動時1回） |
| `maxVramBytes` | 16.5MB | 24MB | コマのピクセルバッファ。バッファ二重持ちの検出 |
| `allowedPixelRatio` | 0.000% | 0.02% | 実測が完全にビット一致なので極小で締めている |

`allowedPixelRatio` を 0.02% まで下げてよい根拠 = 同一環境の連続実行で **6コマすべて 0.000%**。
負のコントロールも取ってある: `drawDot` の2px経路を `drawDotRadius` に差し替えると
6コマ中5コマが 0.14〜0.22% で FAIL する（＝ちゃんと歯が立っている）。

#### 新しいコマ位置（seek）を足すとき（ANIMATOR）

`verify.animator.config.json` の `seeks[]` に `{label, timeMs}` を足す。
`timeMs → tick` は `floor(t / (1000/24))`。現在の duration 配列だとティック境界は
`0,2,4,7,9,13,15,17,20`（コマ 0〜7）。`a05_empty`(583ms→tick13) は**空ブロックが
直前の絵を出す**経路を踏むために置いてある。消さないこと。
