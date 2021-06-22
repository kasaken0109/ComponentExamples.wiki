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
<a href="https://gyazo.com/3d0d6bbe7edf24b4b6e6f51a20a55dfe"><video alt="Video from Gyazo" width="500" autoplay muted loop playsinline controls><source src="https://i.gyazo.com/3d0d6bbe7edf24b4b6e6f51a20a55dfe.mp4" type="video/mp4" /></video></a>  
Playerの移動した後を一定時間表示する    
<a href="https://gyazo.com/8e35a9d5211a5e9dff39060d27f0f2a0"><img src="https://i.gyazo.com/8e35a9d5211a5e9dff39060d27f0f2a0.png" alt="Image from Gyazo" width="304"/></a>  
・Timeで軌跡が残る時間を調整し、太さをinspecter上部のグラフを調整して、徐々に細くなっていく軌跡を作成できます。  
・Materialはエフェクトによく使うDefault Particleを使用しました。  
## **出来そうなこと**
・痕跡の実装！ 

***
# 四日目　Video Player
・Video Playerはオブジェクトに対し、Videoを再生する機能を追加するcomponentです。  
## **使用例**
<a href="https://gyazo.com/69b0c24e4e969c28c0604962f74eafd3"><img src="https://i.gyazo.com/69b0c24e4e969c28c0604962f74eafd3.gif" alt="Image from Gyazo" width="500"/></a>  
動画を障害物壁面に表示する    
<a href="https://gyazo.com/85705c370702c259c3477b9244fc783b"><img src="https://i.gyazo.com/85705c370702c259c3477b9244fc783b.png" alt="Image from Gyazo" width="287.2"/></a>  
・Loopにチェックを入れ、繰り返し再生出来るようにします。    
## **動画の設定の注意**  
<a href="https://gyazo.com/e31b7c87f62b9a990a748d1ee86faaae"><img src="https://i.gyazo.com/e31b7c87f62b9a990a748d1ee86faaae.png" alt="Image from Gyazo" width="296"/></a>  
・シーン内で動画の反転などが起こってしまった場合、動画のImport settingsを変更する必要があります。  
・動画の縦反転はFlip Vertically、横反転はFlip Horizontally にチェックを入れ、その後Transcodeにチェックを入れ、変更をapplyします。
## **出来そうなこと**
・動画チュートリアルのシーン内表示！    
***
# 五日目　Wind Zone
・Wind Zoneはアタッチしたオブジェクトに対し、treeアセットに対し風のような挙動を追加するcomponentです。  
## **使用例**
<a href="https://gyazo.com/3d0d6bbe7edf24b4b6e6f51a20a55dfe"><img src="https://i.gyazo.com/3d0d6bbe7edf24b4b6e6f51a20a55dfe.gif" alt="Image from Gyazo" width="500"/></a>  
そよ風と強風の例をどちらも選べるシーンを作成した    
<a href="https://gyazo.com/39c91e540034bee80cd49d3d3cbc72b8"><img src="https://i.gyazo.com/39c91e540034bee80cd49d3d3cbc72b8.png" alt="Image from Gyazo" width="299.2"/></a>
<a href="https://gyazo.com/1038f3d7df7740b538b12eafefe398ea"><img src="https://i.gyazo.com/1038f3d7df7740b538b12eafefe398ea.png" alt="Image from Gyazo" width="296.8"/></a>    
・そよ風は上図左、強風は右図の値をinspectorに設定しました    
## **注意**    
・使用する木は[Treeエディター](https://docs.unity3d.com/ja/2018.4/Manual/class-Tree.html) で作られた木である必要があります。   
・今回使用したアセットは[こちら](https://assetstore.unity.com/packages/3d/vegetation/trees/realistic-tree-10-54724)。
## **出来そうなこと**
・ヘリコプターなどが発生させる突風の表現！    