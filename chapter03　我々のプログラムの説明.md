
<br />
<br />
<br />

# ver0src
* C言語版とHaskell版を織り交ぜて書く。  
* パッケージFSharp.Dataをインストールして、型プロバイダを使う。  
* パッケージFSharpPlusをインストールして、Lensを使う。  

<br />
<br />
<br />

# Tips
## Lens
Lensとは、タプルやリストやレコードに対しgetterやsetterを提供するものである。  
* ver0srcでは、タプルに対してLensを使って、リストではなく配列を使うようにする。  

<br />
<br />

## 大域脱出
C言語は`return`文を使って、どこでも大域脱出できる。  
* ver0srcでは`if`の入れ子と`match`で対応する。  

<br />
<br />

## `break`と`continue`
F#には`break`や`continue`がない。以下を参考にした。  
* 参考記事（新しいタブで開いてください）  
<a href="https://qiita.com/vain0x/items/ddef84e3959dffe6a88d" target="_blank">break可能なループを書こう - 関数型プログラミングのテクニック - Qiita</a>  

<br />
<br />
<br />
