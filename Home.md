# 背景
_MobiDB_（ http://mobidb.bio.unipd.it/dataset ）の _DataBase_ にある _Homo_ _sapiens_ ( _Human_ )の情報を手軽に見たいとの要望があった．
 _Homo_ _sapiens_ ( _Human_ )のデータの中には _ACC_ （ _Accesstion_ _Number_ ）があるが、_Protein_ 名が無いため，目的のデータが探しづらいという問題があった．

# 目的
そこで本プログラムでは， _Homo_ _sapiens_ ( _Human_ )のjsonファイルからキーワード検索とFilter検索ができるapplicationを目指す．
検索結果はプロットと詳細な情報を

## キーワード検索
protein名もしくはその一部をキーワードとして検索する

## Filter検索
Score値_Homo_ _sapiens_ ( _Human_ )に
_protein_ 名を追加した新たな _json_ ファイルの作成