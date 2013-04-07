### 1. Is this free?
Yes, this is basically freeware, but we sell packages in some events.
Redistribution rule.

* You are not allowed to change the binary of Apricot and redistribute or reprint it. You are allowed to redistribute or reprint Apricot without any change on the binary. In that case you must package your distribution in a way users can identify it as a different package from the original package.
* You cannot redistribute any alpha or beta versions of Apricot binary. It is allowed to create your own Apricot characters and distribute them together with Apricot.exe file. In this case, delete the Cache folder (if it exists), copy and past Apricot.exe.config and Storage.sdf from the original archive to reset settings before distribution.

### 2. Installation
.NET Frameword 4 or later is necessary to run Apricot 5.0 or later. Please install from the following link. You can also get these components via Windows Update.

Microsoft .NET Framework 4:  
[.NET Framework 4](http://www.microsoft.com/downloads/details.aspx?familyid=0A391ABD-25C1-4FC0-919F-B21F31AB88B7&displaylang=ja)

Then, double click Apricot.exe to launch the app.
If you see any problem while launching the app, please check Trace.log file in the folder where Apricot.exe exists, and send the content of the log to us.

### 3. How to improve performance?
In case you are using old video cards (or GPUs) or netbooks,  you might see some frame drops during animation. Here is the tips which might help.

* Enable software rendering  
Open "Scripts" fonder which is in the folder enclosing Apricot.exe, and rename "ForceSoftwareRendering.py.tmp" to "ForceSoftwareRendering.py". The relaunch Apricot
* Disable drop shadow  
From content menu in Apricot, select "Options" and see wether there is checkmark on "Enable Dropshadow". In case it's checked, uncheck it.
* Disable Windows Aero If you are using Windows Vista or later.

### 4. How to change font family, font size, and line height?
Font, font size, and line height can be changed by editing "Apricot.exe.config" file which is found under the same folder of Apricot.exe.

1. In "Apricot.exe.config" file, find below part.   
`<add key="FontFamily" value="Tahoma" />`  
2. Change font family name from "Tahoma" to your favorite font family like below example (to Arial).  
`<add key="FontFamily" value="Arial" />`  
To change font size, find key name "FontSize" and change the value. Do the same for "LineHeight" for changing line height, and "LineLength" for the width of balloons.

### 5. How to change character?
To change character, right click on the character and open the context menu. In the context menu, select "Characters" and then pick up a name of character you want to change to.
Another way is, first open "Characters" folder under the same folder enclosing Apricot.exe first. You see folders of available characters. Pick one of these character folders and drag & drop it over the character running on the desktop.

### 6. How to add character?
Find "Characters" folder under the folder enclosing "Apricot.exe". Add you character's folder under this "Characters" folder.

####How to add character to Apricot iOS app?
1. Prepare XML file and resources (e.g. images). (Please follow Apricot Character Specification)
2. Note that path of image and sound tags in the XML file will be only file names and not including any upper directories. (<image>Images\Foo.png</image>→<image>Foo.png</image>)
3. Add XML file and resources using iTunes' File Sharing.
4. Sync.
5. Launch Apricot app and go to Settings, then change characters.

### 7. Is it OK to delete the content under "Cache" folder?
Yes. It's OK. Delete the content after when Apricot is not running.
"Cache" folder is used for caching images in RSS/Atom feed. Cached images are shown when latest headlines or key words are clicked.

### 8. 新着のヘッドラインを任意に呼び出すには？
新着のヘッドラインは、更新された時に表示される以外に任意に呼び出し表示させることも出来ます。
方法は、キャラクターを右クリックし「新しい情報の取得」(日本語環境の場合。それ以外はUpdate)を選択し、しばらくすると(RSS/Atomファイルの取得が完了すると)新着のヘッドラインが表示されます。

### 9. RSS/Atomフィードの取得先を追加するには？
OPML形式で記述されているSubscriptions.opml(デフォルト時)ファイルを編集して、取得先を追加、または削除することが出来ます。

### 10. Windows起動時にApricotを起動するには？
WindowsのスタートメニューにあるスタートアップフォルダにApricot.exeのショートカットを追加すると出来ます。

### 11. 一時的に非表示にするには？
Ctrlキーを押しながらF9を押すと非表示になります。もう一度同じ操作をすると表示されます。

### 12. キャラクターを反転するには？
Ctrlキーを押しながらキャラクターを左方向に動かすと、反転(ミラーリング)できます。戻すときは、Ctrlキーを押しながらキャラクターを右方向に動かします。

### 13. 過去に取得したエントリを全文検索するには？
クリップボードに検索したい文字列をコピーするなどします。次にコピーした文字がバルーンにリンクとなって表示されます。このリンクをクリックし詳細表示(インスペクタ)にします。インスペクタのコピーした文字のリンクをクリックすると検索が開始されます。

### 14. 関連エントリを表示するには？
新着のエントリの一覧がバルーンに表示されている状態で、一覧からエントリのタイトルをクリックし詳細表示(インスペクタ)にします。インスペクタのエントリのタイトルの横に赤色で「+<数字>」と表示されている場合、関連エントリがあることを示しています。
関連エントリがある場合は、インスペクタのエントリのタイトルをCtrlキーを押しながらクリックすると、新たなに関連エントリの一覧が表示されます。

### 15. 言葉を覚えさせるには？
1. クリップボードに覚えさせたい言葉をコピーするなどします。次にコピーした文字がバルーンにリンクとなって表示されます。このリンクをクリックし詳細表示(インスペクタ)にします。インスペクタのコピーした文字のリンクをCtrlキーを押しながらクリックします。
2. 言葉の意味を問うバルーンが表示されていることを確認します。
3. 言葉の意味の一覧から適当と思われるものをCtrlキーを押しながら選択すると言葉を覚えさせることが出来ます。(覚えたものは薄く表示されるようになります。)逆に、忘れさせるには薄く表示されたものをCtrlキーを押しながら選択すと出来ます。

### 16. Gmailの新着メールを通知させるには？
Gmailの新着メールを通知させるには、Gmail用のスクリプトを実行します。

1. 「Apricot.exe」があるフォルダ内の「Script」フォルダにある「Gmail.py.tmp」を「Gmail.py」にリネームします。
2. キャラクターを右クリックして表示されるコンテキストメニューから、「Google」→「サインイン」を選択し、ユーザー名とパスワードを入力してください。

### 17. Twitterのつぶやきを通知させるには？
キャラクターを右クリックして表示されるコンテキストメニューから、「Twitter」→「サインイン」を選択し、あとは表示される指示に従ってください。