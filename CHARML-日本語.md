### 概要
Apricot でキャラクターを作るためのキャラクター記述言語、CHARML (Character Markup Language)の仕様をまとめてみました。キャラクターを作成する際の手助けとなれば幸いです。尚、この仕様は下記のApricotのプラットフォームとバージョンに対応するものです。  

* Apricot for Windows (6.8以上)
* Apricot for Windows Store (1.7以上)
* Apricot for iOS (2.1.1以上)

Apricotのスクリプトは全てXMLで記述されています。このスクリプトで使用できるタグは、現在7個あります。

* script
* character
* sequence
* message
* motion
* image
* sound

### scriptタグ

`<script>
...(省略)...
</script>`

ルートタグです。必ず必要なものです。

(執筆中...)

### characterタグ

`<script>
<character name="アプリコたん" width="240" height="320">
...(省略)...
</character>
</script>`