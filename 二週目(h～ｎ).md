# 一日目　Hinge Joint
・Hinge Jointはアタッチしたオブジェクトに対し、特定の場所で接続が出来るcomponentです。  
・モードを変更するとばねのような挙動をさせたりすることが出来ます。

## **使用例**
落ちてきたボールを跳ね返すオブジェクトを作りました。
<a href="https://gyazo.com/2c96d921ac958d70968c16b2e165aae4"><img src="https://i.gyazo.com/2c96d921ac958d70968c16b2e165aae4.gif" alt="Image from Gyazo" width="500"/></a>    
・cube(動かさない方)にHinge Jointをアタッチして、接続する点(Anchor)、回転させる軸(Axis)を指定します。  
<a href="https://gyazo.com/2b95e760a572f6224dc77a2378a097d4"><img src="https://i.gyazo.com/2b95e760a572f6224dc77a2378a097d4.png" alt="Image from Gyazo" width="273.6"/></a>
## **出来そうなこと**
・ピンボールゲームの実装！    

***
# 二日目　Input Field
・Input FieldはアタッチしたUIオブジェクトに対し、プレイヤーにテキストを入力させることが出来る機能を追加するcomponentです。  

## **使用例**
プレイヤーの名前を入力させてその名前を画面上部に表示します。  
<a href="https://gyazo.com/0d650df794258b654f9eb49229774edf"><img src="https://i.gyazo.com/0d650df794258b654f9eb49229774edf.gif" alt="Image from Gyazo" width="500"/></a>    

・On Value Changedでは入力されたテキストの値が変わったときに呼ばれる関数を指定できます。  
・On End Editでは入力後エンターキーを押したときに呼ばれる関数を指定出来ます。  
<a href="https://gyazo.com/bb5fb45ba85d916e3e34ffecbf531d94"><img src="https://i.gyazo.com/bb5fb45ba85d916e3e34ffecbf531d94.png" alt="Image from Gyazo" width="265.6"/></a>  
・スクリプトは[こちら](https://github.com/kasaken0109/ComponentExamples/blob/main/Assets/InputManager.cs)から
## **出来そうなこと**
・キャラクリエイトの一部の実装！

***
# 三日目　Line Renderer
・Line Rendererはアタッチしたオブジェクトに対し、線を描画出来る機能を追加するcomponentです。  

## **使用例**
線の頂点の数を入力させてその線を表示します。  
<a href="https://gyazo.com/c1190c632c2e19722ff34853d2574a22"><img src="https://i.gyazo.com/c1190c632c2e19722ff34853d2574a22.gif" alt="Image from Gyazo" width="1092.5"/></a>      

## **出来そうなこと**
・パズルゲームの一部の機能の実装！  

***

# 四日目　Mask
・Mask はアタッチしたImageオブジェクトに対し、Imageの形状で形を隠すことが出来る機能を追加するcomponentです。  

## **使用例**
アニメーションでたまにある演出を作成出来ます。  
<a href="https://gyazo.com/42b602a98e78c13b2a33a130234b76c5"><img src="https://i.gyazo.com/42b602a98e78c13b2a33a130234b76c5.gif" alt="Image from Gyazo" width="500"/></a>    

<a href="https://gyazo.com/f92226c1e1ff0eb4d8b70e628f0bd511"><img src="https://i.gyazo.com/f92226c1e1ff0eb4d8b70e628f0bd511.png" alt="Image from Gyazo" width="188"/></a>  
・上の図のように切り取りたいImage Componentアタッチ済みのオブジェクトをMask追加済みのImage Componentアタッチ済みのオブジェクトの  
 子オブジェクトにする必要があります
## **出来そうなこと**
・カードゲームのカードイラストの枠修正！

***

# 五日目　Nav Mesh Agent
・Nav Mesh Agent はアタッチしたオブジェクトに対し、障害物の間の経路を縫って移動させる機能を追加するcomponentです。  

## **使用例**
敵にプレイヤーを追いかけさせます。  
<a href="https://gyazo.com/dbfe2d90b88d0f01596eba45491d2df2"><img src="https://i.gyazo.com/dbfe2d90b88d0f01596eba45491d2df2.gif" alt="Image from Gyazo" width="500"/></a>    
 
１．障害物にしたいオブジェクト、床となるオブジェクトをinspectorからNavigation Staticに設定します  
2.Window→AI→NavigationでBakeタブでBakeします  
3.スクリプト内でSetDestinationメソッドを使い。目標地点をプレイヤーにして完了です
## **出来そうなこと**
・敵の徘徊処理！

***

# 六日目　Outline
・Outline はTextやImageオブジェクトに対し、輪郭機能を追加するcomponentです。  

## **使用例**
文字を目立たせます  
<a href="https://gyazo.com/21692b97b44f1a875dd1731e5bc8e031"><img src="https://i.gyazo.com/21692b97b44f1a875dd1731e5bc8e031.png" alt="Image from Gyazo" width="500"/></a>    
 
<a href="https://gyazo.com/b195b773ac3fd1a302705540b3ad1461"><img src="https://i.gyazo.com/b195b773ac3fd1a302705540b3ad1461.png" alt="Image from Gyazo" width="268.8"/></a>  
・inspector上で輪郭を投影する位置(Effect Distance)、色などを指定できます
## **出来そうなこと**
・Imageテキストの加工！

***

# 七日目　Point Effector 2D
・Point Effector 2D は力を加えるcomponentです。  
・Colliderの範囲に効果が適用されます！
**注意：効果を発生させるオブジェクトにはColliderが必要でIsTrigger、UsedByEffectorにチェックが必要です！**  

## **使用例**
重力地点を発生させます  
<a href="https://gyazo.com/9efdb8b82ba9102f3bd24d4c4d413e37"><img src="https://i.gyazo.com/9efdb8b82ba9102f3bd24d4c4d413e37.gif" alt="Image from Gyazo" width="500"/></a>    
 
<a href="https://gyazo.com/9c770761dc5b410ed1dd83e9ea580382"><img src="https://i.gyazo.com/9c770761dc5b410ed1dd83e9ea580382.png" alt="Image from Gyazo" width="264"/></a>  
・Force Magnitudeは正だと反発力、負だと引力を発生させます  
## **出来そうなこと**
・一定範囲内に近寄るとコインが集まる機能の実装！
