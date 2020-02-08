# _Abstract_
パラメータを入力する画面．  
_Filter_ _button_ が _on_ (青色)のとき，[ _Filter_ _Scene_ ](#Filter-Scene) に，_Keyword_ _button_ が _on_ のとき，[ _Keyword_ _Scene_ ](#Keyword-Scene)  に遷移する．  
２つの _button_ は同時に実行することはできない．  

_tab_ キー を押すと次の _text_ _field_ に移動する．  
 _Enter_ キーまたは，_Search_ _with_ _this_ _conditions_ を押すとイベントが発生．
パラメータを取得し，[ _Loading_ _Scene_ ](loading-scene)に遷移する． 

## _Filter_ _Scene_
　_Filter_ _Scene_　では，３つのパラメータ（ _Threshold value_ ・ _Threshold_ _length_ ・ _Fill_ _gap_ ）を取得．  
パラメータを検索条件とし，条件に当てはまるデータを探索する．  

* _Threshold value_ : 各 _protein_がもつ _Score_ が高いかどうかを判断するための閾値．
* _Threshold_ _length_ :　_Threshold value_ 以上の _Score_ が何個連続で続けばよいかを決める．
* _Fill_ _gap_ : _Threshold value_　以下を何回許容するかを決める

検索の条件は  
* _Threshold_ _value_  0 < x < 1  
* _Threshold_ _length_ 0 < x < _score_ の個数  
* _Fill_ _gap_         0 < x < _score_ の個数  
で入力する必要があり，範囲外を入力するとエラーメッセージがでる．  
![form_scene](https://user-images.githubusercontent.com/41495738/73254014-f4a35700-4200-11ea-9203-3d204c5b78d7.PNG)

### 注意
3つのパラメータはそれぞれ _default_ 0としている．  
そのため，未入力で検索した場合， _score_ 値をもつすべての _Protein_ が該当し，出力に遅延が発生する．

## _Keyword_ _Scene_
_Keyword_ _Scene_ では，１つのパラメータ( _Keyword_ )を取得．  
パラメータを検索条件とし，条件に当てはまるデータを探索する．  
![keyword_scene](https://user-images.githubusercontent.com/41495738/73257216-aee98d00-4206-11ea-823f-c511582a1eb8.PNG)

  
### 実行例と結果
_TextField_ に" _integrin_ "と入力し，実行したときの結果を示す．  
_integrin_ が含まれているプロテインが _ABC_ 順で出力される．  
同じ名前が複数出力されているが，これらは _ACC_ ( _Acesstion_ _Number_ )が異なる．

_keyword_ : _integrin_  
![keyword_result](https://user-images.githubusercontent.com/41495738/73257584-5ff02780-4207-11ea-881d-43ee9e22c864.PNG)


### 注意
パラメータは _default_  “　”(何もなし)としている．  
そのため，未入力で検索した場合，すべての _Protein_ が該当し，出力に遅延が発生する．