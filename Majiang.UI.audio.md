音声出力関数を生成する関数

### audio()
  - **loaddata** - [[DOM]]
  - *返り値* - function
    - **name** - string
    - *返り値* - \<audio>

**loaddata** 配下から ``audio`` 要素を検索する。
対象の audio 要素は以下の属性を必須とする。
  - **data-name** - string

また、以下の属性が存在してもよい。
  - **volume** - number

**volume** は音量を調整するために使用する 0 〜 1 の間の実数である。

生成された関数は **name** をキーに **data-name** を検索し、一致した audio 要素をコピーして返す。

電脳麻将では以下の音声の存在を期待している。

| 名称  | 意味
|:------|:-----------------------------
| dapai | 打牌音
| chi   |「チー」の発声
| peng  |「ポン」の発声
| gang  |「カン」の発声
| rong  |「ロン」の発声
| zimon |「ツモ」の発声
| lizhi |「リーチ」の発声
| gong  | 役満和了時に鳴らす音(ドラの音)
| beep  | 秒読みの際に鳴らす警告音

## 使用例
``` .js
    const audio = Majiang.UI.audio($('#loaddata'));
                            // id="loaddata" のDOMノード配下から音声を検索する
    audio('chi').play();    // 「チー」と発声する
```
