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
