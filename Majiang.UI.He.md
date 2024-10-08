捨て牌を表示するクラス

## クラスメソッド

### constructor()
  - **root** - [[DOM]]
  - **pai**  - function
  - **he** - [Majiang.He](https://github.com/kobalab/majiang-core/wiki/Majiang.He)
  - **open** - boolean

**root** で指定されたDOMノードに捨て牌(河)を表示するインスタンスを生成する。
**pai** は [[Majiang.UI.pai]] が生成した牌表示関数、**he** は表示対象の河である。
**open** が偽の場合、手出し/ツモ切りを区別せず表示する。

**root** 配下は以下の構成であることを期待している。

``` .pug
root
  .chouma
  .dapai
```
``.chouma`` はリーチ宣言したことを示すリーチ棒、``.dapai`` は捨て牌の表示領域である。

インスタンスを生成しただけでは河は表示しない。
表示するためには [#redraw](#redraw) の呼出しが必要である。

## インスタンスメソッド

### redraw()
  - **open** - boolean
  - *返り値* - this

河を表示する。
**open** が指定された場合、手出し/ツモ切りの表示を変更する。
基本的には ``.dapai`` に対応するDOMノード内に、コンストラクタに指定した牌表示関数を使用して牌を並べるだけだが、鳴かれた牌は出力せず(つまり鳴かれた牌を表示する方法はない)、6枚ごとに ``.break`` でマークされたDOMノードを挟む。
リーチ宣言牌は ``.lizhi`` で囲み、**open** が真の場合は、ツモ切りの牌には ``.mopai`` でマークする。
また、リーチ宣言前は ``.chouma`` に対応するDOMノードを ``.hide`` でマークしている。

6つ切り、ツモ切り、リーチ宣言をどのように表示するかはCSSに委ねられる。
例えば ``.break`` のノードを適当な幅のインライン要素とすれば捨て牌は一列に並ぶが、ブロック要素とすれば6枚ごとに切って縦に並ぶようになる。

### dapai()
  - **p** - [牌](https://github.com/kobalab/majiang-core/wiki/牌)
  - *返り値* - this

**p** で指定された牌に対応するDOMノードを ``.deleted`` のマークをつけて河に追加する。
リーチ宣言牌の場合はさらに ``.lizhi`` で囲む。

``.deleted`` とマークされた牌をどのような方法で打牌されたように見せるかは、CSSに委ねられる。
電脳麻将では、かつては点滅表示させていたが、現在は少しずらした状態で河に並べている。

## 使用例
``` .js
    const pai = Majiang.UI.pai($('#loaddata'));     // 牌表示関数を生成

    /* 河を生成し、捨て牌を河に並べる */
    let he = new Majiang.He();
    for (let p of ['z6_','p3','p4_','p7','s9']) he.dapai(p);

    /* id="he" のDOMノードに捨て牌を表示する */
    const view = new Majiang.UI.He($('#he'), pai, he).redraw(true);

    /* リーチ宣言牌を打牌する */
    he.dapai('m1*');
    view.dapai('m1*');
```
