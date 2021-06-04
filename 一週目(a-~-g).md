# 一日目　aim constrainer
・aim constrainerはアタッチしたオブジェクトに対し、source内のtransformを向くようにするcomponentです。  
・source内に複数transformがアサインされていた場合、transformのweightによって向く優先順位を設定します  (全部１の場合はtransformの平均値をとります)。

## **使用例**
<a href="https://gyazo.com/aa71b80ef2cd79567f692318c4356bc8"><img src="https://i.gyazo.com/aa71b80ef2cd79567f692318c4356bc8.gif" alt="Image from Gyazo" width="500"/></a>  
・cubeにaim constraintをアタッチして、動くSphereの間を見続けます。
