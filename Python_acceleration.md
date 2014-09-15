# Python高速化について
> pythonの実行速度を高速化する方法についてのメモ

### Psyco

Psycoは Python向けの JITコンパイラ。  
PypyがPsycoの後継プロジェクトにあたる。（なので詳細はスキップ）

* [Psyco -wikipedia-](http://ja.wikipedia.org/wiki/Psyco)
* [魅力的なPython: PsycoでPythonの実行速度をCと同等にする](http://www.ibm.com/developerworks/jp/linux/library/l-psyco/)


### Pypy
PypyはPythonのインタプリタで、JITコンパイル機能を搭載している。  
* [PyPy -wikipedia-](http://ja.wikipedia.org/wiki/PyPy)
* [pyCHarmにおけるPyPy設定](http://d.hatena.ne.jp/kazuu777/20130203/1359911481)
* [第八回ありえるえりあ勉強会 ～PyPyのキホンの気 に参加しました](http://blog.livedoor.jp/ryu22e/archives/65643076.html)


以下まだよくわかってない点
* 普通にPythonコードをPypyに渡して実行するだけ？
* 実行バイナリもpycではなく特殊なファイルが生成される？


### py2exe
Pythonコードを実行ファイル形式（*.exe）に変換してくれる。  
今のところこれを使っていて、PyQtも含めてGUIアプリの配布が出来ている。
* [py2exe zipfileオプションを決して高速化](http://www.hajimenakamura.com/wordpress/?p=429)
* [zip化、Py_Initialize、Pyrexとかについて](http://d.hatena.ne.jp/name-3333/20071103/1194102067)

### Cython
CythonはPyrexの上位互換で高機能。
Pythonの言語仕様とほとんど同じで、  
そのソースコードは最適化済みC/C++コード化され、Python の拡張モジュールとしてコンパイルされるので高速。 
* [Pythonを高速化するCythonを使ってみた](http://kesin.hatenablog.com/entry/20120306/1331043675)
* [Cython,Pyrex,ctypesなど様々な高速化手法について](http://d.hatena.ne.jp/gumilab/20101109/1289310291)
* [NumPyが物足りない人へのCython入門](http://www.slideshare.net/lucidfrontier45/cython-intro)


### Nuitka
コンパイラ？よくわかってないが見つけたのでメモ（後で試す）
PythonコードをC++へ翻訳して、  
libpythonというライブラリーを使って実行するという仕組みのインタプリタで、  
現時点で2.6, 2.7と3.2をカバーして、CPｙthonより２５８％速い（場合がある）らしい。
* [NuitkaというPythonインタプリターがパッケージングにも使えるらしい](http://hennohito.cocolog-nifty.com/blog/2013/04/nuitkapython-40.html)
* [NuitkaでPythonを高速化する](
http://xaro.hatenablog.jp/entry/2014/01/11/214709)