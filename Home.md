# 背景
_MobiDB_（ http://mobidb.bio.unipd.it/dataset ）の _DataBase_ にある _Homo_ _sapiens_ ( _Human_ )の情報を手軽に見たいとの要望から開発がスタートした．
 _Homo_ _sapiens_ ( _Human_ )のデータの中には _ACC_ （ _Accesstion_ _Number_ ）があるが、_Protein_ 名が無いため，目的のデータが探しづらいという問題があった．

# 目的
本プログラムでは， _Homo_ _sapiens_ ( _Human_ )の _json_ ファイルから _Keyword_ 検索と _Filter_ 検索ができる _application_ を目指す．































# 事前準備
_Acc_ を参考に _UniProt_ から _Protein_ 名を取得， _Homo_ _sapiens_ ( _Human_ )の _json_ にダンプして追加して新しくjsonファイルを作り直した．
今回は，KivyMDとPythonを用いて開発を行う．

# 機能
**_Form_ _Scene_**
* [_Keyword_ 検索 ](#Filter-Scene)
* _Keyword_ 検索  
* _Filter_ 検索

**_Result_ _Scene_**
* プロット
* _ACC_ をもとにした _Uniprot_ へのアクセス