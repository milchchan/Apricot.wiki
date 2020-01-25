### 概要
Apricot でキャラクターを作るためのキャラクター記述言語、CHARML (Character Markup Language)の仕様について記述しています(CHARMLはキャラメルと読みます) 。 
尚、この仕様は下記のApricotのプラットフォームとバージョンに対応するものです。  

* Apricot for Windows (6.8以上)
* Apricot for Windows Store (1.7以上)
* Apricot for iOS (2.1.1以上)

Apricotのスクリプトは全てXMLで記述します。なので、HTMLを編集するように記述することが出来ます。このスクリプトで使用できるタグは、現在8個あります。

* script
* character
* sequence
* message
* break
* motion
* image
* sound

### scriptタグ

`<script>
...(省略)...
</script>`

ルートタグです。必ず必要なものです。

### characterタグ

    <script>
      <character name="アプリコたん" width="240" height="320">
      ...(省略)...
      </character>
    </script>

キャラクターを定義します。1個以上必要です。親要素はscriptタグです。  
キャラクターを複数表示させる場合は、キャラクター分のcharacterタグを用意します。  

**name属性:** キャラクターの名前を設定します。  
**x属性:** キャラクターを表示するX座標上の位置を設定します。(省略可)  
**y属性:** キャラクターを表示するY座標上の位置を設定します。(省略可)  
**width属性:** キャラクターを表示するための横幅を設定します。  
**height属性:** キャラクターを表示するための高さを設定します。  
**origin-x属性:** キャラクターを表示するX座標の原点の位置を設定します。デフォルト値は0です。(省略可)  
**origin-y属性:** キャラクターを表示するY座標の原点の位置を設定します。デフォルト値は0です。(省略可)  

**バルーンの表示位置の調整方法**

バルーンのx座標上の位置は、(width属性の値 - origin-x属性の値) / 2になります。  
バルーンのy座標上の位置は、origin-y属性の値と後述するimageタグのy属性の値から決定されます。バルーンのy座標の位置を50ピクセル下へ移動させる場合は、origin-y属性に50を設定し、全てのimageタグのy属性の値から50を引いた値にします。  

