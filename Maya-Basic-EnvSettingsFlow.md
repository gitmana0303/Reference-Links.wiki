1. [Maya2012の環境設定](https://github.com/gitmana0303/Reference-Links/wiki/Maya-Basic-EnvSettingsFlow#maya2012%E3%81%AE%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)
2. [Maya2014の環境設定](https://github.com/gitmana0303/Reference-Links/wiki/Maya-Basic-EnvSettingsFlow#maya2014%E3%81%AE%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)

***

### Maya2012の環境設定
　Maya起動からアイドリングまでの間、下記(0)～(7)の流れで環境設定が行われている。  
　※動作テストの結果であり、公式な仕様等に基づくものではない。

#### (0)*.bat
	Mayaを起動する前に実行するバッチ。
	同じプロセス内で事前に環境変数の設定を行える。
	※userSetup.pyでも同様の設定が可能。

#### (1)userPrefs.mel
	ユーザーフォルダ(C:\Users\<USER_NAME>\Documents\maya\2012-x64\<lang\>prefs)にあるファイルが実行される。

#### (2)userSetup.py
	環境変数「PYTHONPATH」のうち、各パス直下に存在する同名ファイルが全て実行される。
	実行順序は変数にセットされたパスの順番通り。（getenv PYTHONPATH;)
	
	Maya の初期化およびセットアップ フェーズ時に実行される。
	このスクリプトでは作業環境をセットアップし、Maya 機能への依存性を持たないコマンドだけが正常に実行される。 
	
	環境変数の設定が可能。(os.environ[""]="")
	※PYTHONPATHは既にsys.pathリストに展開されているので、(os.environ["PYTHONPATH"]="")で変更しても有効化しない。
	　<sys.path.append()>を実行してパスを追加する必要がある。

	Mayaの設定を変更する場合、(optionVar)を使う必要がある。
	userPrefs.melで生成された変数を直接変更する。userSetup.mel実行後、セッション変数にコピーされる(?)

	>maya.utils.executeDeferred()
	上記コマンドでMayaの起動が完了するまでコマンド実行を遅らせることが出来る。

#### (3)Maya.env
	環境変数の設定が可能。（MELコマンドは書けない）
	バッチ、userSetup.py、デフォルトパス、Maya.env の順で追加
	※「PYTHONPATH」に関しては、これ以前のプロセスで設定されている場合は上書きできない。

#### (4)Maya初期化完了
	GUIはこれから作成する(?)

#### (5)userSetup.mel
	ユーザーフォルダ(C:\Users\<USER_NAME>\Documents\maya\2012-x64\<lang\>scripts)にあるファイルが実行される。	
	
	Maya の初期化およびセットアップ フェーズ時に実行される。
	このスクリプトでは作業環境をセットアップし、Maya 機能への依存性を持たないコマンドだけが正常に実行される。 
	
	環境変数の設定が可能。
	バッチ、userSetup.py、デフォルトパス、Maya.env、userSetup.mel の順で追加

#### (6)MayaGUI構築完了
	と想像

#### (7)maya.utils.executeDeferred
	遅延登録していたPythonコマンドが実行される。
	実行順序は登録の逆順。つまり最後に登録したものが最初に実行される。

#### 参考サイト
* [ヲドリテヒヅル userSetupスクリプト](http://melpystudio.blog82.fc2.com/blog-entry-57.html)
* [PYTHONPATHの挙動を正確に把握する - ぎじゅっやさん](http://hain.jp/index.php/tech-j/2008/01/21/PYTHONPATH)

***

### Maya2014の環境設定
　Maya起動からアイドリングまでの間、Maya2012とは異なり下記の流れで環境設定が行われている。  
　※動作テストの結果であり、公式な仕様等に基づくものではない。

#### (0)*.bat
	同じ
#### (1)userSetup.py
	Maya2012では(2)
#### (2)userPrefs.mel
	Maya2012では(1)
#### (3)Maya.env
	同じ
#### (4)Maya初期化完了
	同じ
#### (5)userSetup.mel
	同じ
#### (6)MayaGUI構築完了
	同じ
#### (7)maya.utils.executeDeferred
	同じ
#### メモ
　Maya2012では、userPrefs.melがuserSetup.pyよりも先に実行されていたので、  
　プリファレンスの初期値を変更することが出来た。（cmds.optionVar）  
　Maya2014では、実行順序が逆転しているので同じ対応が出来ない。  
　結果的に変更可能なタイミングがMayaがアイドル状態になるまで待つことに。  

	現時点で起動後の変更方法が不明なパラメータ
	Preferences > Interface > Help > Help Location

	現時点で初期値として適切な変更が出来ないパラメータ  
	Preferences > Settings > Cameras > Default Cameras  