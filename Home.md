# エミュレータのありか
[EmuZ-2000 TF-Edition](http://fukui.s17.xrea.com/retro/index.html)：状態ファイルで運用出来て便利ですが、開発終了したそうです。その割にチョコチョコバージョンアップしているような？  
[EmuZ-2200](http://takeda-toshiya.my.coocan.jp/common/index.html)：2画面対応や16ビットボード対応しています。「Download」で検索すると見つかります。  
・[セットアップ方法](https://github.com/mkomakonkon/MZ-2000/wiki/SETUP_EmuZ-2200)  
・[EmuZ‐2200 Debugger Command Reference Rev.0.1](https://github.com/mkomakonkon/MZ-2000/wiki/EmuZ%E2%80%902200-Debugger-Command-Reference-Rev.0.1)  
・[武田氏エミュレータデバッガコマンド(Takkyさん版)](http://mio.servequake.com/~takky/emuz2000/debugger.txt)

# MZ関連でお世話になっているリンク
Terraさんのブログ（Windows実験室）<http://winwin0424terra.seesaa.net/>  
[なんでもアップローダー](https://u1.getuploader.com/madcatz/)過去のうｐ  
[Terraさんのdropbox](https://www.dropbox.com/sh/b991afo3i3ow846/AACN5nYon9C9nWjX_u9nmpxZa?dl=0):MZ-2000  
[Terraさんのdropbox](https://www.dropbox.com/sh/k9u13u6u8ar9xs2/AAAFh_ZZx9ZAUEVRHEBV2v7oa?dl=0):MZ-2500  
[Micky Newさんのdropbox](https://www.dropbox.com/sh/ee1tc7lhp72vzi3/AADGrTjejPDrMRalltlHoPwaa?dl=0):MZ-2000   
[https://archive.org/](https://archive.org/)ここに無い物の情報があればyoutubeの書き込みとかで教えて欲しいです。
[http://www.idealine.info/sharpmz/](http://www.idealine.info/sharpmz/)エミュの設定とかに必要なものが落ちています。  
[https://original.sharpmz.org/](https://original.sharpmz.org/)上のミラーサイト？（昔は別のサイトだった気が…）  
[http://www.sharpmz.no/](https://web.archive.org/web/20190905115607/http://www.sharpmz.no/)閉鎖されたサイト？のアーカイブ<br>
kran_kranさんのページ(アルゴの記憶)<https://daimonsoft.info/argo/index.html><br>
EmuZ-2200分家<https://github.com/kuran-kuran/CommonSourceCodeProject/releases><br>
yanatakaさんのサイト<br>
<https://github.com/yanataka60/MZ-2000_SD><br>
<https://github.com/yanataka60/EMM_for_MZ-2000><br>
<https://github.com/yanataka60/MZ-2000_SD-NiseRamFile-><br>
<https://github.com/yanataka60/RetroPcFiler><br>
<br>
[AILZ80ASM](https://github.com/AILight/AILZ80ASM)MZ-2000上でのEDAS環境からこのアセンブラに移行して開発効率が激的に上がりました！！<br>

# 開発用リファレンス
wikiにあったら便利だと思うことを気が付いたら追記予定。  
[ポートリファレンス](https://github.com/mkomakonkon/MZ-2000/wiki/MZ-2000_port)  
[DLISPLAY関連](https://github.com/mkomakonkon/MZ-2000/wiki/DISPLAY)  
[MZ-1Z001関連](https://github.com/mkomakonkon/MZ-2000/wiki/MZ-1Z001)  
[CMU-800](https://github.com/mkomakonkon/MZ-2000/wiki/CMU%E2%80%90800)  
[Z80命令説明書](http://userweb.alles.or.jp/chunichidenko/nd3setumeisyo/nd3_z80meirei.pdf)  
[8ビット CPU Z80命令セット](http://www.yamamo10.jp/yamamoto/comp/Z80/instructions/index.php)  
[Z80アセンブラの小技](http://ticalc.fc2web.com/dev/z80_trick.html#bitrev)  
POKE$952,0：オートリピート  
POKE$952,$A6：オートリピート解除  
[WeAct RP2350BCoreBoard](https://github.com/WeActStudio/WeActStudio.RP2350BCoreBoard/tree/main)  

## wav→mzt  
[■MZ-2000用テープ読み取りツールGUI版](http://www7a.biglobe.ne.jp/~tsuneoka/MZ/index.html)  
[■Wav2bin](http://www2s.biglobe.ne.jp/~kachan/w2b/)  
0004h スタートアドレス  
0080h～スタートアドレス先頭データ  
## mzt→wav  
[■Bin2wav](http://www2s.biglobe.ne.jp/~kachan/b2w/)  
## mze  
1000h～に0000h～のデータがある  