![バルーンの表示位置](http://www.kawatan.net/wp-content/uploads/Apricot-CHARML.png)

### sequenceタグ

    <script>
      <character name="アプリコたん" width="240" height="320">
        <sequence name="Blink>
          ...(省略)...
        </sequence>
        <sequence name="Idle">
          <sequence name="Blink" />
        </sequence>
      <character>
    </script>

sequenceタグは、キャラクターの動作の集合を記述します。また、sequenceタグの名前毎に状態をもつことも出来ます。  
name属性はシークエンスの名前を表します。複数同じ名前がある場合は、ランダムに呼び出すシークエンスが決定されます。  
state属性は状態を表します。この状態を表す値は呼び出された場所に限らず機能し、シークエンスの名前と一致する状態のシークエンスを実行します。一致しない場合は、state属性が未指定のシークエンスを実行します。  
sequenceタグの名前親要素はcharacterタグ、またはsequenceタグです。  
sequenceタグはネストすることも出来ます。sequenceタグがネストされた状態で空要素の場合は、指定されたsequenceタグを呼び出します。state属性を指定すると設定された状態で状態遷移します。指定がない場合は現在の状態を維持します。  
上記の例では、Idle状態の時に、name属性の値がBlinkのsequenceを呼び出します。  

**name属性:** シークエンスの名前です。sequenceタグ内にタグを含む場合は、シークエンスの名前を設定します。Apricotで予約されているname属性の値についてついては、Apricotのイベントの種類を参照して下さい。  
タグが空要素の場合は、呼び出すシークエンスの名前を指定します。  
**state属性:** タグが空要素の場合は、状態を設定します。sequenceタグ内にタグを含む場合は、タグが空要素時で呼び出しの際に設定した stateの文字列にマッチした場合にsequenceが実行されます。マッチしない場合は、stateが空のものが実行されます。state属性には正 規表現が使えます。

    <sequence name="Activate">
      <sequence name="Apricotan.Talk" state="デレ\d">
        <sequence name="Apricotan.Talk" state="ツン1">
          <message>べっ、別に{キャラクター}なんか好きじゃないなの！</message>
          <sequence name="Apricotan.Shy" />
        </sequence>
        <sequence name="Apricotan.Talk" state="ツン1" />
      </sequence>
      <sequence name="Apricotan.Talk" state="ツン1">
        <sequence name="Apricotan.Talk" state="ツン2">
          <message>べっ、別に{キャラクター}なんか好きじゃないなのっ！</message>
          <sequence name="Apricotan.Anger" />
        </sequence>
        <sequence name="Apricotan.Talk" state="ツン2" />
      </sequence>
      <sequence name="Apricotan.Talk" state="ツン2">
        <message>べっ、別に{キャラクター}なんか好きじゃないなのっ！</message>
        <sequence name="Apricotan.Anger" />
      </sequence>
      <sequence name="Apricotan.Talk" />
    </sequence>

上記の例では、Apricotan.Talkシークエンスの状態(state)が「デレ1」、「デレ2」、「ツン1」、「ツン2」という4つある場合を想定しています。  
Apricotan.Talkシークエンスの状態が「デレ1」または「デレ2」の場合に、このsequenceタグが実行されると「デ レ\d」のシークエンスを実行後、「ツン1」に状態が遷移します。「ツン1」の場合は、「ツン1」のシークエンスを実行後、「ツン2」に状態が遷移しま す。「ツン2」の場合は「ツン2」の状態を維持します。

#### イベント

Apricotでイベントが発生すると、Apricotスクリプト内の該当するsequenceタグが呼び出されます。該当するタグとは、システムで予約済みの値とname属性の値がマッチしたものです。  

**Start**

    <sequence name="Start">
    ...(省略)...
    </script>

スクリプト開始時(プログラムの開始時やキャラクターの切り替え時)に呼び出されます。

**Stop**

    <sequence name="Stop">
    ...(省略)...
    </script>

スクリプト停止時(ユーザがコンテキストメニューの「終了」を選択した時)に呼び出されます。

**Idle**

アイドル状態の時に呼び出されます。

**Tick**

時間が変わった時に呼び出されます。

**DoubleClick**

    <sequence name="DoubleClick">
    ...(省略)...
    </script>

キャラクターがダブルクリックされた時に呼び出されます。

**DrawClipboard**

クリップボードにテキストがコピーされた時に呼び出されます。

**Learn**

単語を覚える時/忘れる時に呼び出されます。

**Alert**

    <sequence name="Alert">
      <message>新着のエントリーがあります。</message>
    </script>

RSS/Atomフィードを取得後、新着のエントリーがあった時に呼び出されます。

**Trend**

話題になっているキーワードを算出後、呼び出されます。

**Search**

検索が実行された際に呼び出されます。

**Suggest**

関連エントリを抽出した際に呼び出されます。

**Activate**

    <sequence name="Activate">
      <message>べっ、別に{人名|キャラクター}なんか好きじゃないなの</message>
    </sequence>

キャラクターが自発的に喋る時に呼び出されます。

{キャラクター}を使用すると、キャラクターの名前に置き換わります。「|」を使用して複数指定することも出来ます。{キャラクター|人名}とすると、キャラクターまたは人名のいずれかに置き換わります。  
キャラクターのように指定できる値は、下記のようになっています。

* キャラクター
* する事
* テクノロジ
* モノ
* 人を表す言葉
* 人名
* 問題
* 時間を表す言葉
* 現象
* 生物
* 症状
* 着るもの
* 組織
* 聞くもの
* 職業
* 行く所
* 見るもの
* 読むもの
* 食べ物
* 飲み物

#### 拡張イベント

スクリプトなどの機能拡張により追加されたイベントです。

##### 話しかける機能

話しかける機能に必要なsequenceタグのname属性は、Ignore/Greet/Hate/Interest/Thankの5種類です。
話しかける機能は、話しかけられた内容を解析して分類します。
分類できた場合は、Hate/Interest/Thankのいずれか一つを呼び出します。分類できなかった場合は、Ignoreを呼び出します。
状態にはユーザーが入力したテキストが設定されるので、必要であればstate属性で正規表現を使ってフィルタリングします。

**Ignore**

ユーザーが入力したテキストが分類できなかった場合に呼び出されます。

**Greet**

ユーザーが入力したテキストが挨拶に分類された場合に呼び出されます。

**Hate**

ユーザーが入力したテキストが、嫌悪感を抱くものに分類された場合 (Interestの逆)に呼び出されます。

**Interest**

ユーザーが入力したテキストが、興味を示すものに分類された場合 (Hateの逆)に呼び出されます。

**Thank**

ユーザーが入力したテキストが、感謝を示すものに分類された場合に呼び出されます。

##### 好感度に関する機能

好感度の対応に必要なsequenceタグのname属性は、Likeです。
状態には好感度(数値)が設定されるので、必要であればstate属性を使って正規表現でフィルタリングします。
尚、好感度が設定されるイベントは、開始時から設定されるわけではありませんのでご注意ください。

**Like**

    <sequence name="Like" state="^[1-9]$">
      <sequence name="追加の表情">
        <!--Apricotan.TryUnlockというsequenceに1という状態を設定します-->
        <sequence name="Apricotan.TryUnlock" state="1">
          <sequence name="Apricotan.NOP" />
        </sequence>
        <sequence name="Apricotan.TryUnlock" state="1" />
      </sequence>
      <sequence name="追加の表情" />
    </sequence>

好感度が更新された場合に呼び出されます。
ダッシュボードなどで好感度を上げることで解除できる実績名を表示するには、name属性がLikeのsequenceタグの子要素にsequenceタグを挿入し、name属性に実績名を入れます。

##### 天気に関する機能

現在の天気に対応に必要なsequenceタグのname属性は、Weatherです。
状態には現在の天気の状態が設定されるので、必要であればstate属性を使って正規表現でフィルタリングします。
尚、天気に関するイベントは、開始時から設定されるわけではありませんのでご注意ください。

**状態(State)一覧**

* Thunderstorm
* Drizzle
* Rain
* Snow
* Mist
* Smoke
* Haze
* Dust
* Fog
* Sunny
* Clear
* Cloudy
* Overcast
* Tornado
* Windy
* Hail

### messageタグ

    <message speed="50" duration="00:00:03">お前のかーちゃんCOBOLプログラマー！</message>

バルーンに表示されるテキストを設定します。親要素はsequenceタグです。

**speed属性:** メッセージスピードを設定します。単位は文字数/秒です。(デフォルト値:50)  
**duration属性:** バルーンの表示している時間をhh:mm:ss形式で指定します。デフォルト値は5秒(00:00:05)です。

### breakタグ

    <message speed="50" duration="00:00:03">お前のかーちゃん<break />COBOLプログラマー！</message>

バルーンに表示されるテキストに改行を挿入します。

### motionタグ

    <motion fps="10" z-index="1" iterations="30">
      <image x="10" y="20">Images\Apricotan-Face-02.png</image>
    </motion>

キャラクターの動きを定義します。motionタグには画像の並び順を設定します。
パラパラ漫画のコマの集まりのようなものです。
z-indexの値が同じmotionタグがある場合は、上のmotionタグから順に処理されます。
imageタグを子に持ちます。親要素はsequenceタグです。
着せ替えを使用するには、type属性を設定して下さい。

**loop属性:** Trueの時、レイヤー(z-index)が上書きされるまでループします。(省略可。省略時False。)  
**type属性:** 着せ替えを使用する場合に、着せ替えのメニューに表示する名前を設定します。(省略可)  
**fps属性:** FPS値を設定します。  
**z-index属性:** レイヤーを設定します。整数値が入ります。  
**iterations属性:** 繰り返し回数を設定します。繰り返しを設定することにより、その回数分繰り返すことが出来ます。

    <sequence name="Sample">
      <motion fps="30" z-index="1" iterations="2">
        <image>Animation01.png</image>
        <image>Animation02.png</image>
      </motion>
    </sequence>

上記のXMLは、

    <sequence name="Sample">
      <motion fps="30" z-index="1">
        <image>Animation01.png</image>
        <image>Animation02.png</image>
        <image>Animation01.png</image>
        <image>Animation02.png</image>
      </motion>
    </sequence>

と、同じ実行結果になります。

    <sequence name="Sample">
      <motion fps=>"30" z-index="1" iterations="2">
        <image>Animation01.png</image>
        <image>Animation02.png</image>
      </motion>
      <motion fps="10" z-index="1" iterations="3">
        <image>Animation02.png</image>
      </motion>
    </sequence>

待機しているように見せるには、3秒間同じ画像を表示するXMLを上記のようにfps属性とiterations属性を記述します。

### imageタグ

    <image x="10" y="20">Images\Apricotan-Face-02.png</image>

画像ファイルのパスを設定します。親要素はmotionタグです。
画像ファイルは、PNG推奨です。パスは環境に依存します。Windows版7.0以上とWindowsストアアプリでサポートされているZIP形式の場合は、ディレクトリはスラッシュ("/")で表現します。

**x属性:** 画像を表示するX座標上の位置を設定します。(省略可)  
**y属性:** 画像を表示するY座標上の位置を設定します。(省略可)  
**width属性:** 画像の幅を設定します。(省略可)  
**height属性:** 画像の高さを設定します。(省略可)  
**opacity属性:** 画像のアルファ値を0から1までで設定します。0で透明になります。1が不透明になります。(省略可)  

### soundタグ

    <sound>Sounds\alert\alert_001.wav</sound>

音声ファイルのパスを設定します。親要素はsequenceタグです。
音声ファイルは、WAVEフォーマットです。パスは環境に依存します。Windows版7.0以上とWindowsストアアプリでサポートされているZIP形式の場合は、ディレクトリはスラッシュ("/")で表現します。

![omaru](https://user-images.githubusercontent.com/246691/73124644-fa225680-3fe0-11ea-92d7-14a700ed3afe.png)
