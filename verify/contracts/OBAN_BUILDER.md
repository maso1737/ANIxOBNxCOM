# OBAN BUILDER 側の `__HARNESS__` 契約

> 2026-11-18 に `../CLAUDE.md` から移した。共通の走らせ方・2 パス構成は `../CLAUDE.md`、契約の一般形は `../harness/contract.md`。

### OBAN BUILDER 側の契約（oban-builder.html 末尾）

```js
window.__HARNESS__ = { version:1, kind:'canvas2d', canvas:'#harness-shot', ready, seek, render, info }
```

OBAN固有の事情が3つある。

1. **canvas がウィンドウそのもの。**
   OBANは `VW/VH/DPR`＝`innerWidth/innerHeight/devicePixelRatio` でステージを作るので、
   **ウィンドウ幅が変わると絵が変わる**。フィクスチャで `VW=960 / VH=540 / DPR=1` と
   `cv.width/height` を直接固定してから撮る。ここを固定しないとVRTが成立しない。

2. **PREVIEW相当の状態で撮る（`mode='take'` ＋ `PV.on=true`）。**
   IN演出・ドリフト・ワイプ・字幕は **P が非null のときだけ**動くので、出力と同じ経路を通すために
   この2つを立てる。あわせて `cleanView=true` でグリッド／ガイド／TAKE軌道を消す。

   > **2026-08-14 変更**: `prect()` の PLACE/TAKE 分岐は廃止。両モードとも
   > `planeZoom(z,eff) = z * (1+max(0,z-1)*0.22)^(2*eff-1)` を使う（引き z≤1 は全プレーン同倍率 ／
   > 寄り z>1 で手前ほど大きい）。旧式 `1+(z-1)*lerp(0.55,1.25,depth)` は **z<1 で手前が奥より小さくなり
   > 前後が逆に見えた**ため差し替えた。この変更で **baseline を全6コマ更新済み**
   > （更新後の再実行で 6/6 = 0.000%）。負のコントロールの記述（下）はパララックス係数 `pf` 側の話なので有効。

3. **`?harness=1`（`HARNESS_ON`）の窓でしか動かない。** 同じ鍵で `save()` と `load()` を
   封鎖しているので、検証窓は localStorage の `oban-project` を**読みも書きもしない**。
   （実データを入れた窓で確認済み: harness窓で fixture を組んでも保存値は `USER_WORK` のまま）

#### フィクスチャの構成（`OB_FIX` / `obBuildProject`）

| 要素 | 何を踏むか |
|---|---|
| BG (depth 0.12) | パンのパララックス係数 `pf=lerp(0.7,1.2,depth)` の浅い側 |
| MID / MID2 | 通常パネル。MID2 は **KF3→KF4 の長いトラベルの経路上**に置いてある |
| SEQ (連番) | `seqIdx`/`panelImg` の連番送り（`mode:'loop'`・`trigger:'always'`＝**tSの純関数**） |
| FRAME | **台形quadマスク**・内部パララックス(`par`)・IN演出 `slide-l`・drift `push-in`・枠線・**whiteoutワイプ** |
| FRAME の子 ×2 | `childRect()` の深度差（フレーム内パララックス） |
| テキスト ×2 | ルート縦書き＋**KF窓つき**フレーム内テキスト（`kfWinAlpha`） |
| TAKE KF ×4 | dwell/travel の区間割り・ease 3種（smooth/inout/outCubic） |

`trigger:'enter'` の連番は使わないこと。`p._t0` に**初回可視時刻を焼き込む**＝tの純関数でなくなり、
seek の順番で結果が変わる（契約違反）。

#### 区間の地図（この構成での実測値）

```
dwell0 0〜0.1199 / travel 〜0.2612 / dwell1 〜0.3570 / travel 〜0.5083
dwell2 〜0.6522 / travel 〜0.8921 / dwell3 〜1.0        wipeP = 0.4425
```

`seek(t)` は **1周＝`OB_FIX.cycleMs`(4000ms) 固定**で P に写す（アプリのPREVIEW速度は `TT.total`
依存だが、VRTに要るのは「同じtなら同じP」だけ）。so `timeMs/4000` がそのまま P。

#### 予算（OBAN・2026-08-05 実測）

| 項目 | 実測 | 上限 | 何を捕まえるか |
|---|---|---|---|
| `maxTTFFms` | 226〜232ms | 600 | 起動＋素材生成＋TAKE構築＋`computeWipeP`(400サンプル) |
| `maxLongestFrameMs` | 158〜163ms | 300 | 最長フレーム（起動時のスクリプト評価が主） |
| `maxVramBytes` | 4.23MB | 6MB | 素材画像のRAM（9枚） |
| `allowedPixelRatio` | 0.000% | 0.02% | 他2ツールと同じ |

負のコントロール: パララックス係数を `lerp(0.7,1.2,...)` → `lerp(0.7,1.18,...)` に変えると
6コマ中4コマが 0.875〜7.4% で FAIL する。**残り2コマが0%なのは正常**:
`o01_p000` はカメラが原点（`cam.x*pf=0` で係数が効かない）、`o03_p045_wipe` は画面の約87%が
白に飛んでいて幾何の差が出ない。**この2枚はワイプと初期状態の番人**であって、レイアウトの番人ではない。
