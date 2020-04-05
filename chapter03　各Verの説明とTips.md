
<br />
<br />
<br />

# ver0src
* C言語版とHaskell版を織り交ぜて書く。  
* パッケージFSharp.Dataをインストールして、型プロバイダを使う。  
* パッケージFSharpPlusをインストールして、Lensを使う。  

<br />

# ver1src
* ver0srcをベースに、C#を加える。  

<br />
<br />
<br />

# Tips
## Lens
Lensとは、タプルやリストやレコードに対しgetterやsetterを提供するものである。  
* ver0srcでは、タプルに対してLensを使って、リストではなく配列を使うようにする。  
* ver1srcでは、使用しなかった。  

<br />
<br />

## 大域脱出
C言語は`return`を使って、どこでも大域脱出できる。  
* ver0srcでは`if`の入れ子と`match`で対応する。  
* ver1srcでは、C#には`return`があるので、それで対応する。  

<br />
<br />

## `break`と`continue`
F#には`break`や`continue`がない。以下を参考にした。  
* 参考記事（新しいタブで開いてください）  
<a href="https://qiita.com/vain0x/items/ddef84e3959dffe6a88d" target="_blank">break可能なループを書こう - 関数型プログラミングのテクニック - Qiita</a>  
* ver1srcでは、C#には`break`や`continue`があるので、それで対応する。  

<br />
<br />

## C#について
* F#からコールするために、静的メソッドに設定している。  
* 参照透過性を維持するために、クラスは、readonly以外のメンバ変数を持っていない。  
* 静的クラスに設定している。  

<br />
<br />
<br />
