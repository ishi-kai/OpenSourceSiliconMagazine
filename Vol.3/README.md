# [Open Source Silicon Magazine Vol.3](/Vol.3/)のサポートサイトです
セガの至高のゲーム機・セガサターンの頭脳であるCPU：SHマイコンの最初期の開発チームのメンバーでありSHマイコン用パイプライン・シミュレーター「shsim（通称Sherry）」の開発者である山崎尊永氏（ペンネーム：圓山宗智）により、その知識を後進に継承するために作った学習用完全チューリング・マシンCPU：bfCPUを実チップとしての設計・製造するための解説本です。  
これまでの書籍のように、FPGAやブレッドボード上にディスクリート部品で組むのではなく、実際の半導体ICチップとして製造するための設計の基本から製造方法までを一冊にまとめました！あたなも、自分だけの本物の半導体CPUを作ってみませんか？？？  
さらに、本書購入特典として、SHマイコンの開発リーダーである河崎俊平氏と本書の執筆者である山崎尊永氏（ペンネーム：圓山宗智）の特別対談動画の限定公開URLをつけていますので、ぜひ、当時のストールマンやセガとの裏話やSHマイコンの進化の行きつく先を目撃してください！  

SHマイコンの開発秘話については「[SuperH開発ストーリー](https://sh.swhwc.com/superh/)」も併せてご一読ください。  


## ロジック/デジタル回路の半導体設計を学ぶ必要はあるのか？
ロジック/デジタル回路の半導体設計は、もうFPGAでやればよい、参入領域の無い技術だと思っていないでしょうか？実は、新しいパラダイムシフトが起きるかもしれません。それは、Cerebras Systems社のWSE（Wafer Scale Engine）です。一言で言えば「シリコンウエハ（丸ごと1枚）を小さく切り分けず、そのまま巨大な1枚の超巨大チップとして動かす」という画期的なプロセッサです。これにより、下記のような利点があり、今までのCPUとは全く違った発想の設計が必要となるレベルのパラダイムシフトが起きようとしてます。そこで、この次世代のCPUへ対応するため、CPUの基礎やロジック/デジタル回路の半導体設計技術を今こそ身につけるべきなのです！

* 「メモリの壁（フォン・ノイマン・ボトルネック）」の破壊
    * WSEはコアのすべてに超高速なSRAM（オンチップメモリ）を直接組み込んで配備している。これにより、データ移動の遅延（レイテンシ）がほぼゼロになり、桁違いのデータ供給能力を実現している。
* 「チップ間通信」のボトルネック排除
    * 1枚のシリコン上でコアがオンチップの「2Dメッシュネットワーク」で連結されている。外部通信ネットワークを経由しないため、通信速度は数百倍速く、遅延は数千分の1に抑えられる。
* 分散並列処理プログラミングの「複雑さの完全解消」
    * 「単一の超巨大なデバイス」として機能するため、「1枚の巨大なプロセッサでデータ並列だけを行う」という非常にシンプルなコード（数行～数十行の設定）で数兆パラメータモデルの学習が可能になる。

前々作の「[Open Source Silicon Magazine Vol.1 ーはじめてのIC設計ー](https://techbookfest.org/product/3W7W1ukgkMrX6ENeBJaaYn)」は無料頒布中！  
前作の「[Open Source Silicon Magazine vol.2 ーはじめの一歩のその先へー～電気系ものづくりYouTuber イチケン氏降臨！次世代電子工作の第一歩！マイコンチップを自作しよう（アナログ編）～](https://techbookfest.org/product/16QdT05XCLVsRDi1fqX2wy)」は有償頒布中！

みどころに関しては、[電気系ものづくりYouTuber イチケン氏]( https://www.youtube.com/@ICHIKEN1 )に書いていただいた "まえがき" に詰まっておりますので、下記を参照してもらえればと思います！  
また、イチケンさんが挑戦したオペアンプ「[オペアンプを『半導体回路から自作』してみた【オープンソース半導体】](https://www.youtube.com/watch?v=maJQiwuKzZM)」の解説あります。  

- ![P2](/Vol.3/images/p2.png)

## 販売ページ
### 電子版
* [技術書典21](https://techbookfest.org/event/tbf21)
    * [電子版(PDF&epubのセット)：Open Source Silicon Magazine vol.3 ーはじめの一歩のその先へー～次世代電子工作への第一歩！マイコンチップを自作しよう！（ロジック（デジタル）編）～](https://techbookfest.org/product/r3vfaRi837Wxvr9BQWKUtr) 
* Amazon
    * [Kindle版：Open Source Silicon Magazine vol.3 ーはじめの一歩のその先へー～次世代電子工作への第一歩！マイコンチップを自作しよう！（ロジック（デジタル）編）～](https://www.amazon.co.jp/dp/B0HNTLK1B5)
* 価格
    * 1500円

前々作の[Open Source Silicon Magazine Vol.1 ーはじめてのIC設計ー](https://techbookfest.org/product/3W7W1ukgkMrX6ENeBJaaYn)は無償配布しておりますので、まずはこちらからご覧いただければと思います。
* [Open Source Silicon Magazine Vol.1 ーはじめてのIC設計ー](https://techbookfest.org/product/3W7W1ukgkMrX6ENeBJaaYn)

アナログ回路に興味のある方は、前作の「[Open Source Silicon Magazine vol.2 ーはじめの一歩のその先へー～電気系ものづくりYouTuber イチケン氏降臨！次世代電子工作の第一歩！マイコンチップを自作しよう（アナログ編）～](https://techbookfest.org/product/16QdT05XCLVsRDi1fqX2wy)」もご覧いただければと思います。
* [Open Source Silicon Magazine vol.2 ーはじめの一歩のその先へー～電気系ものづくりYouTuber イチケン氏降臨！次世代電子工作の第一歩！マイコンチップを自作しよう（アナログ編）～](https://techbookfest.org/product/16QdT05XCLVsRDi1fqX2wy)


## 回路図やレイアウトファイル
- [2章：論理設計とSystem Verilog 入門](/Vol.3/files/02/)
    - [picoCPU](/Vol.3/files/02/picoCPU/)
- [3章：CPU コアを設計してFPGA に実装して動かそう](/Vol.3/files/03/)
    - [bfCPU](/Vol.3/files/03/bfCPU/)
- [4章：bfCPU をTiny Tapeout により実シリコン化しよう](/Vol.3/files/04/)
    - [ttsky_bfCPU](/Vol.3/files/04/ttsky_bfCPU/)
- [6章：CPU やGPU はどのようにIC チップになっているのか？](/Vol.3/files/06/)
    - [1bit-CPU](/Vol.3/files/06/1bit-CPU/)


### EDAツールについて
上記の回路図やレイアウトファイル用のEDAツールのセットアップは、下記の情報を参照してください。  

#### EDAツールのセットアップについて
EDAツールのセットアップは、下記の情報を参照してください。  

- [ISHI会のセットアップスクリプト](https://github.com/ishi-kai/OpenEDA-PDK_SetupScript)
    - Tokai Rika Shuttle PDKをご利用ください。


上記のセットアップで動作しない場合は、ツールのバージョンによる相違が出ている可能性があります。  
その場合は、下記にEDAツールをセットアップ済みの環境を用意してありますので、こちらをご利用ください。  

- [WSLイメージ](https://www.noritsuna.jp/download/ubuntu2404_ishi-kai_EDA.WSL_OpenSUSI-TR10.tar.xz)
- [VMWareイメージ for Apple Silicon](https://www.noritsuna.jp/download/ISHI-Kai_EDA_vmware_OpenSUSI-TR10.tar.xz)
    - ID: ishi-kai
    - Pass: ishi-kai

#### EDAツールの使い方について
インバータ回路を作りながらEDAツールの使い方を学ぶための資料を用意してあります。  
EDAツールを始めて利用する方は、こちらからお願いします。  

- [インバータ回路指南書](https://github.com/ishi-kai/OpenEDA-PDK_SetupScript/blob/main/docs/inverter_OpenSUSI-TR10.pdf)


## 正誤表
- 現在無し


## 表紙など
- ![TOP](/Vol.3/images/top.png)
- ![P2](/Vol.3/images/p2.png)
- ![P3](/Vol.3/images/p3.png)
- ![P4](/Vol.3/images/p4.png)
- ![P5](/Vol.3/images/p5.png)
- ![P6](/Vol.3/images/p6.png)
- ![P7](/Vol.3/images/p7.png)
- ![P8](/Vol.3/images/p8.png)
- ![P9](/Vol.3/images/p9.png)
- ![P10](/Vol.3/images/p10.png)
- ![P11](/Vol.3/images/p11.png)
- ![P12](/Vol.3/images/p12.png)
- ![back](/Vol.3/images/back.png)
- ![印刷物](/Vol.3/images/book.jpg)
