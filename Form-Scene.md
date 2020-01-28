# Abstract
　検索する情報を入力する画面．  
_Filter_ _button_ が _ON_ (青色)のとき，_Filter_ _Scene_ に，_Keyword_ _button_ が _ON_ のとき，_Keyword_ _Scene_ に遷移する．  

２つの _button_ は同時に実行することはできない．  
_Search_ _with_ _this_ _conditions_ _button_ を押すとイベントが発生し，_loading_ sceneに遷移する． 

## Filter Scene
　_Filter_ _Scene_　では，３つのパラメータ（_Threshold value_ ・ _Threshold_ _length_ ・ _Fill_ _gap_）を取得し，該当データを探索する．