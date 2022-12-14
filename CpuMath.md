# 硬體的結構

* [從 CMOS 到邏輯閘](CmosToGate)
* [邏輯閘與布林代數](GateToLogic)
* [IC的設計與製造](IcDesignAndMake)


## CMOS

電腦的主要硬體是中央處理器 [CPU](_Cpu) ，CPU 是由 [CMOS](_CMOS) 所組成的電路，雖然 CMOS 也可以用來做 [類比電路](AnalogCircuit) ，像是 [放大器](_Ampilifier) ，但 CPU 主要是由 [數位電路](_DigitalCircuit) 所構成，CMOS 在其中扮演的角色就像一個開關。

![CMOS](https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Cmos_impurity_profile.PNG/500px-Cmos_impurity_profile.PNG)

CMOS 是由 [PMOS](_Pmos) 結構與其互補的 [NMOS](_Nmos) 結構所形成的，這種結構在任何時候都只有一個方向會導通，也就是向上接到高電位 (1) 或向下接到低電位 (0)，於是形成了以 0/1 為主的二值邏輯結構。

![CMOS構成的NOT電路](https://upload.wikimedia.org/wikipedia/commons/thumb/8/81/CMOS_Inverter.svg/220px-CMOS_Inverter.svg.png)

## 布林代數與邏輯閘

布林代數是用來描述 0/1 (True/False) 的數學，透過 AND/OR/NOT 三種運算 (邏輯閘)，我們可以建構出所有數位電路，包含 CPU。

如果你想學習如何從 NAND 開始建構 CPU 處理器，可以去做 [nand2tetris](_Nand2tetris) 這門網路課程的習題。 

以 NAND 閘當基礎，可以用一個 NAND 閘建構出 NOT，兩個 NAND 閘建構出 AND，三個 NAND 閘建構出 OR，所以我們說 NAND 閘是完備的基本元件，可以建構出所有數位電路。(改用 NOR 閘，也同樣可以)

![CMOS構成的NAND電路](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/CMOS_NAND.svg/170px-CMOS_NAND.svg.png)

布林代數與邏輯閘，是一體的兩面，凡是邏輯閘建構出來的組合電路 (沒有迴圈的那種)，都可以用布林代數來描述。

通常對於簡單電路，我們會先列出真值表，然後畫出卡諾圖並化簡成布林代數式，最後再轉換為邏輯閘畫出來，這是建構數位電路基本元件的標準程序。

當電路變得更複雜了，就會用《區塊連接》的方式來設計。一旦設計出區塊，就能視為可重用元件，用 N 個區塊去形成更大的電路。

現在的數位電路設計，通常是用寫程式的方式進行，像是 [Verilog](_Verilog) 或 [VHDL](_Vhdl) 這樣的硬體描述語言，可以用來設計出各種數位電路，包含 CPU 在內。


## 半導體的製程

[半導體的製程](_IcMake) 相當的複雜，

