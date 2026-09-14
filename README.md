# FET Bias Tester

FET バイアス測定器

&nbsp;

## 目次 - Contents

 - [このプリント基板について](#このプリント基板について---about-this-pcb)
 - [ガーバーデータのダウンロード](#ガーバーデータのダウンロード---download-gerber-data)
 - [回路図](#回路図---pcb-schematic)
 - [レイアウト](#レイアウト---pcb-layout)
 - [部品リスト](#部品リスト---parts-list)
 - [便利なアイテム](#便利なアイテム---useful-items)
 - [回路定数の決め方](#回路定数の決め方---how-to-determine-circuit-constants)
 - [基板の製作手順](#基板の製作手順---how-to-make-a-board)
 - [使用例](#使用例---example-of-use)
 - [開発環境](#開発環境---development-environment)
 - [ライセンスについて](#ライセンスについて---license)

&nbsp;

## このプリント基板について - About this PCB

<a href="./docs/images/appearance.jpg"><img src="./docs/images/appearance.jpg" width="300" height="300"></a>

このプリント基板は、ぺるけさんの [FET & CRD選別冶具 (改訂版)](http://www.op316.com/tubes/toy-box/tester2.htm) のページで紹介されている J-FET テスターの回路を実装したものです。  

この基板は J-FET のドレイン飽和電流 (Idss) およびバイアス特性の測定・ペア取りを目的としたものです。自作のアンプに使用する半導体部品を選別するだけでなく、選別した半導体部品を第三者に頒布する目的でも使えます。  

&nbsp;

【 測定用基板シリーズ 】  

- [定電流ダイオード/定電圧ダイオード/FET 簡易測定器](https://github.com/suwasakix/simple_crd_zd_fet_tester)  
- [トランジスタ hFE 簡易測定器](https://github.com/suwasakix/simple_hfe_tester)  
- FET バイアス測定器  
- [LED テスター](https://github.com/suwasakix/led_tester)  

&nbsp;

## ガーバーデータのダウンロード - Download gerber data

こちらのページから「fet_bias_tester-gerber.zip」のファイルをダウンロードしてください。  

&emsp; https://www.github.com/suwasakix/fet_bias_tester/releases

このプロジェクトは、各自がプリント基板のガーバーデータをダウンロードして PCB 基板メーカーに基板製造を発注することを前提にしています。個人で発注可能な PCB 基板メーカーは国内外問わずありますが、近年では 10cm 四方以下の基板サイズであれば海外メーカーで格安に製造委託することが可能になりました。発注例として、深圳の Seeed studio が提供する PCB 製造サービス「[Fusion PCB](https://www.fusionpcb.jp)」に基板製造を発注する方法を[こちらのページ](docs/ORDER_PCB.md)で紹介しておきます。

&nbsp;

## 回路図 - PCB schematic

<a href="./docs/images/fet_bias_tester_circuit.gif"><img src="./docs/images/fet_bias_tester_circuit.gif" width="720" height="432"></a>

回路の説明は FET & CRD選別冶具 (改訂版) のページに書かれている通りです。オリジナルからの変更点として、Idss 測定モード用の電圧ドロップ用 LED を過電流防止のために PTC サーミスタに置き換えています。また、FET のドレイン電流値を切り替えるスイッチを秋月電子通商で取り扱いのある SR1712F にしています。

R1 は電流値を測定するための抵抗なので高精度品か、あるいは抵抗値を実測してなるべく 1kΩ に近いものを使用してください。

電源には 12V または 15V の AC アダプターを使用してください。DC ジャックは 外径 5.5mm / 内径 2.1mm センタープラスのものが適合します。

&nbsp;

## レイアウト - PCB layout

* 基板サイズ : W 100mm × H 100mm

<a href="./docs/images/fet_bias_tester_layout.gif"><img src="./docs/images/fet_bias_tester_layout.gif" width="720" height="400"></a>

&nbsp;

## 部品リスト - Parts list

* 通販による部品販売では、10個単位などでまとめ売りされている場合がしばしばあります。注文の際にはご注意ください。
* ★ は省略可。
* ☆ は使用しなければ省略可。
* R3 ～ R20, VR1 ～ VR9 の値は定電流値および回路電圧に応じて決定します（後述）。

|部品種別			|記号					|部品名															|値				|個数		|入手ルート																											|
|:----:				|:----:					|:----:															|:----:			|:----:		|:----:																												|
|抵抗				|R1						|金属皮膜抵抗 1/4W												|100Ω			|1			|[高精度 金属皮膜抵抗 1/2W100Ω ±0.1%][AK_108509_R100]<br>[高精度 金属皮膜抵抗 1/4W100Ω ±0.1%][AK_108504_R100]	|
|					|R2						|金属皮膜抵抗 1/4W												|2.7kΩ			|1			|[超小型 金属皮膜抵抗 1W2.7kΩ 1袋100本入][AK_108834_R2.7k]															|
|					|R3 ～ R20 ☆			|金属皮膜抵抗 1/4W												|※				|1 ～ 18	|[金属皮膜抵抗 1/4W 各種][AK_C_CMETALREG]																			|
|半固定抵抗			|VR1 ～ VR9 ☆			|半固定抵抗 GF063P<br>(FETドレイン電流微調整用)					|※				|1 ～ 9		|[GF063P 500Ω][AK_114900_VR500]<br>[GF063P 300Ω][AK_114899_VR300]<br>[GF063P 200Ω][AK_114898_VR200]				|
|コンデンサ			|C1						|電解コンデンサ<br>(直径 6.3mm,<br>リードピッチ 2.5mm)			|100μF			|1			|[100μF35V105℃ ルビコンZLH][AK_102724_C35v100u]																	|
|					|C2						|電解コンデンサ<br>(直径 5.0mm,<br>リードピッチ 2.0mm)			|4.7μF			|1			|[4.7μF50V105℃ ルビコンPX][AK_117895_C50v4.7u]																	|
|ダイオード			|D1, D2					|小信号用ダイオード												|-				|2			|[1N4148 1パック50本入][AK_100941_1N4148]																			|
|					|D3						|ツェナーダイオード												|5.6V			|1			|[1N4734A][SG_EEHD-0FMS_1N4734A]<br>[RD5.6F 1パック20本入][AK_117082_RD5.6F]										|
|トランジスタ		|Q1						|2SC1815(GR)													|-				|1			|[2SC1815L-GR-T92 1パック20個入][AK_106477_2SC1815-GR]																|
|スイッチ			|SW1 ★					|トグルスイッチ<br>(3P 1回路2接点 ON-ON)						|-				|1			|[2MS1-T1-B4-M2-Q-E][AK_102399_SW_2MS1-T1-B4-M2-Q-E]<br>[2MS1-T1-B4-VS2-Q-E-S][AK_100300_SW_2MS1-T1-B4-VS2-Q-E-S]	|
|					|SW2, SW3				|トグルスイッチ<br>(6P 2回路2接点 ON-ON)						|-				|2			|[2MD1-T1-B4-VS2-Q-E][AK_104028_SW_2MD1-T1-B4-VS2-Q-E]<br>[2MD1-T2-B4-M2-Q-N][AK_100301_SW_2MD1-T2-B4-M2-Q-N]		|
|					|SW4					|SR1712F<br>(基板用ロータリースイッチ)							|-				|1			|[SR1712F-0109-15K0A-B9-N-027][AK_116036_SR1712F-0109-15K0A-B9-N-027]<br>[ボリューム用ツマミ][AK_C_CKNOB]			|
|PTC サーミスタ		|TH1 ★					|PTCサーミスター<br>過電流保護用 35mA							|-				|1			|[PTGL05AR121M9N51B0][AK_112707_PTGL05AR121M9N51B0]																	|
|チェック端子		|TP1 ～ TP8 ☆			|チェック端子													|-				|7			|[チェック端子][AK_C_CCHECKTER]																						|
|ソケット			|J1						|基板型DCジャック<br>(内径2.1mm, 外径5.5mm, 定格15V以上)		|-				|1			|[2DC0005D100 1パック4個入][AK_101604_2DC0005D100]																	|
|					|J2 ☆					|14ピン<br>ゼロプレッシャーICソケット							|-				|1			|[ゼロプレッシャーICソケット 14P][AK_112073_ULO-ZS431-14P1G]															|
|					|J3, J4 ☆				|8ピン 板バネICソケット											|-				|2			|[2227-08-03 1パック10個入][AK_100017_2227-08-03]																	|
|基板スペーサー		|						|黄銅六角スペーサー<br>M3×10mm									|-				|4			|[FB3-10][AK_107313_FB3-10]																							|
|					|						|M3 ネジ								 						|-				|4			|(ホームセンター等で入手可能)																						|

[AK_108509_R100]:								https://akizukidenshi.com/catalog/g/g108509/
[AK_108504_R100]:								https://akizukidenshi.com/catalog/g/g108504/
[AK_108834_R2.7k]:								https://akizukidenshi.com/catalog/g/g108834/
[AK_C_CMETALREG]:								https://akizukidenshi.com/catalog/c/cmetalreg/
[AK_114900_VR500]:								https://akizukidenshi.com/catalog/g/g114900/
[AK_114899_VR300]:								https://akizukidenshi.com/catalog/g/g114899/
[AK_114898_VR200]:								https://akizukidenshi.com/catalog/g/g114898/
[AK_102724_C35v100u]:							https://akizukidenshi.com/catalog/g/g102724/
[AK_117895_C50v4.7u]:							https://akizukidenshi.com/catalog/g/g117895/
[AK_100941_1N4148]:								https://akizukidenshi.com/catalog/g/g100941/
[AK_117082_RD5.6F]:								https://akizukidenshi.com/catalog/g/g117082/
[SG_EEHD-0FMS_1N4734A]:							https://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-0FMS
[AK_106477_2SC1815-GR]:							https://akizukidenshi.com/catalog/g/g106477/
[AK_111737_2SK2881-D]:							https://akizukidenshi.com/catalog/g/g111737/
[AK_102399_SW_2MS1-T1-B4-M2-Q-E]:				https://akizukidenshi.com/catalog/g/g102399/
[AK_100300_SW_2MS1-T1-B4-VS2-Q-E-S]:			https://akizukidenshi.com/catalog/g/g100300/
[AK_104028_SW_2MD1-T1-B4-VS2-Q-E]:				https://akizukidenshi.com/catalog/g/g104028/
[AK_100301_SW_2MD1-T2-B4-M2-Q-N]:				https://akizukidenshi.com/catalog/g/g100301/
[AK_116036_SR1712F-0109-15K0A-B9-N-027]:		https://akizukidenshi.com/catalog/g/g116036/
[MO_102399_SR1712F-0108-20F0A-N9-N-027]:		https://www.mouser.jp/ProductDetail/Alpha-Taiwan/SR1712F-0108-20F0A-N9-N-027?qs=8%252Br4Hz5Xir90vqVXg0QR9g%3D%3D
[AK_C_CKNOB]:									https://akizukidenshi.com/catalog/c/cknob/
[AK_112707_PTGL05AR121M9N51B0]:					https://akizukidenshi.com/catalog/g/g112707/
[AK_C_CCHECKTER]:								https://akizukidenshi.com/catalog/c/ccheckter/
[AK_101604_2DC0005D100]:						https://akizukidenshi.com/catalog/g/g101604/
[AK_112073_ULO-ZS431-14P1G]:					https://akizukidenshi.com/catalog/g/g112073/
[AK_100017_2227-08-03]:							https://akizukidenshi.com/catalog/g/g100017/
[AK_107313_FB3-10]:								https://akizukidenshi.com/catalog/g/g107313/


R1 は金属皮膜抵抗の高精度品を使用するか、あるいは誤差±1%の金属皮膜抵抗から選別したものを割り当てます。普及価格帯のデジタルマルチメーターの場合、抵抗値の確度（測定誤差）はおおよそ ±0.5% ～ ±1.0% といったところなので、高精度品を使用した方が外れは少ないことになります。ただし、高精度品を使用する場合でも部品の不良チェックのために抵抗値は実測しておくようにしてください。

D1, D2 の小信号用ダイオードは、1N4148 以外に 1S1588, 1S2076A 相当の代替品も問題なく使えます。

SW1 は電源スイッチですが、省略することもできます。省略する場合は JP1 のパターンをショートしてください。

SW4 は秋月電子通商で取り扱いのある SR1712F-0109-15K0A-B9-N-027（１回路９接点）のほかに、MOUSER で取り扱いのある [SR1712F-0108-20F0A-N9-N-027][MO_102399_SR1712F-0108-20F0A-N9-N-027]（１回路８接点）も接点数が少なくなることを除いては使えます。

TH1 は FET ソケットのドレイン ～ ソース間が短絡したときの過電流対策として追加した PTC サーミスタですが、省略することもできます。省略する場合は JP2 のパターンをショートしてください。

J2 ～ J4 は FET 用のソケットです。使わないソケットは省略することもできます。TP6 ～ TP8 から線出しして IC クリップで測定する FET を繋いでもよいです。

&nbsp;

## 便利なアイテム - Useful items

|部品名																			|入手ルート																																				|
|:----:																			|:----:																																					|
|ACアダプター 12V<br>(DCプラグ内径2.1mm, 外径5.5mm,<br>センタープラス)			|[M120100-A010JP][AK_117429_ACDC12V_M120100-A010JP]<br>[AD-M120P100][AK_111994_ACDC12V_AD-M120P100]<br>[AD-K120P100][AK_106642_ACDC12V_AD-K120P100]		|
|ACアダプター 15V<br>(DCプラグ内径2.1mm, 外径5.5mm,<br>センタープラス)			|[ATS024T-W150U][AK_108404_ACDC15V_ATS024T-W150U]<br>[AD-B150P80][AK_111994_ACDC15V_AD-B150P80]															|
|テストリード<br>(バナナプラグ ⇔ ICクリップ)									|[TLA-106][AK_112359_TLA-106]																															|
|テストリード<br>(ICクリップ両端)												|[TLA-105][AK_112419_TLA-105]<br>[TLA-101][AK_111765_TLA-101]																							|

[AK_117429_ACDC12V_M120100-A010JP]:				https://akizukidenshi.com/catalog/g/g117429/
[AK_111994_ACDC12V_AD-M120P100]:				https://akizukidenshi.com/catalog/g/g111994/
[AK_106642_ACDC12V_AD-K120P100]:				https://akizukidenshi.com/catalog/g/g106642/
[AK_108404_ACDC15V_ATS024T-W150U]:				https://akizukidenshi.com/catalog/g/g108404/
[AK_111994_ACDC15V_AD-B150P80]:					https://akizukidenshi.com/catalog/g/g111999/
[AK_112359_TLA-106]:							https://akizukidenshi.com/catalog/g/g112359/
[AK_112419_TLA-105]:							https://akizukidenshi.com/catalog/g/g112419/
[AK_111765_TLA-101]:							https://akizukidenshi.com/catalog/g/g111765/

&nbsp;

## 回路定数の決め方 - How to determine circuit constants

この基板を正常な状態で使うには定電流回路のチューニングが必要になります。具体的には、定電流回路のトランジスタ Q1 のエミッタ 電圧（回路図には Vref と記載しています）に応じて R3 ～ 20 および VR1 ～ VR9 を決める必要があります。

電圧 Vref を主に決定しているのは D3 の 5.6V ツェナーダイオードですが、半導体部品の常として部品の特性値にはばらつきがあります。市販されている 5.6V ツェナーダイオードの電圧値は、[ON Semiconductor (Fairchild) 1N4734A](https://www.onsemi.jp/download/data-sheet/pdf/1n4736at-d.pdf) だと 5.32 ～ 5.88V、[Renesas RD5.6F](https://www.renesas.com/ja/document/dst/rd20f-rd82f-data-sheet-d13936ej5v0ds00?r=544106) だと 5.28 ～ 5.95V と製品仕様書に記載されています。さらに、トランジスタのベース ～ エミッタ間電圧とダイオードの順方向電圧との差がばらつき要因として加わり、その電圧差は 0.1V 程度です。

この基板の設計では、上記に挙げたばらつき要因を考慮して Vref の範囲は 5.1 ～ 6.1V を取りうるものと考えることにします。

定電流値については、ぺるけさんが過去に行っていた [FET の部品発布](http://www.op316.com/tubes/buhin/b-k30-k170.htm)で配布していたものは 2SK30A-Y (0.75mA)、2SK30A-GR / 2SK246-GR (2.0mA)、2K117-BL (2.0mA)、2SK170-GR (1.5mA)、2SK170-BL (2.0mA) といったところなので、これらのドレイン電流値は押さえておきたいところです。

まず、ドレイン電流値 0.75mA を定電流回路の R3, R4, VR1 に割り当ててチューニングする方法を説明します。ドレイン電流値を 2.0mA±0.5% 以内に追い込むために必要な定電流回路の抵抗値の範囲は以下のようになります。

|               |5.10V   |5.60V   |6.10V   |
|:-------------:|:------:|:------:|:------:|
|0.746mA (-0.5%)|6.834kΩ|7.504kΩ|8.174kΩ|
|0.750mA (±0%) |6.800kΩ|7.467kΩ|8.133kΩ|
|0.754mA (+0.5%)|6.766kΩ|7.430kΩ|8.093kΩ|

基本的な考え方としては、R3 で大まかな抵抗値を決めて、R4 と VR1 でドレイン電流を目標値に合わせます。

上表の中で最も大きい抵抗値は 8.174kΩ なので、R3 にはそれよりも１段階大きい値である 8.2kΩ を割り当てます。R3 に並列接続する R4 の値を調整することで Vref に応じた抵抗値に下げるようにします。

その一方で、Vref が 5.60V のときにドレイン電流値を 0.75mA ±0.5% に追い込むためには抵抗値を 7.467kΩ ±37Ω の範囲内に収める必要があります。この範囲を調整するために 500Ω の可変抵抗を割り当てます。ぴったり 0.750mA を狙うには小さい値の半固定抵抗を使いたくなるところですが、そうするとドレイン電流値の調整範囲をカバーしきれないケースが出てきます。

VR1 になるべく小さな抵抗値を割り当てるための R3, R4 の組み合わせを探すのはなかなか大変な作業です。卓上で計算したところ、ドレイン電流値が 0.75mA の場合は R3 に 8.2kΩ を、VR1 に 500Ω (誤差±20%) を割り当てることで Vref 5.1 ～ 6.1V の範囲全域をカバーできることがわかりました。そのため、定電流回路はドレイン電流値 0.75mA のみを最初に実装し、そのときの Vref の値を確認してからその他のドレイン電流値を実装するのがよいと思います。

[>>> ドレイン電流値と R3, R4, VR1 の組み合わせは、こちらの一覧表のページを参照してください。](./docs/CONFIGURATION.md)

&nbsp;

## 基板の製作手順 - How to make a board

① まず、定電流回路の抵抗 (R3 ～ R20, VR1 ～ VR9) 以外の部品を実装します。  

② ロータリスイッチの１番目（一番左側）に 0.75mA を割り当てるため、R3 に 8.2kΩ の抵抗を、VR1 に 500Ω の可変抵抗を実装します。R4 にはまだ実装しないでください。  

③ R1 を一番左（0Ω）まで回しておきます。  

④ ソケットに Idss が 2.0mA 以上の FET をセットします（FET は一例として [2SK2881-T112-D][AK_111737_2SK2881-D] が使えます）。  

⑤ 基板の Mode スイッチを「FET Bias」に合わせます。Tester スイッチはどちらでも構いません。  

⑥ 基板の電源を入れて、ロータリースイッチを１番目に合わせたときの Vref ～ GND 間の電圧をテスターで測ります。  

<a href="./docs/images/vref_12v.jpg"><img src="./docs/images/vref_12v.jpg" width="300" height="300"></a>
<a href="./docs/images/vref_15v.jpg"><img src="./docs/images/vref_15v.jpg" width="300" height="300"></a>

筆者の環境では、ツェナーダイオード D3 に実測 5.47V のものを使用したところ、Vref の電圧は電源電圧が 12V の場合 5.42V、電源電圧が 15V の場合 5.49V になりました（ということは、電源電圧を何ボルトにするかはあらかじめ決めておく必要があります）。

⑦ 基板の電源を切り、Vref の値に応じて R4 の抵抗を実装します。[前述の表](./docs/CONFIGURATION.md)から、Vref の電圧が 5.49V の場合は 56kΩが妥当な値です。  

⑧ 基板の電源を入れて、Tester + ～ Tester - の電圧が 75.0mV (0.75mA) になるべく近くなるように VR1 を調整します。  

<a href="./docs/images/adj_075ma.jpg"><img src="./docs/images/adj_075ma.jpg" width="300" height="300"></a>

⑨ ロータリスイッチの２番目以降についても ② ～ ⑧ と同様の手順で部品の実装と調整を行ってください。筆者の環境では以下のような構成となりました。Vref の電圧は、ドレイン電流値が大きくなるにつれて漸減傾向にあるようなので、それを加味した上で R6, R8, ... の抵抗値を決めてください。  

|Idss   |R3, R5, R7, ... |R4, R6, R8, ... |VR1, VR2, VR3, ... |Vref  |
|:-----:|:--------------:|---------------:|------------------:|:-----:
|0.75mA |8.2kΩ          |56kΩ           |500Ω              |5.49V |
|1.0mA  |6.2kΩ          |39kΩ           |300Ω              |5.48V |
|1.5mA  |3.9kΩ          |43kΩ           |200Ω              |5.47V |
|1.6mA  |3.9kΩ          |24kΩ           |200Ω              |5.47V |
|1.7mA  |3.6kΩ          |24kΩ           |200Ω              |5.47V |
|1.8mA  |3.3kΩ          |30kΩ           |200Ω              |5.47V |
|1.9mA  |3.3kΩ          |18kΩ           |200Ω              |5.46V |
|2.0mA  |3.0kΩ          |22kΩ           |200Ω              |5.46V |
|2.1mA  |3.0kΩ          |15kΩ           |200Ω              |5.46V |

&nbsp;

## 使用例 - Example of use

<a href="./docs/images/measure_idss.jpg"><img src="./docs/images/measure_idss.jpg" width="300" height="300"></a>

FET の Idss を測定するには、Mode スイッチを IDSS に合わせて測定します。写真は 2SK2881-T112-D を測定した例で、Idss は 4.013mA です。

<a href="./docs/images/measure_bias_id.jpg"><img src="./docs/images/measure_bias_id.jpg" width="300" height="300"></a>
<a href="./docs/images/measure_bias_vgs.jpg"><img src="./docs/images/measure_bias_vgs.jpg" width="300" height="300"></a>

FET のバイアスを測定するには、Mode スイッチを Bias に合わせて測定します。Tester スイッチで、テスターで測定する値を ID（ドレイン電流）か VGS（バイアス電圧）かに切り替えることができます。写真の測定例では、ドレイン電流が 1.7mA のときのバイアス電圧は -174.1mV です。

&nbsp;

## 開発環境 - Development environment

このプリント基板の設計データは、[KiCad](https://www.kicad.org) 9.0 で作成しています。基板のデータは KiCad 9.0 以降で編集することができます。  

なお、この基板のデータを改変するには KiCad ライブラリ [Victwale](https://github.com/suwasakix/Victwale) を必要とします。  

&nbsp;

## ライセンスについて - License

このプリント基板の設計データのライセンスは [Creative Commons CC-BY 4.0 License](https://creativecommons.org/licenses/by/4.0/legalcode) です。

- 上記設計データの著作権は作者 (suwasakix) が保持します。ただし、著作権が生じるのは設計データのレイアウトのみであり、回路図に著作権は生じません。

- 上記設計データは、何の制限もなく私的に利用することができます。データを自由に改変して私的に利用することもできます。

- 上記設計データに変更を加えることなく製造したプリント基板は、商用・非商用を問わず何の制限もなく第三者に頒布することができます。

- 上記設計データの改変物、または改変物をもとに製造したプリント基板（二次創作物）を第三者に頒布するには、原作品が著作権者 (suwasakix) のものであること、および当該作品が二次創作物であることを明示する必要があります。一例としては、原作品の著作権者、および二次創作物の著作権者を当該作品に明示すれば問題ありません。

  - なお、それらを明示する手段は当該作品の実物以外に、当該作品の設計データの一時配布元でもよいものとします（当該作品に著作権者の情報を記載する物理的なスペースがない場合には、一時配布元に著作権者の情報を記載することで代えることが可能です）。その場合、当該作品の実物にデータの一時配布元が記載されていなければなりません。

- 上記設計データの二次創作物には、原作品とは異なるライセンスを適用することができます。

- 上記ライセンスは著作権者からの一方的な利用許諾条件です。利用するにあたり著作権者への連絡は一切不要です。

