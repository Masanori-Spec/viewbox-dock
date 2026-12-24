# ViewboxDock｜縦横に変わるSVGの表示枠で、図の要点を守る

[配布ZIPをダウンロード](./ViewboxDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実レンダー比較カード（配布ZIP内: `examples/card.pdf`） · 主例レビュー（配布ZIP内: `examples/gallery/review.html`） · 明示クリップ付きSVG（配布ZIP内: `examples/gallery/after-symbol.svg`） · 平坦化SVG（配布ZIP内: `examples/gallery/after-baked.svg`） · 平坦化PDF（配布ZIP内: `examples/gallery/native/after-baked.pdf`） · 方法（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

同じ図案を正方形のカードと横長ヘッダーに表示する。中央で切り取ると左側の重要マークが切れ、全面表示にすると今度は余白が出ることがあります。SVGのpreserveAspectRatioのmeet/slice（全体を収める／枠を埋める）と9方向の整列を、複数の表示枠にまたがって判断します。

ViewboxDockは制作者が明示する保護矩形、余白条件、アンカー位置、最低倍率、全面塗り条件、許容整列候補から、**共有する整列レシピ数→費用合計→変更素材数**が最少となる割当てを求めます。同じ素材には全枠共通の整列を使用。角の座標は有理数で正確に照合し、元図の矩形を編集しません。合成例は実際のsymbol/useと明示的clipPath、比較用平坦化SVGを出力します。

## すぐ見る
1. ZIPを展開し card.pdf（配布ZIP内: `examples/card.pdf`） と gallery/review.html（配布ZIP内: `examples/gallery/review.html`） を確認。合成5素材、全10枠。旧整列5種類→3種類、費用8・5素材変更。旧5枠の違反をすべて解消。AsterとBirchは左寄せ・上下中央slice、CedarとDawnは右上slice、Emberは中央meet。
2. Dawn固定例（配布ZIP内: `examples/pinned/review.html`） ではDawnの中央上sliceを固定。費用6で4レシピ。2レシピ制限（配布ZIP内: `examples/budget/review.html`）、Aster固定（配布ZIP内: `examples/locked/review.html`） はHOLD。修正SVGなし。分数例（配布ZIP内: `examples/fraction/review.html`） は整数でない倍率・内部の負原点を含む。
3. Inkscape 1.4で after-symbol.svg を開くと、証明用矩形はsymbol定義、各枠はuseと外部clipPath。編集は原素材のsymbolを変更する方法を想定。印刷などで固定寸法に展開したい場合は after-baked.svg/after-baked.pdf を参照。

**重要な実機差:** 主例・固定例・分数例において、外部clipPath付きsymbol/useと平坦化はInkscape 96/192dpiの3,434,240 RGBAピクセルが完全一致。入れ子svgのoverflow="hidden"だけを使う対照（before/after-nested.svg）はInkscapeで実際に枠外に漏れ、全506,400画素差、406,080枠外描画画素。これは推奨出力ではありません。PDF書出し後のPoppler 96dpiではsymbol版と平坦化版の境界1列に主例160、固定240画素差（最大チャンネル差45）がありました。**PDF境界画素の同一性が必要なら平坦化版を選び、対象アプリで確認してください。**

## 自分の表示枠を計算
Python 3.10+、標準ライブラリのみ。新しい出力フォルダ指定。
```sh
python3 viewboxdock.py examples/gallery.json my-gallery
```
成功0、不可3、入力/出力エラー1。plan.json・review.html、成功時のみlayout.json・before/after各3種SVG。上書きしません。

- title、assets（1〜10件）、max_recipes（1〜素材数）。
- asset: id、viewbox [minX,minY,width,height]、background（全viewBoxを覆う不透明#RRGGBB）、rects（1〜16件、id/box [x,y,w,h]/fill）。矩形はviewBox内。viewBox原点・矩形座標は整数−2048〜2048、寸法1〜1024。
- current、allowed（1〜18候補、recipe/cost）。recipeはxMin/xMid/xMax＋YMin/YMid/YMax＋空白＋meet/slice。例 "xMinYMid slice"。費用0〜10000、現行候補は0。固定には現行候補1件。非等方noneは非対応。
- profiles（1〜5件）: id、size [w,h]（整数8〜512px）、protect（保護する矩形ID配列）、margin [left,top,right,bottom] px、full_bleed（trueなら全面が背景矩形で覆われる）、min_scale [分子,分母]（正整数1〜2048）、anchor（nullまたはpoint [x,y] とbounds [left,top,right,bottom]、枠内の許容範囲）。保護矩形は指定余白以内、アンカーは範囲内。候補積200万以下。
- IDはASCII英字開始・英数字・アンダースコア40文字以内。

このツールは不透明な矩形で構成した合成図案、正の均一拡大縮小、指定の有限表示枠だけを扱います。複雑なSVGのパス・文字・効果・ストローク・マスク・CSS・外部画像・可変配置・透過素材を自動解析しません。保護指定は制作者の申告。表示枠が未指定のサイズで成立することや実ブラウザー・印刷機で同じ見た目になることは保証しません。

## 再試験
同一環境 Python 3.10+、Inkscape 1.4、Poppler、NumPy、Pillow 13、ReportLab。新しい出力フォルダへ:
```sh
bash tests/verify_release.sh /absolute/path/to/new-proof
```
独立オラクル、生成SVG、実アプリの96/192dpiレンダーとPDFラスタ、既知の負例、比較カードを再確認。追加通信・音声・有料APIなし。
