# CLAUDE.md — verify（VERIFY HARNESS / ANIMATOR）

Animation Paint の単一HTMLツールを**決定論的に**検証するハーネス。
「動くか」ではなく「**毎回まったく同じ絵になるか**」「**重くなっていないか**」を数値で判定する。

源泉仕様は [SPEC_08_VERIFY_HARNESS.md](../SPEC_08_VERIFY_HARNESS.md)。
**2026-11-12 から、このフォルダの `harness/` と `schema/` が正本**（現場で動いている物）。
`LP_motion-graphics/VERIFY_HARNESS/` は最初に作った版で、更新は止まっている（中核の 4 ファイルは今も同一）。
挙動を変えるときは、ここを直して SPEC_08 の version を上げ、スキル `single-html-verify` の `references/` へ写す。

現在の対象は **ANIMATOR / COMPOSER / OBAN BUILDER / ECONTE / LIVE PLATE**（manga-plate は未。SPEC_09 v2 が
まだ出力そのものを変えている最中なので、承認しなおしが常態化する＝いま張っても得にならない）。

| ツール | config | 起動URL（鍵） | 撮るもの | 契約 |
|---|---|---|---|---|
| ANIMATOR | `verify.animator.config.json` | `animator.html?ro=1` | 作画レイヤー合成（1024×576） | [contracts/ANIMATOR.md](contracts/ANIMATOR.md) |
| COMPOSER | `verify.composer.config.json` | `composer.html?harness=1` | コンポ合成（960×540） | [contracts/COMPOSER.md](contracts/COMPOSER.md) |
| OBAN BUILDER | `verify.oban.config.json` | `oban-builder.html?harness=1` | TAKE走行中のステージ（960×540） | [contracts/OBAN_BUILDER.md](contracts/OBAN_BUILDER.md) |
| ECONTE | `verify.econte.config.json` | `econte.html?harness=1` | TIMELINE出力 と GRIDセル（**1280×720**） | [contracts/ECONTE.md](contracts/ECONTE.md) |
| LIVE PLATE | `verify.liveplate.config.json` | `live-plate/index.html?harness=1` | `renderFrame` の mode:'export'＝HTML 書き出しと同じ画（960×540） | [contracts/LIVE_PLATE.md](contracts/LIVE_PLATE.md) |

> ⚠ **撮影キャンバスは 1280×720 を超えないこと。** runner はビューポート既定（1280×720）のまま
> `locator.screenshot()` する。`position:fixed` の要素はスクロールできないので、**大きくすると下が切れる**。
> econte で「出力の下にGRIDセル帯」を付けようとして踏んだ。**2つ撮りたいなら seek の t で撮り分ける**。

**animator だけ鍵が違うのは歴史的理由**。animator には元から別窓用の `?ro=1`（＝autosaveしない窓）が
あったのでそれを流用した。3つとも意味は同じ「**その窓は保存しない**」で、フィクスチャが現在の作業を
捨てても壊れないための安全装置。


## 走らせる

```bash
cd verify
npm install
npm run verify:animator
npm run verify:composer
npm run verify:oban
npm run verify:econte
npm run verify:liveplate
```

- 初回は `baselines/` に正解画像を作るだけで必ず通る。**2回目以降が本番**（比較してPASS/FAIL）。
- 結果は `artifacts/summary.json`（数KB）。**Claudeにはこれだけ渡す**。画像を読ませない。
- 失敗コマは `artifacts/<label>_diff.png` と、summary.json の `unstableRegions`（崩れた矩形＋深刻度）を見る。

意図して見た目を変えたとき（＝baselineの承認・更新）:

```bash
UPDATE_BASELINE=1 node harness/runner.mjs verify.animator.config.json
```

PowerShell から実行する場合は `$env:UPDATE_BASELINE="1"; node harness/runner.mjs verify.animator.config.json`。
`npm run approve:animator` は Git Bash 用（PowerShell では環境変数の書式が違い動かない）。

### ⚠️ Chromium の実体について

`playwright` は **1.61.1 に固定**してある（`^` を付けない）。ブラウザ本体は
`AppData\Local\ms-playwright\chromium_headless_shell-1228` を使う。バージョンを上げると
別リビジョンのブラウザを要求して落ちるうえ、**baseline を撮ったブラウザと変わると差分が出る**。

未インストールで落ちる場合は `npx playwright install chromium` が要るが、
**これは Claude に実行させても反映されない**（AppDataリダイレクト。ルート CLAUDE.md 参照）。
**ユーザー自身のターミナルで実行すること。**

## 2パス構成（v2）

| | 何をするか | 何を見るか |
|---|---|---|
| **Pass1** 決定論VRT | `harness/inject.js` を本体より先に注入（乱数シード固定・仮想クロック・rAF手動ステップ・DPR=1）。`seek(t)→render()` を手動ステップしてスクショ→pixelmatch | 見た目の回帰。実測は取らない（仮想時間なので無意味） |
| **Pass2** 実クロックperf | injectを入れず別ブラウザで**自走**させ、LoAF とメモリを実測 | TTFF / 最長フレーム / RAM推定 |

## 他のツールへ広げるとき

1. 対象HTMLの末尾に `window.__HARNESS__` を実装
   （**素材を自前で描くなら animator.html、素材を読み込ませるなら composer.html** が手本）。
2. **保存しない鍵**を用意して `ready()` の入口で弾く。既存の別窓フラグがあれば流用、無ければ新設。
3. 自走ループは `if(!window.__TEST_MODE__){…}` の側でだけ回す（Pass2用）。
4. `verify.<tool>.config.json` を足して `package.json` に script を1行。
5. 初回実行で baseline を作り、**2回目が0%で通ることまで確認**してからコミットする。
6. できれば**負のコントロール**（わざと1箇所壊して FAIL するか）まで見てからコミットする。
   通ることの確認だけでは「何も検証していないハーネス」でも緑になる。

## ツールごとの契約（`contracts/`）

各ツールの `window.__HARNESS__` が何を返し、何を固定し、どこで踏んだか。**そのツールの検証を触る前に該当ファイルを読む**。新しいツールを足したら `contracts/<TOOL>.md` を足し、上の表に 1 行。

- [ANIMATOR](contracts/ANIMATOR.md)
- [COMPOSER](contracts/COMPOSER.md)
- [OBAN BUILDER](contracts/OBAN_BUILDER.md)
- [ECONTE](contracts/ECONTE.md)
- [LIVE PLATE](contracts/LIVE_PLATE.md)
