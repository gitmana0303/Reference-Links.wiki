## EclipseでMayaPythonスクリプティング環境構築方法

#### Python
　まず、Mayaが使用しているバージョンと同じバージョンのPythonを導入します。  
　Pythonのバージョンについては下記を参考にして判別してください。  
　　[pythonのバージョン » たっきゅんのガ☆チンコ開発日記](http://takkun.nyamuuuu.net/blog2/archives/2705)

　また、Pythonの導入については下記を参考にしてください。  
　　[Pythonのダウンロード - 開発の覚書](http://www.brainchild.co.jp/blog/develop/2010/08/python-download.html)

#### Eclipse
　Eclipseを導入します。既に導入済みであればPyDevの導入へ。  
　ここでは簡単に日本語Eclipse環境が構築できる Pleiades All in One を利用します。  
　
　[Pleiades - Eclipse プラグイン日本語化プラグイン | MergeDoc Project](http://mergedoc.sourceforge.jp/)
![01](https://lh3.googleusercontent.com/-tk5gZ4-hpP8/Uj1KbkM50bI/AAAAAAAADPw/Iq6QX5hMwUw/w576-h292-no/01.jpg)

　上記サイトから任意のパッケージを入手します。（ここでは最新のEclipse 4.2.0 Junoを使用）  
　今回はPythonの開発だけを目的としていますので「Platform」のJREありを入手します。（OSに合わせて32/64bitを選択）
![02](https://lh3.googleusercontent.com/-5lJCXBsxAiE/Uj1KbhfgjVI/AAAAAAAADP0/8zuQmZ3v20E/w496-h148-no/02.jpg)

　ダウンロードしたZIPファイルを解凍し、Eclipse.exeが格納されているeclipseフォルダを任意の場所に移動させます。  
　ここでは C:\Program Files\eclipse と配置しました。  
![03](https://lh5.googleusercontent.com/-0jXVzz-x9K4/Uj1KbsxILYI/AAAAAAAADPo/3fqgym6odYM/w477-h284-no/03.jpg)

　Eclipse.exeを実行しEclipseが正常に日本語で起動したら導入は完了です。
![04](https://lh4.googleusercontent.com/-pBCa8-MllkY/Uj1KcG8fA4I/AAAAAAAADP8/Bs-xEfyLS5Q/w446-h314-no/04.jpg)

#### PyDev
　次にEclipseでPythonを使用するために、EclipseのプラグインであるPyDevを導入します。  
　こちらの導入は下記のサイトを参考にしてください。  
　[PyDev のインストール - Python 入門](http://python.keicode.com/devenv/install-pydev.php)
　[eclipseにPython開発環境（PyDev）を構築する - 開発の覚書](http://www.brainchild.co.jp/blog/develop/2010/08/python-eclipse1.html)

　PyDevの設定で、Pythonインタプリタを指定する必要がありますが、  
　指定するのは最初にインストールしたMayaと同じバージョンのPython.exeを指定してください。  

#### MayaEditor
　最後にEclipse上で作成したPythonスクリプトをMayaへ送信するEclipseプラグイン MayaEditor を導入します。  
　下記サイトからMayaEditorを入手します。（CreativeCrashへのユーザー登録が必要）  
　[Eclipse Maya Editor - Free Syntax / Scripting Applications Downloads for Maya](http://www.creativecrash.com/maya/downloads/applications/syntax-scripting/c/eclipse-maya-editor)

　ダウンロードしたZIPファイルを解凍し、下記手順でEclipseにインストールします。（[参考](http://www.creativecrash.com/tutorials/using-eclipse-as-a-maya-ide)）

1. Eclipseを起動する
2. [ヘルプ]-[新規ソフトウェアのインストール]-[追加]と実行し、「リポジトリーの追加」を表示する
3. 名前は適当で構いません。ここでは MayaEditor とします。
4. [ローカル]をクリックし、解凍した「org.eclipse.EclipseMayaEditorProject」フォルダを指定します。
5. 使用可能なソフトウェアの一覧に[カテゴリーなし]が表示されるのでチェックを入れます。
6. あとはPyDevのインストールと同様にインストール手順を進めます。
7. Eclipse再起動後、Eclipseのツールバーに専用のボタンが追加されていることを確認します。

手順4  
![05](https://lh6.googleusercontent.com/-6dZpVqY75lk/Uj1KctNLz0I/AAAAAAAADQI/gGhtVZzNq2o/w690-h438-no/05.jpg)  
手順7  
![06](https://lh3.googleusercontent.com/-bhxCv3KtUyc/Uj1Kcbl2b6I/AAAAAAAADQE/4qBCJ3AF7JM/w787-h500-no/06.jpg)  

#### Maya
　Maya側でEclipseと連動するためのコマンドポートを設定します。  
　下記コードをシェルフに登録して実行するか、StartupScriptとして実行されるようにします。  

```python
import maya.cmds as cmds
if cmds.commandPort(':7720', q=True) !=1:
    cmds.commandPort(n=':7720', eo = False, nr = True)
}
```

----
#### Using Eclipse as a Maya IDE
　Mayaでの設定も完了したら、Eclipse上から下記ホットキーを使用することで  
　Eclipse上のPythonコードをMayaで実行させることが出来ます。  

>Ctrl+Return   -> Send editor contents to Maya  
>Ctrl+'        -> Send highlighted selection to Maya  
>Ctrl+]        -> Reconnect Eclipse to Maya  