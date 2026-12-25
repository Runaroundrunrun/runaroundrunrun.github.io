---
layout: ../../../../layouts/ja/MarkdownPostLayoutJa.astro
title: 古いPCのOSをWindowsからUbuntu(Linux)に変えた話
published: 2026-12-22
modified: 2026-12-25
lang: 'ja'
category: technical
---
もう使っていないPC(TOSHIBA dynabook PORTEGE R930シリーズのもの)を譲ってもらった。  
  
発売されてから少なくとも、13年は経っていそう（2026年現在）。  
歴史あるぅ。

このPCが最後に使われたときは、 Windows 10が入っていたみたいなのだけど、  
最新のWindowsにアップデートすることは無理らしいと知り、いっちょLinuxにしてみるか？と思ってやってみた。  
（ちょうど1年前あたり？Windowsを入れていた古いPCのOSを、Linuxにして使い続けている、という記事を読んだ記憶があり...）

今回はUbuntuを入れることに。  
他にも選択肢はいくつかあるのだろうけれど、
- UIが使いやすそうだったこと
- Web上で実際にUbuntuを入れてみたよー、使っているよー、っていう例が多そうだったこと

が決め手になった。

UbuntuのLTSの最新版はインストール時`26.04`だったのだけど、紆余曲折あって（後述）まだサポート期間中だった`24.04`を入れた。

Ubuntuのインストールは、<a class="icon-new-tab" target="_blank" href="https://ubuntu.com/desktop/docs/en/latest/tutorial/install-ubuntu-desktop/">公式ドキュメント</a> に記載されている手順を参考にやってみた。

## USBメモリの準備

USBメモリからUbuntuをインストールするためには、まずはUSBメモリの準備が必要。  

USBメモリは別のPC (Windows) で準備したのだけど、その時の手順がこちら。
1. Ubuntu 24.04 のISOイメージファイルなるものをダウンロードする。  
サイズが大きいのでまあ時間がかかる...
2. 1.でダウンロードしたISOファイルをUSBメモリに書き込むため、<a class="icon-new-tab" target="_blank" href="https://rufus.ie/ja/">Rufus</a> というソフトウェアをダウンロード。
3. 2.でダウンロードしたファイルを実行。
4. Rufusのウィンドウが出てくるので、「ブートの種類」に、1.でダウンロードしたISOイメージファイルを選択。  
また「パーティション構成」「ターゲットシステム」には以下を指定する。 
- パーティション構成: GPT
- ターゲットシステム: UEFI (CSM無効)
5. 「スタート」を押し、ステータスバーに「準備完了」と表示されたらウィンドウを閉じ、USBメモリを抜く。

## USBメモリから Ubuntu 24.04 をインストール

いよいよ PCに Ubuntuを入れる!  
以下は、「最終的にはこうしたらできたよ」という手順であって、実際には試行錯誤を繰り返していて...

1. Ubuntuを入れたいPCのBIOSメニューを開く。
2. Boot Orderを変更し、1番目を USB Memory Stick にする。
3. USB Legacy Emulationを`Enabled`に変更する。[^1]
4. BIOSメニューを閉じる。（USBメモリから起動される。）このときメーカーロゴと一緒にUbuntuのロゴが出てくるようになり、ちょっと進歩した気がして嬉しくなる。(そか)
5. あとは <a class="icon-new-tab" target="_blank" href="https://ubuntu.com/desktop/docs/en/latest/tutorial/install-ubuntu-desktop/">公式ドキュメント</a> に書いてある手順と同じように進めた。

こうして無事（？）Ubuntu をインストールすることができたのでした。

最終的にこのPCにUbuntuをインストールするために必要な手順はこんな感じだったけど、  
ここにたどり着けるまでだいぶ、AIと二人三脚（？）で試行錯誤を繰り返した。

<details>
<summary>試行錯誤の過程を知りたければどうぞ...</summary>

