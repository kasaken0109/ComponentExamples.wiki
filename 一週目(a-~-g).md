# 一日目　Aim Constrainer
・Aim Constrainerはアタッチしたオブジェクトに対し、source内のtransformを向くようにするcomponentです。  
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

# 二日目　Buoyancy Effector 2D
・Buoyancy Effector 2Dはアタッチしたオブジェクトに対し、水中内の物理挙動をさせるcomponentです。    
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

***
# 三日目　Cloth
・Clothはアタッチしたオブジェクトに対し、布の挙動させるcomponentです。    
・簡易的に布の実装が出来ます。

## **使用例**
<a href="https://gyazo.com/c7a627dfafb766410cb3deada0fa16a0"><img src="https://i.gyazo.com/c7a627dfafb766410cb3deada0fa16a0.gif" alt="Image from Gyazo" width="500"/></a>  
・PlaneにClothコンポーネントをアタッチしてinspector上のUse Gravity にチェックを入れると落下する布の表現をしています。  
### inspectorの見方
<a href="https://gyazo.com/7247ee1aa35e8f0efa0eb30278b39231"><img src="https://i.gyazo.com/7247ee1aa35e8f0efa0eb30278b39231.png" alt="Image from Gyazo" width="260.8"/></a>  
Use Gravity : 布に重力を適用するか設定します  
Sphere Colliers : 布と衝突するオブジェクトのコライダーを設定します  
**※注意！：Sphere CollidersかCapsule Collidersのサイズがどちらも0だとどこにも衝突しません！**   
## **出来そうなこと**
・キャラクターに付けるマントの簡易的な実装  
・旗の作成

***
# 四日目　DropDown
・DropDownはコンポーネントはアタッチしたUIオブジェクトに対し、ドロップダウン(クリックをすると選択肢が出てくる)の機能を付与するcomponentです。  
・UIのDropDown作成時にデフォルトでついてくるコンポーネントなので基本的にはGameObject→UI→DropDownで作成すると使いやすいです。      
<a href="https://gyazo.com/4e154e58a2d0c6663aebbcd831bd1430"><img src="https://i.gyazo.com/4e154e58a2d0c6663aebbcd831bd1430.png" alt="Image from Gyazo" width="240.8"/></a>  
## **使用例**
<a href="https://gyazo.com/7e18e339ac9d9b8ba78421c84a3dcfc2"><img src="https://i.gyazo.com/7e18e339ac9d9b8ba78421c84a3dcfc2.gif" alt="Image from Gyazo" width="500"/></a>  
・ゲーム内で難易度調整に使用しています。(ここでは生成される敵(Cube)の数が増える)
### inspectorの見方
<a href="https://gyazo.com/bd945a2a85331d120b27896fe109ae2f"><img src="https://i.gyazo.com/bd945a2a85331d120b27896fe109ae2f.png" alt="Image from Gyazo" width="258.4"/></a>  
今回は設定できる要素が多いので重要なものだけ説明します。  
Options: 選択肢のテキスト、画像を変更出来ます。  
On Value Changed: 選択肢が選ばれた(ボタンを押された)時に呼ばれる関数を設定します。  
詳しいスクリプトでの実装は[こちら](https://github.com/kasaken0109/ComponentExamples/blob/master/Assets/Scripts/DropDownController.cs)を参考にしてください！
## **出来そうなこと**
・ゲームの難易度設定  
***
# 五日目　EventTrigger
・EventTriggerはコンポーネントはアタッチしたUIオブジェクトに対し、マウスで一定の動きをしたとき(マウスカーソルを当てる、クリックする)、  
 呼び出す関数(機能)を指定するためのcomponentです。  
・同じような機能を持つButtonよりも呼び出す条件を指定できる、条件により別々の関数を呼び出せます。　　
## **使用例**
<a href="https://gyazo.com/4c2e82c448ed3b8c7f2e481ce6174041"><img src="https://i.gyazo.com/4c2e82c448ed3b8c7f2e481ce6174041.gif" alt="Image from Gyazo" width="1110"/></a>    
## **出来そうなこと**
・UI全般  

# 六日目　FixedJoint
・FixedJointはコンポーネントはアタッチしたオブジェクトに対し、RigidBodyの付いたオブジェクトを固定させることが出来るコンポーネントです。　　
## **使用例**
<a href="https://gyazo.com/895a85446950d4d8250f0e40e95ef258"><img src="https://i.gyazo.com/895a85446950d4d8250f0e40e95ef258.gif" alt="Image from Gyazo" width="1112.5"/></a>      
## **出来そうなこと**
・UFOキャッチヤー  
[ここ](http://127.0.0.1:8887/Builds/)でUFOキャッチャーを遊べます！  

# 七日目　Grid Layout Group
・Grid Layout Groupはコンポーネントはアタッチしたオブジェクトに対し、子オブジェクトの整列位置を固定させることが出来るコンポーネントです。　　
## **使用例**
<a href="https://gyazo.com/f858bdd046607ae140b8881e84cd4963"><img src="https://i.gyazo.com/f858bdd046607ae140b8881e84cd4963.png" alt="Image from Gyazo" width="704.8"/></a>  
CanvasにGrid Layout GroupをアタッチしてボタンUIをCanvasの子オブジェクトにするとボタンUIを位置調整せずに整列できます！  
<a href="https://gyazo.com/82466f9af2a270cd1b1e736e3aa67c27"><img src="https://i.gyazo.com/82466f9af2a270cd1b1e736e3aa67c27.png" alt="Image from Gyazo" width="257.6"/></a>  
・Cell Sizeは子オブジェクトの大きさを、Spacingは間隔を、ChildAlignmentは子オブジェクトの全体の位置を調整します！
## **出来そうなこと**
・カードゲーム   
