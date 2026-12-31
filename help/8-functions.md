# 関数

## LEFT$ / RIGHT$ / MID$
<!-- 別名: 切り出し, 部分文字列 -->
文字列の一部を取り出します。

```
LEFT$(文字列,文字数)
RIGHT$(文字列,文字数)
MID$(文字列,位置[,文字数])
```

```basic
PRINT LEFT$("ABCDE",2)    ' → AB
PRINT RIGHT$("ABCDE",2)   ' → DE
PRINT MID$("ABCDE",2,3)   ' → BCD
PRINT MID$("ABCDE",4)     ' → DE
```

- `LEFT$` は左から、`RIGHT$` は右から、`MID$` は途中から取り出す
- `MID$` の位置は1から数える。文字数を省略すると、最後まで取り出す
- 全角も1文字と数える。文字列より長く指定すると、ある分だけになる

## INSTR
<!-- 別名: 文字列を探す, 文字列の検索 -->
文字列の中で、別の文字列が最初に出てくる位置を返します。なければ0です。

```
INSTR([始める位置,]探される文字列,探す文字列)
```

```basic
PRINT INSTR("ABCABC","BC")     ' → 2
PRINT INSTR(3,"ABCABC","BC")   ' → 5
PRINT INSTR("ABC","X")         ' → 0
```

- 位置は1から数える。全角も1文字と数える
- 大文字と小文字は区別する
- `IF INSTR(A$,"X") THEN` のように、含まれているかを調べるのにも使える

## STRING$ / SPACE$
<!-- 別名: 繰り返した文字列 -->
`STRING$` は同じ文字を、`SPACE$` は空白を並べた文字列を作ります。

```
STRING$(個数,文字列 または 文字コード)
SPACE$(個数)
```

```basic
PRINT STRING$(5,"=")           ' → =====
PRINT STRING$(3,65)            ' → AAA
PRINT "["+SPACE$(3)+"]"        ' → [   ]
```

- 文字列を渡すと、最初の1文字だけを使う。空の `""` は `Illegal function call`
- 個数は0から32767まで

## LEN
<!-- 別名: 文字列の長さ -->
文字列の文字数を返します。

```
LEN(文字列)
```

```basic
PRINT LEN("ABC")      ' → 3
PRINT LEN("あいう")   ' → 3
```

画面での幅は、半角が1桁、全角が2桁なので、文字数とは違います。

## CHR$ / ASC
<!-- 別名: 文字コード -->
`CHR$` は文字コードから文字、`ASC` は文字列の最初の文字から文字コードを求めます。

```
CHR$(文字コード)
ASC(文字列)
```

```basic
PRINT CHR$(65)     ' → A
PRINT ASC("A")     ' → 65
PRINT CHR$(ASC("A")+2)   ' → C
```

- 文字コードはUnicode。英字と数字は、昔のBASICと同じ
- `ASC("")` は `Illegal function call` になる

| よく使うコード | 文字 |
| --- | --- |
| `CHR$(13)` | Enter |
| `CHR$(27)` | Esc |
| `CHR$(28)` ～ `CHR$(31)` | 右、左、上、下の矢印キー |
| `CHR$(34)` | `"` |

## STR$ / VAL
<!-- 別名: 数値と文字列の変換 -->
`STR$` は数値を文字列に、`VAL` は文字列を数値に変えます。

```
STR$(数値)
VAL(文字列)
```

```basic
PRINT "SCORE"+STR$(100)        ' → SCORE 100
PRINT RIGHT$("0000"+MID$(STR$(75),2),5)   ' → 00075
PRINT VAL("12.5")+1            ' → 13.5
PRINT VAL("ABC")               ' → 0
```

- `STR$` は、正の数なら前に空白が1つ付く。`MID$(STR$(X),2)` で取り除ける
- `VAL` は、先頭から数として読める所まで読む。読めなければ0

## HEX$ / OCT$
<!-- 別名: 16進数の文字列, 8進数 -->
数値を、16進数か8進数の文字列に変えます。

```
HEX$(数値)
OCT$(数値)
```

```basic
PRINT HEX$(255)    ' → FF
PRINT OCT$(8)      ' → 10
PRINT VAL("&HFF")  ' → 255
```

