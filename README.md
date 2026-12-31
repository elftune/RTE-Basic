# Notice

- This is a personal project. I am not accepting issues or pull requests at this time.
- これは個人開発プロジェクトのため、現時点ではIssueやプルリクエストは受け付けていません。
- 本ソフトウェアを使用したことにより発生した(する)いかなる損害・損失等について、作者は一切の責任を負いませんのでご了承ください。
- BASIC言語自体のソースファイルは配布しておりません。

## Notice2
なにかのソース(ベーマガとか)をコピペしてもまず一発で動くものないと思いますが、テキストだけで動作するものは動く（動かせる）可能性が高いと思います。
その中でも、明らかに注意しないといけない点を以下に示します。

- `CONSOLE 0, 25, 0, 0` は消す。別ウィンドウで実行させる仕様なのでこれは実装していません。
- `FOR I=1 TO 100:NEXT` みたいに時間調整のために入れている部分はほぼ無意味です（速すぎて）。`WAIT 0.01`とかの待ち時間を入れてみてください。
- `ON ERROR` など、例外処理はありません。
 
# RTE-Basic

## 概要
- `RTE-Basic` は昔の8bit PC時代のBASIC環境っぽいプログラミング環境です。簡単なゲームをつくるのに向いていると思います。
- BASICインタープリター方式のため速度はあまり出ませんがご了承ください。
![サンプルのシューティングゲーム](clip_2.png)
- 詳細はダウンロードしたファイル内の各種ファイルをご確認ください。(`README.md`, `RTE-BASIC.md` など)

## ヘルプ
命令、関数、記号、エラーメッセージの説明を、アプリの中で読めます。編集画面の横に出したまま、プログラムを打てます。

- F1: カーソルの位置にある命令のページを開く。変数や数値の上なら、それを使っている命令を調べる。ヘルプの中でもう一度F1を押すと、開いたまま編集画面へ戻り、Escキーで閉じる
- `HELP CIRCLE`、`HELP MOD`、`HELP 円`: 名前を指定して開く。同じ名前のページがなければ、その言葉を含むページを並べる。`HELP` だけなら、前に見ていたページを開く
- メニューの「ヘルプ」からも開ける。プログラムの実行中も使える
- ページの中の「この例をコピー」を押すと、例を編集画面に貼り付けて試せる
- `HELP` は予約語なので、変数名には使えない

原稿は `help/` の `.md` で、そのままでも読めます: [はじめに](help/1-basics.md) / [変数と計算](help/2-expressions.md) / [制御構文](help/3-control.md) / [画面](help/4-screen.md) / [音](help/5-sound.md) / [入力](help/6-input.md) / [データファイル](help/7-savedata.md) / [関数](help/8-functions.md) / [コマンド](help/9-commands.md) / [テクニック](help/a-techniques.md)



## ライセンス
RTE-Basic は [MIT License](LICENSE) で公開しています。`samples/` のプログラム、画像、音も同じです。

Copyright (c) 2026 CUZ/elftune

### サードパーティーのソフトウェア
アプリ本体は、.NET（MIT License、Copyright (c) .NET Foundation and Contributors）とWindowsの機能だけで動き、ほかのライブラリは使っていません。フォント（ＭＳ ゴシックなど）は、Windowsに入っているものを使い、同梱していません。

次のパッケージは、`tests/` の単体テストだけで使います。アプリには含まれません。

| パッケージ | ライセンス |
| --- | --- |
| [xunit](https://github.com/xunit/xunit) 2.9.3 | Apache License 2.0 |
| [xunit.runner.visualstudio](https://github.com/xunit/visualstudio.xunit) 3.1.5 | Apache License 2.0 |
| [Microsoft.NET.Test.Sdk](https://github.com/microsoft/vstest) 17.14.1 | MIT License |
| [coverlet.collector](https://github.com/coverlet-coverage/coverlet) 6.0.4 | MIT License |
