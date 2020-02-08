# Abstract
_Result_ _Scene_ では，探索によって得られた結果を _ABC_ 順に表示している．  
緑のボタンは[ _Form_ _Scene_](form-scene)に戻る機能をもつ．

![keyword_result](https://user-images.githubusercontent.com/41495738/73260088-86649180-420c-11ea-86ec-b5332480637f.PNG)

_protein_ 名が表示されている _button_ を押すと，_list_ _button_（ _Plot_ _Score_ ， _Search_ _in_ _Uniplot_ ）が表示される．  

![keyword_result2](https://user-images.githubusercontent.com/41495738/73259831-fa526a00-420b-11ea-9ffc-86f9048c2126.PNG)

## _Plot_ _Score_ 
_Plot_ _Score_ が実行されると，プロテインの情報が格納されている _json_ ファイルからパラメータ（ _score_ , _ACC_ , _protein_ _name_ ）  を読み取り， _html_ 形式で表示する．

以下に実行結果を示す．

![keyword_result_plot](https://user-images.githubusercontent.com/41495738/74078511-da724000-4a6e-11ea-8bdd-499a3aa5ce71.PNG)


## _Search_ _in_ _Uniplot_
_Plot_ _Score_ が実行されると，_json_ ファイルからパラメータ（ _ACC_ ）を読み取り，Uniprotで登録されているACCで検索する．

以下に実行結果を示す．
![keyword_result_uniplot](https://user-images.githubusercontent.com/41495738/73259830-fa526a00-420b-11ea-8272-b4be8fb237e9.PNG)