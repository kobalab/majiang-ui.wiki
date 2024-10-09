牌山を表示するクラス

## クラスメソッド

### constructor()
  - **root** - [[DOM]]
  - **pai**  - function
  - **shan** - [Majiang.Shan](https://github.com/kobalab/majiang-core/wiki/Majiang.Shan)

**root** で指定されたDOMノードに牌山を表示するインスタンスを生成する。
現在の実装では、表示するのはドラ表示牌、裏ドラ表示牌と残りツモ数のみである(壁牌の表示の実装はしない予定)。
**pai** は [[Majiang.UI.pai]] が生成した牌表示関数、**shan** は表示対象の牌山である。

**root** 配下は以下の構成であることを期待している。
``` .pug
root
  .baopai
  .fubaopai
  .paishu
```
``.baopai`` はドラ表示牌の表示領域、``.fubaopai`` は裏ドラ表示牌の表示領域、``.paishu`` は残りツモ数の表示領域である。

インスタンスを生成しただけでは牌山は表示しない。
表示するためには [#redraw](#redraw) の呼出しが必要である。

## インスタンスメソッド

### redraw()
  - *返り値* - this

牌山を表示する。

配牌直後でドラ表示牌 <span style="white-space:pre;"><img src="https://kobalab.github.io/paiga/sou1.gif" width="19" height="26" alt="s1"></span> の場合、root配下を以下の構成のDOMノードに変更する。
``` .pug
root
  .baopai
    .pai(data-pai="s1")
    .pai(data-pai="_")
    .pai(data-pai="_")
    .pai(data-pai="_")
    .pai(data-pai="_")
  .fubaopai
    .pai(data-pai="_")
    .pai(data-pai="_")
    .pai(data-pai="_")
    .pai(data-pai="_")
    .pai(data-pai="_")
  .paishu 70
```

### update()
  - *返り値* - this

牌山の残りツモ数の表示を更新する。

## 使用例
``` .js
    const pai = Majiang.UI.pai($('#loaddata'));     // 牌表示関数を生成
    const shan = new Majiang.Shan();                // 牌山を生成

    /* id="shan" のDOMノードに配牌時の牌山を表示する */
    const view = new Majiang.UI.Shan($('#shan'), pai, shan).redraw();

    let p = shan.zimo();    // 牌山から一枚ツモる
    view.update()           // 残りツモ数を更新する
```
