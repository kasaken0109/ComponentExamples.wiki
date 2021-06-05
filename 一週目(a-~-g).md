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

## **出来そうなこと**
・ボスに複数のプレイヤーの中心を見させることが出来る！    

***

# 二日目　buoyancy effector 2D
・buoyancy effector 2Dはアタッチしたオブジェクトに対し、水中内の物理挙動をさせるcomponentです。    
・Density(密度)よりMass(Objectの重さ)が大きいものは沈み、小さいものは浮く挙動をします。  
**※注意！：このcomponentをアタッチしたオブジェクトには*Colliderのアタッチ*と*UsedByEffectorのチェック*が必須です！**  

## **使用例**
<a href="https://gyazo.com/1fc6342b05adbc6a99a489cd80d2e7d0"><img src="https://i.gyazo.com/1fc6342b05adbc6a99a489cd80d2e7d0.gif" alt="Image from Gyazo" width="500"/></a>  
・cubeにaim constraintをアタッチして、動くSphereの間を見続けます。
### inspectorの見方
<a href="https://gyazo.com/00ca5f9f548bab00e1e6e141fd39adc3"><img src="https://i.gyazo.com/00ca5f9f548bab00e1e6e141fd39adc3.png" alt="Image from Gyazo" width="258.4"/></a>  
Use Collider Mask : レイヤーの種類によって効果を適用するかどうか決めます  
Collider Mask : 効果を受けるレイヤーの種類を決めます  
Density : 水面の密度を決定します(水は１，海水は2位を目安に設定すると現実に近い挙動を取ります)  
Surface Level : 効果を適用する水面の高さを設定します(水面の高さ以上には効果が適用されない)  
Damping : Linearは数値が高いほど移動速度に制限を、Angularは数値が高いほど回転速度に制限をかけます  
Flow : Angleは力を加えられる角度、Magnitudeは流れの大きさ、Variationは力の大きさにばらつきを生じさせます  
  
## **出来そうなこと**
・2Dスクロールの水中ステージの実装！  