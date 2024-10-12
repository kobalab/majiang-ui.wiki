和了・流局時のダイアログを表示するクラス

## クラスメソッド

### constructor()
  - **root**  - [[DOM]]
  - **pai**   - function
  - **model** - [卓情報](https://github.com/kobalab/majiang-core/wiki/卓情報) (または [Majiang.Board](https://github.com/kobalab/majiang-core/wiki/Majiang.Board))
  - **viewpoint** - number

**root** で指定されたDOMノードに和了・流局情報ダイアログを表示するインスタンスを生成する。
**pai** は [[Majiang.UI.pai]] が生成した牌表示関数、**model** は表示対象の卓情報、**viewpoint** は表示の際の「視点」である。

**root** 配下は以下の構成であることを期待している。
``` .pug
root
  .hule
    .shan.baopai
      .baopai
    .shan.fubaopai
      .fubaopai
    .shoupai
      .bingpai
      .fulou
    .hupai
      .r_hupai
        .name
        .fanshu
      .r_defen
        .defen
    .changbang
    .lizhibang

  .pingju

  .fenpei
    .main
      .feng
      .player
      .defen
      .diff
    .xijia
      .feng
      .player
      .defen
      .diff
    .duimian
      .feng
      .player
      .defen
      .diff
    .shangjia
      .feng
      .player
      .defen
      .diff
```
対局者4人分の表示が必要なものに関しては、``.main``、``.xiajia``、``.duimian``、``.shangjia`` のマークで識別する。
``.main`` にどの対局者を割り当てるかは、**viewpoint** が決定する。

各領域の意味は以下の通り。

- ``.hule``: 和了情報を表示する領域。
- ``.hule .shan``: ドラ・裏ドラ([[Majiang.UI.Shan]])を表示する領域。
- ``.hule .shoupai``: 和了形([[Majiang.UI.Shoupai]])を表示する領域。
- ``.hule .hupai .r_hupai .name``: 和了役を表示する領域。
- ``.hule .hupai .r_hupai .fanshu``: 和了役を表示する領域。
- ``.hule .hupai .r_defen .defen``: 符・翻数・和了打点を表示する領域。
- ``.hule .changbang``: 現在の本場を表示する領域。
- ``.hule .lizhibang``: 取得する供託リーチ棒の本数を表示する領域。


- ``.pingju``: 流局情報を表示する領域。


- ``.fenpei``: 和了・流局に共通するその局の収支を表示する領域。
- ``.fenpei .feng``: 対局者の自風を表示する領域。
- ``.fenpei .player``: 対局者名を表示する領域。
- ``.fenpei .defen``: 対局者の現在の持ち点を表示する領域。
- ``.fenpei .diff``: 対局者のこの和了・流局での収支を表示する領域。

## インスタンスメソッド

### hule()
  - **hule** - [牌譜#和了](https://github.com/kobalab/majiang-core/wiki/牌譜#和了)
  - *返り値* - this

**hule** で指定された和了情報を表示する。
**hule** にない情報はコンストラクタの引数 **model** から取得する。

### pingju()
  - **pingju** - [牌譜#流局](https://github.com/kobalab/majiang-core/wiki/牌譜#流局)
  - *返り値* - this

**pingju** で指定された流局情報を表示する。
**pingju** にない情報はコンストラクタの引数 **model** から取得する。

## 内部メソッド

### fenpei()
  - **fenpei** - number の配列

**fenpei** を元に対局者のこの和了・流局での収支を表示する。

## 使用例
``` .js
    const pai = Majiang.UI.pai($('#loaddata'));     // 牌表示関数を生成

    /* 和了点を計算する */
    const param   = Majiang.Util.hule_param({ baopai: 'z1' });
    const shoupai = Majiang.Shoupai.fromString('m123p123z1,s1-23,z222=');
    const rongpai = 'z1=';
    const hule    = Majiang.Util.hule(shoupai, rongpai, param);

    /* 卓情報を設定する */
    const model = {
        zhuangfeng: 0,
        jushu:      0,
        player:     ['','','',''],
        defen:      [0,0,0,0],
        changbang:  param.jicun.changbang,
        lizhibang:  param.jicun.lizhibang,
        shan: {
            baopai:   param.baopai,
            fubaopai: param.fubaopai
        },
        player_id:  [0,1,2,3],
    };

    /* 和了の牌譜を設定する */
    const paipu = {
        l:          param.menfeng,
        shoupai:    shoupai.zimo(rongpai).toString(),
        baojia:     (param.menfeng + 2) % 4,
        fubaopai:   param.fubaopai,
        fu:         hule.fu,
        fanshu:     hule.fanshu,
        damanguan:  hule.damanguan,
        defen:      hule.defen,
        hupai:      hule.hupai,
        fenpei:     hule.fenpei,
    };

    /* id="#dialog" のDOMノードに和了応報ダイアログを表示する */
    new Majiang.UI.HuleDialog($('#dialog'), pai, model, 0).hule(paipu);
```
