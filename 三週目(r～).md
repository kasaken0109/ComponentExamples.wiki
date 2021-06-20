# 一日目　Reflection Probe
・Reflection Probeはアタッチしたオブジェクトに対し、鏡のような反射が出来る機能を追加するcomponentです。  
## **使用例**
鏡面反射する床を作成する。  
<a href="https://gyazo.com/af6c9022d1cf0891a86344d7b1102f88"><img src="https://i.gyazo.com/af6c9022d1cf0891a86344d7b1102f88.gif" alt="Image from Gyazo" width="500"/></a>      
1.空のゲームオブジェクトにこのComponentを追加し、TypeをRealtimeに変更する  
2.下記のようにMirror Materialを作成する   
<a href="https://gyazo.com/3319eab366a508e0556221dd5c4f9213"><img src="https://i.gyazo.com/3319eab366a508e0556221dd5c4f9213.png" alt="Image from Gyazo" width="292.8"/></a>  
3.1のオブジェクトに[この](https://github.com/kasaken0109/ComponentExamples/blob/master/Assets/ReflectionController.cs)スクリプトをアタッチする    
## **出来そうなこと**
・鏡の実装！    

***
# 二日目　Slider
・SliderはアタッチしたUIオブジェクトに対し、プレイヤーが値を調整することが出来る機能を追加するcomponentです。  
## **使用例**
Sliderの値によってCubeの大きさを変える。  
<a href="https://gyazo.com/f0e01abc6dcf223914a6dbb00fcd1c3d"><img src="https://i.gyazo.com/f0e01abc6dcf223914a6dbb00fcd1c3d.gif" alt="Image from Gyazo" width="500"/></a>  
[EventTrigger](https://github.com/kasaken0109/ComponentExamples/wiki/%E4%B8%80%E9%80%B1%E7%9B%AE(a-~-g)#%E4%BA%94%E6%97%A5%E7%9B%AEeventtrigger)と同様に  値が変わったときに呼び出す関数をinspectorから設定しています。  
Minvalueを0.5にすることでScaleが1より小さくならないようにしました。  
## **出来そうなこと**
・鏡の実装！

***
# 三日目　Trial Renderer
・Trial Rendererはオブジェクトに対し、軌跡を表示する機能を追加するcomponentです。  
## **使用例**
<a href="https://gyazo.com/0c776b51346fc613b4b5fcc191576104"><img src="https://i.gyazo.com/0c776b51346fc613b4b5fcc191576104.gif" alt="Image from Gyazo" width="500"/></a>  
Playerの移動した後を一定時間表示する    
<a href="https://gyazo.com/8e35a9d5211a5e9dff39060d27f0f2a0"><img src="https://i.gyazo.com/8e35a9d5211a5e9dff39060d27f0f2a0.png" alt="Image from Gyazo" width="304"/></a>  
・Timeで軌跡が残る時間を調整し、太さをinspecter上部のグラフを調整して、徐々に細くなっていく軌跡を作成できます。  
・Materialはエフェクトによく使うDefault Particleを使用しました。  
## **出来そうなこと**
・痕跡の実装！      