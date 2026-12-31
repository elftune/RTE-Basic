# データファイル

## SAVEDATA
<!-- 別名: セーブ, ハイスコア -->
変数の値を、ファイルに保存します。ゲームの続きや、ハイスコアに使います。

```
SAVEDATA "ファイル名",変数[,変数…]
```

```basic
10 DIM MAP(9,9)
20 HI=0:N$="ななし"
30 IF EXISTSDATA("SAVE1") THEN LOADDATA "SAVE1",HI,N$,MAP()
40 HI=HI+100
50 SAVEDATA "SAVE1",HI,N$,MAP()
60 PRINT N$;HI
```

- 配列は `MAP()` と書くと、全体を保存する。`MAP(3)` のように、要素を1つだけ指定することはできない
- 前の内容は残らず、指定した変数だけのファイルになる
- ファイルはプログラムと同じフォルダーに作る。[プロジェクトフォルダー](9-commands.md#load)の外には作れない。名前には、自動で `.json` が付く
- プログラムを保存する命令は [SAVE](9-commands.md#save)

## LOADDATA
<!-- 別名: ロード -->
[SAVEDATA](#savedata) で保存した値を、変数に読み戻します。

```
LOADDATA "ファイル名",変数[,変数…]
```

```basic
10 SAVEDATA "TEST",A
20 LOADDATA "TEST",A
30 PRINT "読めました"
```

- 変数は名前で探すので、順番は違ってもよい
- ファイルにない変数は、今の値のまま変わらない。後から変数を増やしても、古いファイルを読める
- 配列は、読む前に [DIM](3-control.md#dim) しておく
- ファイルがなければ `File not found`。先に [EXISTSDATA](#existsdata) で調べる

## EXISTSDATA
セーブデータのファイルがあれば-1、なければ0を返します。

```
EXISTSDATA("ファイル名")
```

```basic
10 IF EXISTSDATA("NONE") THEN PRINT "つづきから" ELSE PRINT "はじめから"
```

調べられるのは、[SAVEDATA](#savedata) で作るファイルだけです。

## LOADTEXTUTF8
<!-- 別名: テキストファイル, テキストを読む, UTF-8, Shift_JIS -->
テキストファイルを読み込み、1行ずつ、文字列の配列に入れます。

```
LOADTEXTUTF8 "ファイル名",配列$()[,行数を入れる変数]
```

```basic
10 LOADTEXTUTF8 "STORY.TXT",L$(),N
20 PRINT N;"行"
30 FOR I=0 TO N-1
40 PRINT L$(I)
50 NEXT
```

- 1行目は `L$(0)` に入る。`N` は読んだ行数で、最後の行は `L$(N-1)`
- 配列は、ファイルのほうが大きければ自動で広がる。先に [DIM](3-control.md#dim) しなくてもよい
- 配列のほうが大きければ、大きさはそのままで、残りの要素は `""` になる。[UBOUND](8-functions.md#ubound) で分かるのは配列の大きさなので、読んだ行数は `N` で調べる
- 使えるのは、添字が1つの文字列の配列だけ
- UTF-8のほか、Shift_JISとUTF-16も、自動で見分けて読む
- 空の行も1行と数える。最後の行の後の改行は数えない。空のファイルなら、`N` は0
- タブは `CHR$(9)` のまま入る
- ファイルは、プログラムと同じフォルダーに置く。名前には `.TXT` なども書く。[プロジェクトフォルダー](9-commands.md#load)の外は読めない
- 64MBまで。画像など、テキストではないファイルは `Bad file format`
- エラーのときは、配列も `N` も変わらない
- 書き込むのは [SAVETEXTUTF8](#savetextutf8)

## SAVETEXTUTF8
<!-- 別名: テキストを書く, テキストファイルの保存 -->
文字列の配列を、1行ずつ、UTF-8のテキストファイルに書き込みます。

```
SAVETEXTUTF8 "ファイル名",配列$()[,行数]
```

```basic
10 DIM L$(10)
20 L$(0)="1行目":L$(1)="2行目"
30 SAVETEXTUTF8 "MEMO.TXT",L$(),2
40 LOADTEXTUTF8 "MEMO.TXT",M$(),N
50 PRINT N;M$(0);M$(1)
```

- `L$(0)` から、指定した行数だけ書く。行数を省略すると、使っていない要素も空の行として、配列の全部を書く
- 行数が、配列の要素の数より多ければ `Subscript out of range`
- 前の内容は残らない。後ろに書き足すには、[LOADTEXTUTF8](#loadtextutf8) で読み、配列に足してから書く
- 文字コードは、いつもBOMなしのUTF-8。Shift_JISのファイルを読んで同じ名前で書くと、UTF-8に変わる
- 改行はCRLFで、最後の行の後にも付ける。要素の中に `CHR$(10)` などがあれば、そこでも行が分かれる
- ファイルは、プログラムと同じフォルダーに作る。名前には `.TXT` なども書く。[プロジェクトフォルダー](9-commands.md#load)の外には作れない
- 誤って消さないように、プログラムのファイル(`.rtebas` と、今開いているファイル)には書けず、`Bad file name` になる
