## About
アプリケーションのリモート操作に関する情報（Windows前提）

## WIP
Mayaはアプリケーション側でポートを使った通信がおこなえる。  
PythonのSocketを使ってスクリプトを実行させるなどが可能。  
PhotoshopはCS5から同様に外部から通信を受け取れるようになっている？（未検証）  
MaxはC#でSocket通信を自作できそう。

ZBrushなどはSocket通信で制御が出来ない？  
汎用性を考えるとpywinautoのようなウィンドウ操作が良いかもしれない。  

## リファレンス
### COM操作
* [theiviaxx/photoshopConnection](https://github.com/theiviaxx/photoshopConnection)
* [Pete Hanshaw: Python and photoshop- code snippets]
(http://peterhanshawart.blogspot.jp/2012/05/python-and-photoshop-code-snippets.html)
* [Automating Photoshop With C# // Josh Wright]
(http://www.joshwright.com/tips/automating-photoshop-with-c-)

### Window操作
* [pywinauto で、pythonでWindows GUI 自動化の試み - necoakの日記]
(http://d.hatena.ne.jp/necoak/20120917/1347866653)

### Socket通信
* [Saina Blog: Javascript and Python communication by socket and eval javascript in PP]
(http://jfli04.blogspot.jp/2012/06/javascript-and-python-communication-by.html)
* [Tech Art Survival Guide: Talking to Photoshop via TCP]
(http://techartsurvival.blogspot.jp/2014/01/talking-to-photoshop-via-tcp.html)
* [AREA | Embedding a Web Server in 3ds Max using .NET]
(http://area.autodesk.com/blogs/chris/embedding-a-web-server-in-3ds-max-using-net)
* [OPUTO blog - webbrowser setup error by 2011,2012]
(http://www.oputo.com/html/blog/2012/06/20/webbrowser-setup-error-by-20112012/)
* [技研 フォトショップで保存を行うと同時にMayaでテクスチャリロード]
(http://giken.workarea.jp/cg/photoshop/photoshopscript/maya-script-python-ps-script-texreload.html)
*[PhotoshopをiPadでリモート操作できる「Adobe Nav for Photoshop」を試す | マイナビニュース」]
(http://news.mynavi.jp/articles/2011/09/12/adobenav/)

### その他
* [Webサーバの停止を素早く発見する：Wgetとメールを使ったお手軽サーバ死活監視 (1/2) - ＠IT]
(http://www.atmarkit.co.jp/ait/articles/1307/17/news061.html)
* [すごくない仕事もできるJenkins - Qiita]
(http://qiita.com/naghbIQtIqHom/items/616020a5855696aa54cf)