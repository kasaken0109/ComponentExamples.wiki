# 一日目　aim constrainer
・aim constrainerはアタッチしたオブジェクトに対し、source内のtransformを向くようにするcomponentです。  
・source内に複数transformがアサインされていた場合、transformのweightによって向く優先順位を設定します。  
(全部１の場合はtransformの平均値をとります)

## **使用例**
<a href="https://gyazo.com/aa71b80ef2cd79567f692318c4356bc8"><img src="https://i.gyazo.com/aa71b80ef2cd79567f692318c4356bc8.gif" alt="Image from Gyazo" width="500"/></a>  
・cubeにaim constraintをアタッチして、動くSphereの間を見続けます。
### inspectorの見方
<a href="https://gyazo.com/d36e55cd59a95ed43ec01189aa9ee01b"><img src="https://i.gyazo.com/d36e55cd59a95ed43ec01189aa9ee01b.png" alt="Image from Gyazo" width="270.4"/></a>  
source内のtransformに向かせたいオブジェクトをアサインします。  
weightの値を調整すると高い方に優先的に向きます。  

***

# 二日目　buoyancy effector 2D
・buoyancy effector 2Dはアタッチしたオブジェクトに対し、水中内の物理挙動をさせるcomponentです。    
・Density(密度)よりMass(Objectの重さ)が大きいものは沈み、小さいものは浮く挙動をします。  
**※注意！：このcomponentをアタッチしたオブジェクトには*Colliderのアタッチ*と*UsedByEffectorのチェック*が必須です！**  

## **使用例**
<a href="https://gyazo.com/1fc6342b05adbc6a99a489cd80d2e7d0"><img src="https://i.gyazo.com/1fc6342b05adbc6a99a489cd80d2e7d0.gif" alt="Image from Gyazo" width="500"/></a>  
・cubeにaim constraintをアタッチして、動くSphereの間を見続けます。
### inspectorの見方
<a href="https://gyazo.com/d36e55cd59a95ed43ec01189aa9ee01b"><img src="https://i.gyazo.com/d36e55cd59a95ed43ec01189aa9ee01b.png" alt="Image from Gyazo" width="270.4"/></a>  
source内のtransformに向かせたいオブジェクトをアサインします。  
weightの値を調整すると高い方に優先的に向きます。
