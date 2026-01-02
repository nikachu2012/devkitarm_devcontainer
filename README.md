# DevkitARM DevContainer

DevkitARMのDevContainerです。

GBAのアプリケーション開発などに使用できます。

## 使用方法

Dockerがインストールされている必要があります。

1. このリポジトリをクローン
2. フォルダをVisual Studio Codeで起動
3. 「リモートウィンドウを開きます」、「コンテナーで再度開く」を選択

![image](image.png)

## サンプルソースのビルド方法

コンテナーで開いている状態で

```
$ cd helloworld
$ make
```

`helloworld.gba`ができます。

## サンプルソースの元

`helloworld/`以下のプログラムは、https://github.com/devkitPro/gba-examples の物です。
