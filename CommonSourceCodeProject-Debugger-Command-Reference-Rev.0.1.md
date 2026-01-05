CommonSourceCodeProject Debugger Command Reference
（based on src/debugger.cpp）
このドキュメントは CommonSourceCodeProject に含まれるデバッガコンソールのコマンド一覧と具体的な使用例をまとめたものです。

📘 目次
- メモリ操作
- I/O ポート操作
- レジスタ操作
- 逆アセンブル
- 検索
- シンボル管理
- ブレークポイント
- 実行制御
- ファイル入出力
- VM/デバイス制御
- その他

メモリ操作
D [start] [end]
メモリダンプ（16バイト × 8 行）
例
D 1000 10FF


DI [start] [end]
ビット反転してダンプ（デバッグ用）

E <addr> <byte...>
メモリへバイト列を書き込み
例
E 2000 12 34 56 78


EB（同義）
バイト書き込み
EW <addr> <word...>
16bit ワード書き込み
ED <addr> <dword...>
32bit 書き込み
EA <addr> "<ascii>"
ASCII 文字列を書き込み
例
EA 3000 "HELLO"



I/O ポート操作
I <port>
8bit 入力
IB <port>
同上
IW <port>
16bit 入力
ID <port>
32bit 入力

O <port> <value>
8bit 出力
OB <port> <value>
同上
OW <port> <value>
16bit 出力
OD <port> <value>
32bit 出力

レジスタ操作
R
レジスタ一覧表示
R <reg> <value>
レジスタ書き換え
例
R PC 4000



逆アセンブル
U [start] [end]
逆アセンブル表示
例
U 4000 40FF


UT [steps]
CPU トレースログを逆アセンブル表示
デフォルト 128 ステップ

検索
S <start> <end> <byte...>
メモリ内のバイト列検索
例
S 0000 FFFF 12 34 56



シンボル管理
N <filename>
ロード/セーブ対象ファイル名を設定
L [start] [end]
- .sym → シンボル読み込み
- .hex → Intel HEX 読み込み
- その他 → バイナリ読み込み
W <start> <end>
バイナリまたは Intel HEX 形式で書き出し
SC
シンボル全削除
SL
シンボル一覧表示

ブレークポイント
実行アドレス系
BP <addr>
実行ブレークポイント
CP <addr>
チェックポイント（break しない）

メモリアクセス系
RBP <addr>
メモリ Read ブレーク
WBP <addr>
メモリ Write ブレーク
RCP / WCP <addr>
チェックポイント版

I/O アクセス系
IBP <port> [mask]
I/O Read ブレーク
OBP <port> [mask]
I/O Write ブレーク
ICP / OCP <port> [mask]
チェックポイント版

ブレークポイント管理
BC / RBC / WBC / IBC / OBC {*,index...}
ブレークポイント削除
BD / RBD / WBD / IBD / OBD {*,index...}
ブレークポイント無効化
BE / RBE / WBE / IBE / OBE {*,index...}
ブレークポイント有効化
BL / RBL / WBL
ブレークポイント一覧
IBL / OBL
I/O ブレークポイント一覧

実行制御
G
実行再開（ESC で停止）
G <addr>
指定アドレスで停止（ブレークポイント無視）
P
ステップオーバー（次の命令まで）
T [count]
ステップイン（デフォルト 1）

ファイル入出力
> <filename>
ログ出力開始
< <filename>
コマンドファイル読み込み

VM/デバイス制御
! reset [all|cpu|target]
リセット
! key <code> [msec]
キー押下をエミュレート
! device
デバッガ対応デバイス一覧
! device <id>
ターゲットデバイス切替
! cpu
デバッガ対応 CPU 一覧
! cpu <id>
CPU 切替

その他
!! <text>
コメント（何もしない）
?
ヘルプ表示


