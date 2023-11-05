# ポートリファレンス

### ポートアドレス＝＄E0(8255ポートA）
| ポート端子 | アクティブ | コントロール内容 | 信号名 |
| --- | --- | --- | --- |
| PC7 | - | プログラム頭出し(APSS)の準備(カセット)*1 | *APSS-P |
| PC6 | L | 巻き戻し終了時の自動再生(カセット)*2 | *APLAY |
| PC5 | H | 再生(録音)時の自動巻き戻し(カセット)*3 | *AREW |
| PC4 | L | 表示画面全体のB/Wを反転させる(ディスプレイ) | VID |
| PC3 | L | カセットの動作停止(┐_┌) | *STOP |
| PC2 | - | カセットのPLAY(┐_┌) | *PLAY |
| PC1 | H | カセットのFF(┐_┌) | *FF |
| PC0 | - | カセットのREW(┐_┌) | *REW |

### ポートアドレス＝＄E1(8255ポートB）
| ポート端子 | アクティブ | コントロール内容 | 信号名 |
| --- | --- | --- | --- |
| PB7 | L | カセットPLAY中の「BREAK」キーの検出 | - |
| PB6 | - | カセット読み出しデータ | RDATA |
| PB5 | L | カセットがセットされている状態 | TREADY |
| PB4 | L | 書き込み可能状態(ライトプロテクト用リブ有り)(カセット) | WREADY |
| PB3 | L | テープ動作中信号(カセット) | TAPE END |
| PB2,PB1 | - | - | - |
| PB0 | H | ディスプレイのブランキング期間 | Blank |

### ポートアドレス＝＄E2(8255ポートC）
| ポート端子 | アクティブ | コントロール内容 | 信号名 |
| --- | --- | --- | --- |
| PC7 | - | カセットへの書き込みデータ | WDATA |
| PC6 | L | REC待機(PLAY┐_┌でWRITE状態) | *REC |
| PC5 | H | FF,REW,STOPの各キー入力を禁止 | KINH |
| PC4 | L | EJECT動作(┐_┌) | *OPEN |
| PC3 | L | IPLスタート | *BST |
| PC2 | - | サウンド発生用ソースパルス出力 | SOUND |
| PC1 | H | メモリをノーマル状態とし$0000スタート | NST |
| PC0 | - | (Lに固定) | VGATE |

### ポートアドレス＝＄E3(8255モードコントロール）
#### [intersil 82C55A DATASHEET](https://www.renesas.com/eu/en/www/doc/datasheet/82c55a.pdf)より  
| データbit | アクティブ | コントロール内容 | グループ |
| --- | --- | --- | --- |
| D7 | H | MODE SET FLAG | - |
| D6<br>D5 | 65<br>00<br>01<br>1X | MODE SELECTION<br>MODE 0-Basic Input/Output<br>MODE 1-Strobed Input/Output<br>MODE 2-Bidirectional Bus | A |
| D4 | X | PORT A 1=INPUT/0=OUTPUT | A |
| D3 | X | PORT C(UPPER) 1=INPUT/0=OUTPUT | A |
| D2 | X | MODE SELECTION 0=MODE0/1=MODE1<br>MODE 0-Basic Input/Output<br>MODE 1-Strobed Input/Output | B |
| D1 | X | PORT B 1=INPUT/0=OUTPUT | B |
| D0 | X | PORT C(LOWER) 1=INPUT/0=OUTPUT | B |

