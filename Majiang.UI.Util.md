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
