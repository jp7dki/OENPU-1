# Nixie-Tube Power Unit (OENPU-1)

![OENPU-1](/Documentation/Picture/OENPU-1.jpg)

## これはなに
ニキシー管用の小型電源です。
3.3V以上の電圧を入力することで170Vの出力を行うことができる昇圧コンバータです。
非常に小型です。
入出力のピンは全て2.54mmピッチになっており、ピンヘッダを実装してブレッドボードで使用することが可能です。
また、部品は片面実装で、全てのピンは端面スルーホールとなっているため、基板上にモジュールとして実装可能です。

## 主な仕様

| | |
|----|-----|
|入力電圧範囲| 2.9V~6.0V|
|出力電圧|174V(typ. 固定値)|
|最大出力電流|7mA (入力電圧5V時), 2mA（入力電圧3.3V時)|
|最大効率| 約78%|

## ピン

|ピン番号|名称|機能|備考|
|----|----|-----|-----|
|1|VIN|電源入力| |
|2|EN|出力イネーブル|Active H, 内部プルアップ搭載|
|3|GND|入力GND|出力GNDと電気的に接続|
|4|VOUT|電源出力|174V固定出力|
|5|GND|出力GND|入力GNDと電気的に接続|


## 回路図

[回路図](/Schematic/OENPU-1.pdf)

## 電気的特性
### 出力電流-出力電圧特性
![oc_ov](/Documentation/Picture/outputcurrent_outputvoltage.jpg)

### 出力電流-入力電流特性
![oc_ic](/Documentation/Picture/outputcurrent_inputcurrent.jpg)

### 出力電流-効率特性
![oc_ef](/Documentation/Picture/outputcurrent_efficiency.jpg)