1. USBからUbuntuをインストールできるように、Rufusをダウンロード。
2. Ubuntu 26.04をダウンロード。めっちゃ時間がかかる。
3. 1.のRufusを使い、2.でダウンロードしたISOファイルをUSBに書き込んでみる。
このときパーティション構成とターゲットシステムには以下を指定。[^2]
- パーティション構成: MBR
- ターゲットシステム: BIOS or UEFI  
4. 3.で書き込んだUSBをUbuntuをインストールしたいPCの方に挿して、USB Boot を試みる。が...
"insert disk ..." というメッセージが出る。
5. USBへの書き込みを再度トライしてみる。今度は以下の組み合わせで。
- パーティション構成: GPT
- ターゲットシステム: UEFI(non CSM)
6. 5.をやったUSBでUSB Boot をリトライ。やっぱり"insert disk..."というメッセージが出て、起動できない。
7. ここでAI &mdash; Leo AI &mdash; に助けを求める。
   - 「Secure Bootを無効にしてみて」と言われて確認する。
      - → すでに無効になっている。
   - 「PCのBIOSがバージョン6.90未満だとうまくいかないケースがあるから、確認して必要に応じて最新化してみて」と言われる。
      - → 対象のPCはバージョンが6.8Hであるのを確認するが、「本当にそこまでやらんといかんの？」と思い、最終手段としてとっておくことに。
   - 「CSM Bootにして一度起動し、UEFI Bootで起動しなおすとうまくいくケースある」と言われる。
      - → やってみるが、うまくいかない。
   - 「USBスティックとの相性が悪いかも。別のUSBスティックで試して」と言われる。  
   8GB以上空きのある、使っていないUSBスティックなんぞないのだが。
8. こんなやりとりを続けている中で、「USB Legacy Emulation」を「Enabled」にしてみて、と言われる。  
   - → USB Legacy Emulationが何たるかをよく把握しないまま、調べるのも面倒になってきていたのもあり、言われるままに「Enabled」に変更する。  
   そうするとUSB Boot時、メーカーロゴを一緒に Ubuntuのマークも出てくるようになった！  
9. Ubuntuのロゴが出てくるようになったはいいものの、ローディング中のまま5分異常が経過。AIに聞くと「時間がかかりすぎ。Boot ModeをCSM bootに変更してやってみろ」と言われる。  
   - → 「それは違う気がする...」と感じつつも、CSM Bootにすると今度はGRUB画面まで進み、「Try or Install Ubuntu」が選べるように。  
10. 「Try or Install Ubuntu」を選ぶと、今度は紫の背景に白い文字で「Ubunto 26.04」と表示され、その下に点が4つ並んでローディングした状態から進まなくなる。  
これもAIさんから「時間かかりすぎ」と言われ、CSM ModeからUEFIモードに戻して起動してみろ、といわれ2回くらい試すがやはり状況は変わらず。  
11. ここでGeminiさんにバトンタッチ。起こっていることと試したことをざっと列挙して助けを求める。すると、以下を提案される。
   - Safe graphics でUbuntuを起動
   - Ubuntuのバージョンを24.04にしてトライする
12. 残念ながら、safe graphicsでUbuntuを起動しても状況は同じ。
13. Ubuntuのバージョンを24.04にしてUSBスティックを書き込み直し、USB Bootで起動すると...無事!インストール画面まで進むことができたのでした！   
このときRufusを使ってUbuntu 24.04をUSBスティックに書き込んだときの構成は、 
   - パーティション構成: GPT
   - ターゲットシステム: UEFI (non CSM)  
そしてDynabook側は、
   - Boot Mode: UEFI(Default)
   - USB Legacy Emulation: Enabled   
であった。

</details>

いやー、長かった...

今回ばっかりはAIがなかったら余裕で2～3週間かかっていたんじゃなかろうか。

## リンク
- Ubuntu Desktop documentation
   - <a class="icon-new-tab" target="_blank" href="https://ubuntu.com/desktop/docs/en/latest/tutorial/install-ubuntu-desktop/">Install Ubuntu Desktop </a> (最終閲覧日: 2026-12-22)
   - <a class="icon-new-tab" target="_blank" href="https://ubuntu.com/desktop/docs/en/latest/how-to/create-a-bootable-usb-stick/#on-windows">Create a bootable USB stick</a> (最終閲覧日: 2026-12-22)

## 関連
- [Ubuntuインストール後、OSが認識されなくなったときにやったこと](/ja/posts/technical/2026-12-25_linux_boot_repair/)

---
[^1]:これに関してはUbuntu 26.04を入れようとしていた時にうまくローディング画面から進まず、AIに相談して提案された設定を適用してそのままにしていたもの。なのでこの設定変更はいらなかった説あり。いつか調べる...つもり。
[^2]:このPCは最初出荷時に入っていたのはおそらくWindows 7 と思われるくらいなので、モダンではないのだろうと思ってこの組み合わせを選んだのだけど...