小数は四捨五入します。

## UBOUND
<!-- 別名: 配列の大きさ, 要素数 -->
配列の、添字の最大値を返します。

```
UBOUND(配列()[,何番目の添字か])
```

```basic
10 DIM A(20),MAP(19,9)
20 PRINT UBOUND(A())
30 PRINT UBOUND(MAP(),1);UBOUND(MAP(),2)
40 FOR I=0 TO UBOUND(A()):A(I)=I:NEXT
```

- 添字は0からなので、要素の数は `UBOUND(A())+1`
- `UBOUND(A)` とも書ける
- [DIM](3-control.md#dim) もせず、まだ使ってもいない配列は `Subscript out of range`
- [LOADTEXTUTF8](7-savedata.md#loadtextutf8) で読んだ行数は、配列の大きさとは違うことがある。3つ目に書いた変数で調べる

## RND
<!-- 別名: 乱数, ランダム -->
0以上1未満の乱数を返します。

```
RND(1)
```

```basic
10 FOR I=1 TO 5
20 PRINT INT(RND(1)*6)+1;
30 NEXT I
```

- 1～Nの整数は `INT(RND(1)*N)+1`、AからBまでの整数は `INT(RND(1)*(B-A+1))+A`
- `RND` や `RND()` とも書ける。`RND(0)` は、直前と同じ値を返す
- `RND(-5)` のような負の数は、[RANDOMIZE](#randomize) と同じく、乱数の並びを決める

## RANDOMIZE
<!-- 別名: 乱数の種 -->
[RND](#rnd) の並びを決め直します。

```
RANDOMIZE [値]
```

```basic
10 RANDOMIZE 7:PRINT RND(1)
20 RANDOMIZE 7:PRINT RND(1)
```

- 同じ値なら、いつも同じ並びになる。マップを毎回同じ形に作りたいときに使う
- 値を省略すると、実行するたびに違う並びになる。使わなくても、アプリを起動するたびに変わる

## TIME
<!-- 別名: 経過時間 -->
今日の午前0時からの秒数を、小数も含めて返します。

```
TIME
```

```basic
10 T=TIME
20 WAIT 0.5
30 PRINT "経過した秒数";ROUND(TIME-T,1)
```

午前0時に0へ戻ります。表示するための時刻は、[TIME$](#time--date) で求めます。

## TIME$ / DATE$
<!-- 別名: 時刻, 日付, 時計 -->
今の時刻と、今日の日付を、文字列で返します。

```
TIME$
DATE$
```

```basic
10 PRINT DATE$;" ";TIME$
20 PRINT "今年は";VAL(LEFT$(DATE$,4));"年"
30 H=VAL(LEFT$(TIME$,2))
40 IF H<12 THEN PRINT "午前" ELSE PRINT "午後"
```

- `TIME$` は `14:05:09` の形で、時は00から23
- `DATE$` は `2026/12/31` の形。年は4桁で、月と日も必ず2桁なので、文字列のまま比べても順番が正しい
- 値を入れて、パソコンの時計を合わせることはできない
- 経った時間を測るには、[TIME](#time) を使う

## INT
<!-- 別名: 切り捨て, 整数 -->
小数点以下を切り捨てて、その数を超えない最も大きい整数を返します。

```
INT(数値)
```

```basic
PRINT INT(3.7)    ' → 3
PRINT INT(-3.2)   ' → -4
```

負の数では、0から遠いほうになります。四捨五入は [ROUND](#round) です。

## FIX
<!-- 別名: 整数部分 -->
小数点以下を取り除きます。

```
FIX(数値)
```

```basic
PRINT FIX(3.7)     ' → 3
PRINT FIX(-3.7)    ' → -3
PRINT INT(-3.7)    ' → -4
```

[INT](#int) との違いは、負の数だけです。`FIX` は0に近いほう、`INT` は小さいほうの整数になります。

## ROUND
<!-- 別名: 四捨五入 -->
四捨五入します。

```
ROUND(数値[,桁数])
```

```basic
PRINT ROUND(2.5)         ' → 3
PRINT ROUND(3.14159,2)   ' → 3.14
PRINT ROUND(1250,-2)     ' → 1300
PRINT ROUND(-2.5)        ' → -3
```

- 桁数は、小数点以下に残す数。省略すると整数になる。-2なら100単位になる
- 桁数は-15～15

## ABS / SGN
<!-- 別名: 絶対値, 符号 -->
`ABS` は符号を取った大きさ、`SGN` は符号を返します。

```
ABS(数値)
SGN(数値)
```

```basic
PRINT ABS(-5)     ' → 5
PRINT SGN(-5)     ' → -1
PRINT SGN(0)      ' → 0
PRINT SGN(5)      ' → 1
```

敵を自機のほうへ1ドットずつ動かすなら、`EX=EX+SGN(X-EX)` と書けます。

## MIN / MAX
<!-- 別名: 最小, 最大, 範囲に収める -->
2つの数の、小さいほうと大きいほうを返します。

```
MIN(A,B)
MAX(A,B)
```

```basic
PRINT MIN(3,8)              ' → 3
PRINT MAX(3,8)              ' → 8
PRINT MAX(0,MIN(600,700))   ' → 600
```

`X=MAX(0,MIN(600,X))` とすると、Xを0～600に収められます。

## SQR
<!-- 別名: 平方根, ルート, 距離 -->
平方根を返します。

```
SQR(数値)
```

```basic
PRINT SQR(16)         ' → 4
PRINT SQR(3^2+4^2)    ' → 5
```

- 2点間の距離は `SQR((X2-X1)^2+(Y2-Y1)^2)`。当たり判定に使える
- 負の数は `Illegal function call`

## SIN / COS / TAN
<!-- 別名: 三角関数, サイン, コサイン, 角度 -->
三角関数です。角度はラジアンで指定します。

```
SIN(角度)
COS(角度)
TAN(角度)
```

```basic
10 FOR A=0 TO 359 STEP 10
20 R=A*PI/180
30 LINE (320,200)-(320+COS(R)*150,200+SIN(R)*150),INT(A/60)+1
40 NEXT A
```

- 度をラジアンに直すには、`*PI/180` を掛ける。[PI](#pi)
- `X+COS(R)*長さ`、`Y+SIN(R)*長さ` で、Rの向きに進んだ位置になる。画面はYが下向きなので、角度は時計回りになる

## ATN / ATN2
<!-- 別名: アークタンジェント, 向き, 狙う -->
`ATN` はタンジェントから、`ATN2` はYとXから、角度を求めます。結果はラジアンです。

```
ATN(数値)
ATN2(Y,X)
```

```basic
10 X=500:Y=300:EX=100:EY=50
20 R=ATN2(Y-EY,X-EX)
30 FOR I=0 TO 40
40 PSET (EX+COS(R)*I*10,EY+SIN(R)*I*10),6
50 NEXT I
```

- 敵(EX,EY)から自機(X,Y)への向きは、`ATN2(Y-EY,X-EX)`。Yが先になる
- `ATN2` の値は-PIより大きく、PI以下。どの向きでも使える
- `ATN` の値は-PI/2～PI/2なので、左向きとの区別が付かない

## PI
<!-- 別名: 円周率, ラジアン -->
円周率を返します。

```
PI
```

```basic
PRINT ROUND(PI,5)         ' → 3.14159
PRINT ROUND(180*PI/180-PI)    ' → 0
```

`SIN(PI)` は、ちょうど0にはならず、ごく小さい値になります。0かどうかは `ABS(X)<0.0001` のように調べてください。

## LOG / LOG2 / LOG10
<!-- 別名: 対数 -->
対数を返します。底は順に、e(自然対数)、2、10です。

```
LOG(数値)
LOG2(数値)
LOG10(数値)
```

```basic
PRINT LOG2(8)       ' → 3
PRINT LOG10(1000)   ' → 3
PRINT LOG(1)        ' → 0
```

0以下の数は `Illegal function call` になります。

## EXP
<!-- 別名: 指数 -->
自然対数の底eの、X乗を返します。

```
EXP(X)
```

```basic
PRINT EXP(0)             ' → 1
PRINT ROUND(EXP(1),5)    ' → 2.71828
```

大きすぎると `Overflow` になります。