### ポートアドレス＝＄E8(PIOポートA）
MZ-80Bで$80としている場合、MZ-2000で$C0に変更すれば動くことが多い。  
| ポート端子 | アクティブ | コントロール内容 | 信号名 |
| --- | --- | --- | --- |
| A7 | H | (キャラクタ$D000~$D7FF、グラフィック$C000~$FFFF)のアドレスをV-RAMに切替える。 | DISP |
| A6 | H | V-RAMキャラクタをアクセスする(L:V-RAMグラフィックをアクセス) | c/*G |
| A5 | H | 画面を80キャラクターモードにする(L:40キャラ) | CH80 |
| A4 | L | キーストローブ信号を全てLにする。 | - |
| A3-A0 |   | キーボードスキャン用ストローブ信号の出力 | - |

### ポートアドレス＝＄EA(PIOポートB）
| ポート端子 | アクティブ | コントロール内容 | 信号名 |
| --- | --- | --- | --- |
| B7-B0 |   | キーボードスキャン用データ入力(負論理) |   |
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 12">
<link id=Main-File rel=Main-File
href="file:///C:\Users\mkoma\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\mkoma\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:windowtext;
	font-size:6.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"ＭＳ Ｐゴシック", monospace;
	mso-font-charset:128;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"ＭＳ Ｐゴシック", monospace;
	mso-font-charset:128;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;
	white-space:normal;}
.xl66
	{text-align:center-across;
	border:.5pt solid windowtext;}
.xl67
	{text-align:center;
	border:.5pt solid windowtext;}
.xl68
	{text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl69
	{text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl70
	{text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl71
	{text-align:center;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl72
	{text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl73
	{text-align:center;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl74
	{text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl75
	{font-weight:700;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl76
	{font-weight:700;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl77
	{text-align:center;
	border:.5pt solid windowtext;
	background:#DBE5F1;
	mso-pattern:black none;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:6.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"ＭＳ Ｐゴシック", monospace;
	mso-font-charset:128;
	mso-char-type:katakana;
	display:none;}
-->
</style>
</head>

<body link=blue vlink=purple>



Eレジスタ     上位4ビット | キー     モード数 | ビットデータの各ビット（負論理） |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   | キー     ストローブ
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
0 |   | 1 |   | 2 |   | 3 |   | 4 |   | 5 |   | 6 |   | 7 |  
0 | 1 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | 0
F9 | F10 | 8 | 9 | 00 | . | + | - | 1
1 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 2
[TAB] | [SPACE] | [CR] | [↑] | [↓] | [←] | [→] | [BREAK] | 3
2 | 3     ～     6 | ／ | ← | A | a | B | b | C | c | D | d | E | e | F | f | G | g | 4
メ | → | チ | └ | コ | ♧ | ソ | ♡ | シ | │ | イィ | ┤ | ハ | ─ | キ | ┼
H | h | I | i | J | j | K | k | L | l | M | m | N | n | O | o | 5
ク | ┃ | ニ | ┝ | マ | ━ | ノ | ╋ | リ | ╂ | モ | ￥ | ミ | ○ | ラ | ┸
3 | P | p | Q | q | R | r | S | s | T | t | U | u | V | v | W | w | 6
セ | ┰ | タ | ┌ | ス | ├ | ト | ┘ | カ | ┴ | ナ | ┥ | ヒ | ♢ | テ | ┐
X | x | Y | y | Z | z | ＾ | ～ | ＼ | ｜ | ？ | ↑ | ． | ＞ | ， | ＜ | 7
サ | ♤ | ン | ┬ | ツッ | ┿ | ヘ |   | ヲ |   | ロ | ↓ | ル | 。 | ネ | π
4 | 2     ～     4 | 0 | ̄ | 1 | ！ | 2 | ” | 3 | ＃ | 4 | ＄ | 5 | ％ | 6 | ＆ | 7 | ’ | 8
ワ |   | ヌ |   | フ |   | アァ |   | ウゥ |   | エェ |   | オォ |   | ヤャ |  
8 | （ | 9 | ） | ： | ＊ | ； | ＋ | － | ＝ | ＠ | ‘ | [ | ｛ |   | 9
ユュ |   | ヨョ |   | ケ |   | レ |   | ホ |   | ゛ |   | ゜ | 「
5 | ］ | ｝ |   | [CLR     HOME] | [INST     DEL] |   |   |   |   | A
ム | 」
特殊キー | [GRPH] | [SFT      LOCK] | [SHIFT] | [カナ] |   |   |   |   | B




</body>

</html>

### ポートアドレス＝＄F4(バックグラウンドの色調）
| ポート$F4への出力データ | 青 | 赤 | 緑 | 色調 |
| --- | --- | --- | --- | --- |
| 00 | × | × | × | 黒 |
| 01 | 〇 | × | × | 青 |
| 02 | × | 〇 | × | 赤 |
| 03 | 〇 | 〇 | × | 紫 |
| 04 | × | × | 〇 | 緑 |
| 05 | 〇 | × | 〇 | 水色 |
| 06 | × | 〇 | 〇 | 黄 |
| 07 | 〇 | 〇 | 〇 | 白 |

### ポートアドレス＝＄F5(プライオリティ、色調）
| ポート$F5への出力データ | プライオリティ | 青 | 赤 | 緑 | 色調 |
| --- | --- | --- | --- | --- | --- |
| 00 | C | × | × | × | 黒 |
| 01 | C | 〇 | × | × | 青 |
| 02 | C | × | 〇 | × | 赤 |
| 03 | C | 〇 | 〇 | × | 紫 |
| 04 | C | × | × | 〇 | 緑 |
| 05 | C | 〇 | × | 〇 | 水色 |
| 06 | C | × | 〇 | 〇 | 黄 |
| 07 | C | 〇 | 〇 | 〇 | 白 |
| 08-0F | G | ↑ | ↑ | ↑ | ↑ |

### ポートアドレス＝＄F6(白黒画面重ね合わせ、RGBのディスプレイ表示選択）
| ポート$F6への出力データ | 重ね合わせ | VRAM(青) | VRAM(赤) | VRAM(緑) |
| --- | --- | --- | --- | --- |
| 00 | 〇 | × | × | × |
| 01 | 〇 | 〇 | × | × |
| 02 | 〇 | × | 〇 | × |
| 03 | 〇 | 〇 | 〇 | × |
| 04 | 〇 | × | × | 〇 |
| 05 | 〇 | 〇 | × | 〇 |
| 06 | 〇 | × | 〇 | 〇 |
| 07 | 〇 | 〇 | 〇 | 〇 |
| 08-0F | × | ↑ | ↑ | ↑ |

### ポートアドレス＝＄F7(グラフィックエリアの切り替え）
| ポート$F7への出力データ | VRAM(青) | VRAM(赤) | VRAM(緑) |
| --- | --- | --- | --- |
| 00 | × | × | × |
| 01 | 〇 | × | × |
| 02 | × | 〇 | × |
| 03 | × | × | 〇 |
〇:V-RAM転送可、×：V-RAM転送不可
