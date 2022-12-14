## 硬體的結構

電腦的主要硬體是中央處理器 [CPU](_CPU) ，CPU 是由 [CMOS](_CMOS) 所組成的電路，雖然 CMOS 也可以用來做 [類比電路](AnalogCircuit) ，像是 [放大器](_Ampilifier) ，但 CPU 主要是由 [數位電路](_DigitalCircuit) 所構成，CMOS 在其中扮演的角色就像一個開關。

![CMOS](https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Cmos_impurity_profile.PNG/500px-Cmos_impurity_profile.PNG)

CMOS 是由 [PMOS](_PMOS) 結構與其互補的 [NMOS](_NMOS) 結構所形成的，這種結構在任何時候都只有一個方向會導通，也就是向上接到高電位 (1) 或向下接到低電位 (0)，於是形成了以 0/1 為主的二值邏輯結構。

![CMOS構成的NOT電路](https://upload.wikimedia.org/wikipedia/commons/thumb/8/81/CMOS_Inverter.svg/220px-CMOS_Inverter.svg.png)

布林代數是用來描述 0/1 (True/False) 的數學，透過 AND/OR/NOT 三種運算 (邏輯閘)，我們可以建構出所有數位電路，包含 CPU。

如果你想學習如何從 NAND 開始建構 CPU 處理器，可以去做 [nand2tetris](_nand2tetris) 這門網路課程的習題。 

以 NAND 閘當基礎，可以用一個 NAND 閘建構出 NOT，兩個 NAND 閘建構出 AND，三個 NAND 閘建構出 OR，所以我們說 NAND 閘是完備的基本元件，可以建構出所有數位電路。(改用 NOR 閘，也同樣可以)

![CMOS構成的NAND電路](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/CMOS_NAND.svg/170px-CMOS_NAND.svg.png)

## 半導體的製程

[半導體的製程](_IcMake) 相當的複雜，

