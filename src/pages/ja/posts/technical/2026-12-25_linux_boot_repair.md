---
layout: ../../../../layouts/ja/MarkdownPostLayoutJa.astro
title: Ubuntuインストール後、OSが認識されなくなったときにやったこと
published: 2026-12-25
modified:
lang: 'ja'
category: technical
---
[もらったPCにUbuntuをインストールした](/ja/posts/technical/2026-12-22_linux_installation/)あと、数日間は問題なく動かせていた様子だったのに、ある日突然、Ubuntuが認識されなくなってしまった。

そのときにAIさんに聞いてみたものの、「故障ですね」っていう結論を出され「インストール頑張ったのが水の泡じゃんか！」と思い数週間放置していた...

でも先日復活させることができたので、やったことをここに整理しておく。

## 事象

PCの電源を入れ、起動しようとすると以下のメッセージが表示される。

```
Insert system disk in device.
Press any key when ready...
```

## やったこと

`boot-repair`を実行したら解決した。  
Ubuntuをインストールして数日で故障ってタイミング近すぎない？どうにか復活できるのでは？と思ってリトライしてよかった...

改めてAIさんに渡す情報を調節していくと以下のように提案され、この提案通りに進めていったらうまく起動できるようになった! 嬉しかった...!（そっか）

1. 電源ボタンを押して電源を切ってから、起動しなおす
2. 画面にPCメーカーのロゴが出てきたところでBIOSメニューを開く。[^1]
3. Boot Orderを確認。以下の通りになっていた。
    - 1番目: HDD/SSD
    - 2番目: USB Memory
    - （以降略）
4. Boot Mode を `Legacy (CSM)`にしてみる。
5. BIOSメニューを出る。以下のメッセージが表示されるように。  
```
PXE-E61: Media test failure, check cable 
PXE-M0F: Exiting Intel Boot Agent 
```
6. 1.の操作をして再起動後BIOSメニューに再度入り、Boot Modeを元（ `UEFI` ）に戻す。
7. 1.の操作をして再起動後Bootメニューに入り[^2]、表示内容を確認。  
```
HDD/SSD: Hitachi (型番らしきもの)
LAN1: IPv6
LAN2: IPv4
```
8. BIOSメニューで、Boot Orderの1番目が `USB Memory`になるように変更しておく。
9.  インストールしてあるUbuntuのイメージを入れたUSBを作り、問題の起きているPCに挿して起動する。
10.  （心の声）「Ubuntu をインストールしたときに設定したアカウントでサインインできるようになってるぞ...？」とりあえずサインイン。
11. ターミナルを開き、以下のコマンドを入力する。  
```sh
sudo apt install boot-repair
```  
すると、以下のメッセージが出る。  
```
unable to locate package boot-repair 
```
12. 以下のコマンドをそれぞれ実行して、 `boot-repair` パッケージをインストールする。  
```sh
sudo add-apt-repository ppa:yannubuntu/boot-repair
sudo apt update
sudo apt install boot-repair
boot-repair
```
13. `Recommended repair`的なものを選択して実行する。
14. USBメモリを外して再起動。

これで起動できるようになった！

## リンク

`boot-repair`が何か分からなかったときに読んだ記事。
- 佐川 直弘, <a class="icon-new-tab" target="_blank" href="https://www.digibeatrix.com/ubuntu/troubleshooting/fix-grub-boot-repair-ubuntu/ ">Ubuntuが起動しない時のBoot Repair修復方法【GRUB対応】 </a> Harnessing the Power of Open Source with Ubuntu  (最終閲覧日: 2026-12-24)

## 関連
- [古いPCのOSをWindowsからUbuntu(Linux)に変えた話](/ja/posts/technical/2026-12-22_linux_installation/)

---
[^1]: 使っているPCでは`F2`キーを連打して入った。
[^2]: 今度は`F12`キーを連打。
