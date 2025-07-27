手牌を表示するクラス

## クラスメソッド

### constructor()
  - **root** - [[DOM]]
  - **pai**  - function
  - **shoupai** - [Majiang.Shoupai](https://github.com/kobalab/majiang-core/wiki/Majiang.Shoupai)
  - **open**  = true - boolean

**root** で指定されたDOMノードに手牌を表示するインスタンスを生成する。
**pai** は [[Majiang.UI.pai]] が生成した牌表示関数、**shoupai** は表示対象の手牌である。
**open** が偽の場合、手牌を伏せた状態で表示する。

**root** 配下は以下の構成であることを期待している。

```.pug
root
  .bingpai
  .fulou
```
``.bingpai`` は(打牌可能な)手牌の表示領域、``.fulou`` は副露牌の表示領域である。

インスタンスを生成しただけでは手牌は表示しない。
表示するためには [#redraw](#redraw) の呼出しが必要である。

## インスタンスメソッド

### redraw()
  - **open** - boolean
  - *返り値* - this

手牌を表示する。
**open** が指定された場合、手牌を 見せる/伏せる の状態を変更する。

<span style="white-space:pre;"><img src="https://kobalab.github.io/paiga/2/m1.png" width="24" height="32" alt="m1"><img src="https://kobalab.github.io/paiga/2/m2.png" width="24" height="32" alt="m2"><img src="https://kobalab.github.io/paiga/2/m3.png" width="24" height="32" alt="m3"><img src="https://kobalab.github.io/paiga/2/p4.png" width="24" height="32" alt="p4"><img src="https://kobalab.github.io/paiga/2/s8.png" width="24" height="32" alt="s8"><img src="https://kobalab.github.io/paiga/2/s8.png" width="24" height="32" alt="s8"><img src="https://kobalab.github.io/paiga/2/s8.png" width="24" height="32" alt="s8">&nbsp;<img src="https://kobalab.github.io/paiga/2/p0.png" width="24" height="32" alt="p0">&nbsp;&nbsp;<img src="https://kobalab.github.io/paiga/2/s7_.png" width="32" height="24" alt="s7-"><img src="https://kobalab.github.io/paiga/2/s6.png" width="24" height="32" alt="s6"><img src="https://kobalab.github.io/paiga/2/s8.png" width="24" height="32" alt="s8">&nbsp;<img src="https://kobalab.github.io/paiga/2/z1.png" width="24" height="32" alt="z1"><img src="https://kobalab.github.io/paiga/2/z11_.png" width="32" height="48" alt="z11="><img src="https://kobalab.github.io/paiga/2/z1.png" width="24" height="32" alt="z1"></span>

上記の手牌の場合、root配下を以下の構成のDOMノードに変更する。
```.pug
root
  .bingpai
    .pai(data-pai="m1")
    .pai(data-pai="m2")
    .pai(data-pai="m3")
    .pai(data-pai="p4")
    .pai(data-pai="s8")
    .pai(data-pai="s8")
    .pai(data-pai="s8")
    span.zimo
      .pai(data-pai="p0")
  .fulou
    span.mianzi
      .pai(data-pai="m1")
      span.rotate
        .pai(data-pai="m1")
        .pai(data-pai="m1")
      .pai(data-pai="m1")
    span.mianzi
      span.rotate
        .pai(data-pai="s7")
      .pai(data-pai="s6")
      .pai(data-pai="s8")
```
ツモった牌は ``.zimo`` で囲む。
副露面子は副露順にそれぞれ ``.mianzi`` で囲み、副露したことを示す横向きの牌はさらに ``.rotate`` で囲む。
Majiang.UI はDOMを生成するだけなので、それをどのように表示するかはCSSに委ねられる。
具体的には ``.mianzi`` を右から順に表示し、``.rotate`` を90°回転させる設定が必要になるであろう。

### dapai()
  - **p** - [牌](https://github.com/kobalab/majiang-core/wiki/牌)
  - *返り値* - this

**p** で指定された牌に対応するDOMノードに ``.deleted`` のマークをつける。
**p** に対応する牌が複数ある場合は、あらかじめ ``.dapai`` とマークされているノードを優先する。
**p** が伏せられている場合は、伏せられた牌の中からランダムに選択する。

``.deleted`` とマークされた牌をどのような方法で打牌されたように見せるかは、CSSに委ねられる。
電脳麻将では ``opacity: 0;`` とした上で ``width: 0;`` に至るCSSアニメーションで打牌を表現している。

## 使用例
``` .js
    const pai = Majiang.UI.pai($('#loaddata'));     // 牌表示関数を生成
    let shoupai = Majiang.Shoupai.fromString('m123p4s888p0,z111=1,s67-8');
                                                    // 文字列から手牌を生成
    /* id="shoupai" のDOMノードに手牌を表示する */
    const view = new Majiang.UI.Shoupai($('#shoupai'), pai, shoupai).redraw();

    /* 3つある八筒のうち最初の1つを打牌する */
    shoupai.dapai('p8');
    $('#shoupai .bingpai .pai[data-pai="p8"]')[0].addClass('dapai');
    view.dapai('p8');

    view.redraw();              // 打牌後の(理牌した状態で)手牌を再表示する
```
