# メモ
DCCツールアセットのメタデータ管理に関するメモ。

### 背景
DCCツールのアセット（MaxやMayaシーンファイルなどのバイナリデータ）用に  
様々な情報を格納したメタデータを使用したい。

**例えば下記のような情報**

* ビューポートサムネイル画像（静止画/GIFとか）
* 特定ツールの実行結果（エラーチェッカーの最終実行日付や結果とか）
* 外部からシーンファイルを開かずに収集したい情報など（シーン内情報とか）

**考慮したい点**

* 元ファイルのリネームでメタデータとの関連性が簡単に破たんしないこと
* バージョン管理システムでも管理しやすいこと（追加漏れとか）

### 検討手段
**画像ファイルのメタデータ操作**

* [フォルダにExif情報を表示させる | Blog](http://piton.2702m.com/?eid=828)
* [pythonのpyexiv2でExifをごにょごにょする - BlankTar](http://blanktar.jp/blog/2014/02/python-pyexiv2.html)
* [画像のExif情報を取得する、設定する: .NET Tips: C#, VB.NET](http://dobon.net/vb/dotnet/graphics/getexifinfo.html)

**XMLファイルに画像を埋め込む**

* [Xmlファイルにリソースファイルを埋め込む – astel-labs.net](http://astel-labs.net/blog/diary/2010/07/100721-1.html)
* [C#でXMLを扱う時のメモ - C#は電気羊の夢を見るか？（引っ越し中）](http://t01a.dtiblog.com/?i&no=153)

**SQLiteに画像ファイルを格納する**
* [PythonでSQLiteに画像ファイルを出し入れ - Fioの素敵な日々](http://fio.hatenablog.com/entry/20081116/p1)
* [SQLiteのBLOB配列内に画像データを格納する方法 | ひとつ前のダンジョンでレベル上げ](http://maeleve.jugem.jp/?eid=19&pagenum=1)

