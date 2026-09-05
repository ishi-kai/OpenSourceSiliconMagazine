# ISHI会が頒布する同人誌や書籍、投稿した雑誌記事などのサポートサイトです。

## Open Source Silicon Magazineシリーズ
ISHI会で作成した同人誌をCCライセンスで頒布しています。  

### [Open Source Silicon Magazine Vol.1](/Vol.1/)
[インバータ回路のサンプル回路](https://github.com/ishi-kai/OpenRule1umPDK_setupEDA/tree/main/samples/inverter)に書かれていないもう一歩踏み込んなうんちくなどをまとめた書籍です。  
Re:Viewソースコード一式も公開しておりますので、自分で書籍化することも可能です。  

- ダウンロード先
    - [Open Source Silicon Magazine Vol.1のPDF版](/OpenSourceSiliconMagazine-Vol1.pdf)
    - [Open Source Silicon Magazine Vol.1のFont埋め込み版PDF版](/OpenSourceSiliconMagazine-Vol1_font.pdf)
    - [Open Source Silicon Magazine Vol.1のePub版](/OpenSourceSiliconMagazine-Vol1.epub)
    - [Open Source Silicon Magazine Vol.1のRe:Viewソースコード一式](/Vol.1/)
        - 自分でPDFなどをコンパイルしたい人向け

- ![OSSM_V1_TOP](/images/vol_1_cover.png)
- ![OSSM_V1_AGENDA](/images/vol_1_agenda1.png)


### [Open Source Silicon Magazine Vol.2](/Vol.2/)
普段何気なく使っている「マイコン」。しかし、中身がどのように設計されているかご存知でしょうか？ICチップでなんかすごいことやって作られているってイメージではないでしょうか？実は、原理自体は難しくなく、今や自作も可能です。そこで、正式名「[Open Source Silicon Magazine vol.2 ーはじめの一歩のその先へー～電気系ものづくりYouTuber イチケン氏降臨！次世代電子工作の第一歩！マイコンチップを自作しよう（アナログ編）～](https://techbookfest.org/product/16QdT05XCLVsRDi1fqX2wy)」の本書（Vol.2とVol.3）ではその中身の解説と設計サンプルを提示したいと思います。  

なぜ、マイコンの中身を知る必要があるのでしょうか？  
これまでのマイコンの進化は「汎用統合チップ化」でした。初期のマイコンではCPUのような汎用プロセッサしか載っていなかったものが、プロセス世代が進みチップサイズの小型化が進む度に、UARTやSPI、ADC/DACなどの周辺機器の機能が組み込まれていきました。そして、いまやSiP（システム・イン・パッケージ）により、使用される分野で必要な機能をワンチップにしたマイコンも登場しています。そのため、基板設計も電子工作レベルでは、マイコンと必要な各種センサーやアクチュエーターを接続するためのIOコネクタでほぼ成立してしまう状況となりました。  
この状況は「小型」と「低コスト」がキモであると考えられるため、最終到達点は「超小型の専用ICチップ化する」と予想されます。すなわち、現在の電子工作では、基板を基点にセンサーや筐体などを設計していく方向ですが、今後はセンサーやアクチュエーター、筐体を基点に空いているスペースに超小型化したマイコンをフレキシブル基板などで直接搭載するスタイルになるはずです。このことから、次世代電子工作は「基板設計」から「専用ICチップ設計」になることが予想されます。その時代に必要となる知識を解説するのが、本書です。そこで、今のうちに基礎の勉強をすることは、きっと近い将来に役に立つと筆者一同は信じています。  

前作の「[Open Source Silicon Magazine Vol.1 ーはじめてのIC設計ー](https://techbookfest.org/product/3W7W1ukgkMrX6ENeBJaaYn)」は無料頒布中！  


みどころに関しては、[電気系ものづくりYouTuber イチケン氏]( https://www.youtube.com/@ICHIKEN1 )に書いていただいた "まえがき" に詰まっておりますので、下記を参照してもらえればと思います！  
また、イチケンさんが挑戦したオペアンプ「[オペアンプを『半導体回路から自作』してみた【オープンソース半導体】](https://www.youtube.com/watch?v=maJQiwuKzZM)」の解説あります。  

- ![OSSM_V2_ICHIKEN](/images/vol_2_ICHIKEN.png)

- ![OSSM_V2_TOP](/images/vol_2_cover.png)
- ![OSSM_V2_AGENDA](/images/vol_2_agenda1.png)


#### 販売ページ
##### 電子版
* [技術書典20](https://techbookfest.org/event/tbf20)
    * [電子版(PDF&epubのセット)：Open Source Silicon Magazine vol.2 ーはじめの一歩のその先へー～電気系ものづくりYouTuber イチケン氏降臨！次世代電子工作の第一歩！マイコンチップを自作しよう（アナログ編）～](https://techbookfest.org/product/16QdT05XCLVsRDi1fqX2wy) 
* Amazon
    * [Kindle版：Open Source Silicon Magazine vol.2 ーはじめの一歩のその先へー～電気系ものづくりYouTuber イチケン氏降臨！次世代電子工作の第一歩！マイコンチップを自作しよう（アナログ編）～](https://www.amazon.co.jp/dp/B0GT4JVSGG)
* 価格
    * 2000円

前作の[Open Source Silicon Magazine Vol.1 ーはじめてのIC設計ー](https://techbookfest.org/product/3W7W1ukgkMrX6ENeBJaaYn)は無償配布しておりますので、まずはこちらからご覧いただければと思います。
* [Open Source Silicon Magazine Vol.1 ーはじめてのIC設計ー](https://techbookfest.org/product/3W7W1ukgkMrX6ENeBJaaYn)


#### [Open Source Silicon Magazine Vol.2](/Vol.2/)のサポートサイト
本書内で出てくる回路図やレイアウトファイルなどのソースコード一式をダウンロードしたり、その使い方を解説したサイトとなります。  

- [回路図やレイアウトファイルなどのサポートサイト](/Vol.2/file/)




### [Open Source Silicon Magazine Vol.3](/Vol.3/)
セガの至高のゲーム機・セガサターンの頭脳であるCPU：SHマイコンの最初期の開発チームのメンバーでありSHマイコン用パイプライン・シミュレーター「shsim（通称Sherry）」の開発者である山崎尊永氏（ペンネーム：圓山宗智）により、その知識を後進に継承するために作った学習用完全チューリング・マシンCPU：bfCPUを実チップとしての設計・製造するための解説本です。  
これまでの書籍のように、FPGAやブレッドボード上にディスクリート部品で組むのではなく、実際の半導体ICチップとして製造するための設計の基本から製造方法までを一冊にまとめました！あたなも、自分だけの本物の半導体CPUを作ってみませんか？？？  
さらに、本書購入特典として、SHマイコンの開発リーダーである河崎俊平氏と本書の執筆者である山崎尊永氏（ペンネーム：圓山宗智）の特別対談動画の限定公開URLをつけていますので、ぜひ、当時のストールマンやセガとの裏話やSHマイコンの進化の行きつく先を目撃してください！  

SHマイコンの開発秘話については「[SuperH開発ストーリー](https://sh.swhwc.com/superh/)」も併せてご一読ください。  


#### ロジック/デジタル回路の半導体設計を学ぶ必要はあるのか？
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


#### 販売ページ
##### 電子版
* [技術書典21](https://techbookfest.org/event/tbf21)
    * [電子版(PDF&epubのセット)：Open Source Silicon Magazine vol.3 ーはじめの一歩のその先へー～次世代電子工作への第一歩！マイコンチップを自作しよう！（ロジック（デジタル）編）～](https://techbookfest.org/product/) 
* Amazon
    * [Kindle版：Open Source Silicon Magazine vol.3 ーはじめの一歩のその先へー～次世代電子工作への第一歩！マイコンチップを自作しよう！（ロジック（デジタル）編）～](https://www.amazon.co.jp/dp/)
* 価格
    * 1500円

前々作の[Open Source Silicon Magazine Vol.1 ーはじめてのIC設計ー](https://techbookfest.org/product/3W7W1ukgkMrX6ENeBJaaYn)は無償配布しておりますので、まずはこちらからご覧いただければと思います。
* [Open Source Silicon Magazine Vol.1 ーはじめてのIC設計ー](https://techbookfest.org/product/3W7W1ukgkMrX6ENeBJaaYn)

アナログ回路に興味のある方は、前作の「[Open Source Silicon Magazine vol.2 ーはじめの一歩のその先へー～電気系ものづくりYouTuber イチケン氏降臨！次世代電子工作の第一歩！マイコンチップを自作しよう（アナログ編）～](https://techbookfest.org/product/16QdT05XCLVsRDi1fqX2wy)」もご覧いただければと思います。
* [Open Source Silicon Magazine vol.2 ーはじめの一歩のその先へー～電気系ものづくりYouTuber イチケン氏降臨！次世代電子工作の第一歩！マイコンチップを自作しよう（アナログ編）～](https://techbookfest.org/product/16QdT05XCLVsRDi1fqX2wy)


#### [Open Source Silicon Magazine Vol.3](/Vol.3/)のサポートサイト
本書内で出てくる回路図やレイアウトファイルなどのソースコード一式をダウンロードしたり、その使い方を解説したサイトとなります。  

- [回路図やレイアウトファイルなどのサポートサイト](/Vol.3/file/)






### その他の頒布物
#### EDAツールのセットアップと使い方
- [ツールの使い方解説資料](https://github.com/ishi-kai/OpenRule1umPDK_setupEDA/tree/main/docs)
- [インバータ回路のサンプル回路](https://github.com/ishi-kai/OpenRule1umPDK_setupEDA/tree/main/samples/inverter)
    - インバータ回路とは半導体設計におけるハローワールドやLチカに相当する回路です。
    - [インバータ回路の解説資料](https://github.com/3zki/lsi1_analog1/blob/main/analog_tutorial_jp.pdf)

#### 各種サンプル回路やレイアウト
- [サンプル回路配布サイト](https://github.com/ishi-kai/openmpw-transistor-level-examples)


## 雑誌記事
### [月刊I/O 2026年4月号](https://ishi-kai.org/article/io/2026/03/07/artcle_IO_202604.html)
特集「マイコン解体新書」マイコンの中身がどのように実装されているか？を解説して、自分で実装できるようになることを目的とした記事となります。  

#### サポートサイト
- [IO_202604ディレクトリ](/IO_202604/)をご覧ください。

- ![IO_202604_TOP](https://ishi-kai.org/assets/images/article/IO/IO_202604_TOP.jpg)
- ![IO_202604_SP_1stP](https://ishi-kai.org/assets/images/article/IO/IO_202604_SP_1stP.png)

