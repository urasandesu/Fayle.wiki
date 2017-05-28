# GUI どうするの？ってテスト
関心がある入力値、ちょっとのソース コード修正ですぐ出力順序変わっちゃうので、いっそのこと unordered にして、人間が見て判別がつくものをキーにしておくのが良さげ。人間が見て判別がつくものってことは GUI を考えると決まりそう。キーの候補として挙げられるのは、以下の 3 つ：
* [各変数の内容](#variable_watch)
* [ソース コード（条件式）の遷移](#condition_transition)
* [到達点と関心がある入力値](#reaching_point_and_interesting_input)



## <a name="variable_watch"> 各変数の内容
[Alive](https://joshvarty.wordpress.com/2015/05/11/introducing-alive/) とか、[OzCode](http://www.kekyo.net/2016/03/28/5731) みたいなのをイメージ。  
→Alive みたいな、単に各変数の内容を順を追ってダンプするのだと、結局その値だとどこに進むのかを人間が判断する必要がある。OzCode の条件式分岐色付けみたいな機能が、デバッグ セッションに入らずに使えるのが良い。  
→ボツ。



## <a name="condition_transition"> ソース コード（条件式）の遷移
変数の内容出すより、条件式の遷移見せるべきじゃない？例えば、分岐の直前の式、とか。  
→式レベルの IL へのマッピングは、[Roslyn 使っても現状は無理](https://github.com/dotnet/roslyn/issues/5236)。IL から逆コンパイルしようにも、式によっては最適化がかかっちゃうので<sup>[1](#footnote1)</sup>、見た目が変わっちゃう。  
→ボツ。



## <a name="reaching_point_and_interesting_input"> 到達点と関心がある入力値
ソース コードとのマッピングで今出せるのは、PDB にある文レベルの情報のみ。  
→そうすると、デバッグ時の例外ヘルパーみたく、到達点（PDB の情報レベル）にツール チップぽいの出して、そこに関心がある入力値をべろべろと並べるのが現実的。

例：正常系到達点に複数の関心がある入力値  
[[Images/ja$GUI/01.ReachingPointAndInterestingInput_Normal.png]]

例：異常系到達点に複数の関心がある入力値  
[[Images/ja$GUI/02.ReachingPointAndInterestingInput_Exception.png]]

この GUI を表現するのに必要になるものって考えると、関心がある入力値はもうあるので、到達点が引き出せる何某が必要になる。  
→経路を丸ごと持たせるのがわかりやすそう。



# GUI を実現するにあたって参考になりそうなプロジェクト
* [Alive](https://joshvarty.wordpress.com/2015/05/11/introducing-alive/)  
  今は MS に吸収されちゃって公開されてない・・・orz
* [OzCode](https://oz-code.com/)  
  デバッグ時特化。クローズド ソースだけど、魅せ方の参考にはできそう。
* [Instant](https://github.com/ermau/Instant)  
  "Evaluate Method" のメニュー選択でモーダル ダイアログに結果が表示される形式。OSS なのは良いけど使いづらい・・・。
* [VSSDK-Extensibility-Samples](https://github.com/Microsoft/VSSDK-Extensibility-Samples)  
  MS 公式の VSIX サンプル集。
  * [Intra-Text Adornment Sample](https://github.com/Microsoft/VSSDK-Extensibility-Samples/blob/master/Intra-text_Adornment/Readme.md)  
    エディター内に役に立つ情報表示させておくサンプル。
  * [Typing Speed Meter Sample](https://github.com/Microsoft/VSSDK-Extensibility-Samples/blob/master/Typing_Speed_Meter/Readme.md)  
    タイピング速度を表示するよ。ユーザーの入力をトリガーに別の UI 変化させる、って観点で使えそう。
  * [LightBulb API Sample](https://github.com/Microsoft/VSSDK-Extensibility-Samples/blob/master/LightBulb/Readme.md)  
    ﾋﾟｺｰﾝ!ってやつ。操作的には 1 クッション置いちゃうから、考えてる UI とは違うけど、コード上にポップアップ的にオーバーレイする参考にはなりそう。
* [ImageComments (a Visual Studio Extension)](https://github.com/lukesdm/image-comments)  
  ドキュメント コメント内にあるファイル パスを解析し、画像を表示してくれる VSIX。行間にオブジェクトを表示する参考に。





---
1. <a name="footnote1" />例えば、`int[] v` だった時、`v.Length > 0 && ...` は、`v.Length != 0 && ...` に最適化される。配列の長さが負数になることはあり得ないので。
