卓情報を表示するクラス

盤面の表示は [牌譜](https://github.com/kobalab/majiang-core/wiki/牌譜) もしくは [通知メッセージ](https://github.com/kobalab/majiang-core/wiki/メッセージ#通知メッセージ) に連動して行う。

## クラスメソッド

### constructor()
  - **root**  - [[DOM]]
  - **pai**   - function
  - **audio** - function
  - **model** - [卓情報](https://github.com/kobalab/majiang-core/wiki/卓情報) (または [Majiang.Board](https://github.com/kobalab/majiang-core/wiki/Majiang.Board))

**root** で指定されたDOMノードに卓情報を表示するインスタンスを生成する。
**pai** は [[Majiang.UI.pai]] が生成した牌表示関数、**audio** は [[Majiang.UI.audio]] が生成した音声出力関数、**model** は表示対象の卓情報である。

**root** 配下は以下の構成であることを期待している。
``` .pug
root
  .score
    .jushu
    .changbang
    .lizhibang
    .defen
        .main
        .xiajia
        .duimian
        .shangjia
    .shan

  > .player.main
  .shoupai.main
  .he.main
  .say.main

  > .player.xiajia
  .shoupai.xiajia
  .he.xiajia
  .say.xiajia

  > .player.duimian
  .shoupai.duimian
  .he.duimian
  .say.duimian

  > .player.shangjia
  .shoupai.shangjia
  .he.shangjia
  .say.shangjia

  .hule-dialog
  .summary
  .kaiju
    .title
    .player
      .main
      .xiajia
      .duimian
      .shangjia
```
手牌など対局者4人分の表示が必要なものに関しては、``.main``、``.xiajia``、``.duimian``、``.shangjia`` のマークで識別する。
``.main`` にどの対局者を割り当てるかは、インスタンス変数 **viewpoint** が決定する。

各領域の意味は以下の通り。

- ``.score .jushu``: 「東一局」など現在の局を表示する領域。
- ``.score .changbang``: 「本場」の数を表示する領域。
- ``.score .lizhibang``: 「供託リーチ棒」の本数を表示する領域。
- ``.score .defen``: 対局者の現在の持ち点を表示する領域。
- ``.score .shan``: ドラ表示牌、および残りツモ数([[Majiang.UI.Shan]])を表示する領域。
- ``> .player``: 対局者名を表示する領域。回線切断時には ``.disconnect`` とマークする。
- ``.shoupai``: 対局者の手牌([[Majiang.UI.Shoupai]])を表示する領域。
- ``.he``: 対局者の捨て牌([[Majiang.UI.He]])を表示する領域。
- ``.say``: 対局者の発声を文字で表示する領域。
- ``.hule-dialog``: 和了・流局ダイアログ([[Majiang.UI.HuleDialog]])を表示する領域。
- ``.summary``: 対局結果の要約([[summary]])を表示する領域。
- ``.kaiju``: 開局画面を表示する領域
- ``.kaiju .title``: 対局名を表示する領域。
- ``.kaiju .player``: 対局者名を表示する領域。

## インスタンス変数

### viewpoint
``.main`` にどの対局者を割り当てるかを指定する。
0: 仮東、1: 仮南、2: 仮西、3: 仮北。
デフォルトは 0 (仮東)。
**viewpoint** を変更することで盤面を回転し、視点を変更する効果が得られる。

### sound_on
偽の場合、音声を出力しない。

### open_shoupai
真の場合、手牌を常に開いた状態で表示する。(牌譜ビューア用の表示方法)

### no_player_name
盤面に対局者名を表示せず、開局画面の表示も省略する。(対CPU戦用の表示方法)

## インスタンスメソッド

### redraw()
  - *返り値* - this

盤面全体を再描画する。

### update()
  - **data** = {} -  [牌譜](https://github.com/kobalab/majiang-core/wiki/牌譜) もしくは [通知メッセージ](https://github.com/kobalab/majiang-core/wiki/メッセージ#通知メッセージ)
  - *返り値* - this

**data** に対応した部分描画を行う。

### say()
  - **name** - string
  - **l** - number

対局者 **l** (0: 東、1: 南、2: 西、3: 北)の **name** の発声を行う。

### kaiju()
  - **viewpoint** - number

**viewpoint** で指定された視点で開局画面を表示する。
インスタンス変数 **no_player_name** が偽のときは開局画面を表示しない。

### summary()
  - **paipu** - [牌譜](https://github.com/kobalab/majiang-core/wiki/牌譜)

**paipu** にしたがい、対局結果の要約([[summary]])を表示する。

### players()
  - **players** - boolean の配列

ネット対戦の場合に使用するメソッド。
**players** にしたがい、対局者の接続状態を表示する。

## 内部メソッド

### set_audio()
  - **audio** - function
  - *返り値* - this

使用する音声を対局者数分コピーし、同時発声可能なようにインスタンス変数 **_audio** に配置する。
東家の「チー」の場合、``this._audio['chi'][0].play()`` で発声できる。

### hule()
  - **hule** - [メッセージ#和了](https://github.com/kobalab/majiang-core/wiki/メッセージ#和了)

**hule** の内容の和了ダイアログ([[Majiang.UI.HuleDialog]])を表示する。

### pingju()
  - **pingju** - [メッセージ#流局](https://github.com/kobalab/majiang-core/wiki/メッセージ#流局)

**pingju** の内容の流局ダイアログ([[Majiang.UI.HuleDialog]])を表示する。

## 使用例
``` .js
    const pai   = Majiang.UI.pai($('#loaddata'));   // 牌表示関数を生成
    const audio = Majiang.UI.audio($('#loaddata')); // 音声出力関数を生成

    /* AIの対局者を4名生成する */
    let players = [];
    for (let id = 0; id < 4; id++) players[id] = new Majiang.AI();

    /* 生成した対局者で対局エンジンを生成する */
    let game = new Majiang.Game(players);

    /* id="board" のDOMノードに卓情報を表示するよう設定し、
       それを対局エンジンに通知する */
    game.view = new Majiang.UI.Board($(#board), pai, audio, game.model);

    game.kaiju();   // 対局を開始する
```
