表示用ユーテリティ関数

## fadeIn / fadeOut

指定した要素を表示/非表示、フェードイン/フェードアウトする。

以下のCSSが指定されていることを前提とする。
```css
.hide {
    display: none !important;
}
.fadeout {
    opacity: 0 !important;
}
```
フェードインの速度、表示に使用する関数は、対象となる要素のCSSで以下のように指定する。
```css
transition: opacity 0.4s ease-in-out;
```

### show
  - **node** - [[DOM]]
  - *返り値* - node

**node** で指定したDOMノードを表示する。

### hide
  - **node** - [[DOM]]
  - *返り値* - node

**node** で指定したDOMノードを非表示にする。

### fadeIn
  - **node** - [[DOM]]
  - *返り値* - node

**node** で指定したDOMノードをフェードインする。

### fadeOut
  - **node** - [[DOM]]
  - *返り値* - node

**node** で指定したDOMノードをフェードアウトする。

## scale

### scale
  - **board** - [[DOM]]
  - **space** - [[DOM]]

**board** で指定された要素の高さが画面の高さを超えていた場合、画面の高さと一致するようサイズを調整する。
**space** には **board** の上部に配置する「余白」を指定する。

画面の高さは body 要素の高さから得るため、以下のようなCSSで画面の高さと一致させる必要がある。
```css
@media screen and (max-height: 450px) {
    body {
        margin: 0;
        height: 100dvh;
    }
}
```
## selector

### setSelector
  - **list** - [[DOM]]
  - **namespace** - string
  - **param** - object

**list** で指定した要素リスト(jQueryオブジェクト)に **namespace** で指定したネームスペースで選択UIを追加する。
**params** には以下のオプションを指定できる。

  - **confirm**<br>
    「確定」の動作に使用するキーのキー名。
    デフォルト値は ``Enter``。
  - **prev**<br>
    「前を選択」の動作に使用するキーのキー名。
    デフォルト値は ``ArrowLeft``。
  - **next**<br>
    「次を選択」の動作に使用するキーのキー名。
    デフォルト値は ``ArrowRight``。
  - **tabindex**<br>
    要素の tabindex 属性に設定する値。
    タブ移動の対象外としたい場合は ``-1`` を指定する。
    デフォルト値は ``0``。
  - **focus**<br>
    最初に選択状態にする要素のインデックス。
    負の値を指定すると末尾からのインデックスとして解釈する。
    初期状態で選択なしとする場合は ``null`` を指定する。
    デフォルト値は ``0``。
  - **touch**
    真の場合、タッチを選択と解釈する。
    偽の場合はタッチで即確定する。
    デフォルト値は ``true``。

**confirm**、**prev** / **next** に ``null`` を指定すると、それぞれのキー操作が無効になる。

### clearSelector
  - **namespace** - string

**namespace** で指定されたネームスペースを持つ選択UIを解除する。

## flipInput

### flipInput
  - **flip** - [[DOM]]

2つの子要素 A、B を持つDOMノード **flip** に A、B が反転するようなUIを追加する。
**flip** は属性 tabindex をもつ要素で、通常は A を表示している。
フォーカスされたときに B に表示を切り替えフォーカス(および tabindex)も B に移す。
B がフォーカスを失うと A を表示した状態に戻る。
