牌表示関数を生成する関数

### pai()
  - **loaddata** - [[DOM]]
  - *返り値* - function
    - **p** - [牌](https://github.com/kobalab/majiang-core/wiki/%E7%89%8C)
    - *返り値* - [[DOM]]

**loaddata** で指定されたDOMノードから牌の雛形を収集し、それを返す関数を生成する。

**loaddata** 配下から ``.pai`` にマッチするDOMノードを検索し、牌の雛形とする。
DOMノードは以下の属性を必須とする。
 - **data-pai** - [牌](https://github.com/kobalab/majiang-core/wiki/%E7%89%8C)

返り値の関数は **p** をキーに検索し、一致した雛形をコピーして返す。

## 使用例
```.js
    const pai = Majiang.UI.pai($('#loaddata'));
                            // id="loaddata" のDOMノード配下から雛形を検索する。
    $('#pai').append(pai('p1'));    // id="pai" のDOMノードに一筒を表示する。
```
