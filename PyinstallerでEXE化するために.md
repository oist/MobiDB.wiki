# kivyMDアプリをPyinstallerでEXE化する
kivyアプリのEXE化の手順や注意事項などを以下にまとめる。


## 注意事項
Gitが含まれたフォルダでEXE化するとエラーが発生する。（原因は解決していない）  
EXE化したいファイルをPycharm Projectsに移動させて行った。


## exe化の準備  
使用するソフトを示す。
* Pycharm 2019.2.5(Community Edition) Runtime version １１．０．4＋10－b３０４.77 amd64
* Python 3.7.5

## パッケージのinstall
以下のパッケージをインストールした。  
(参考：https://qiita.com/sakura-crowd/items/dfddf55723e41225ee6b)  
Pycharmからのパッケージのインストールは

File → Settings → Project: (Project name) → Project Inter Preter → +ボタン

で行える。  
![exe1](https://user-images.githubusercontent.com/41495738/74897585-ebaa3d80-53da-11ea-9c84-8753614c677b.PNG)

通常のものと-devがついたものをインストールしたのはどっちかわからなかったため。
必要ないならどちらか片方でよい。

* Jinja2	2.11.1	2.11.1
* Kivy	1.11.1	1.11.1
* Kivy-Garden	0.1.4	0.1.4
* PyInstaller	3.6	3.6
* PyInstaller-Hooks	20200213	20170726
* kivy-deps.angle	0.2.0	0.2.0
* kivy-deps.angle-dev	0.2.0	0.2.0
* kivy-deps.glew	0.2.0	0.2.0
* kivy-deps.glew-dev	0.2.0	0.2.0
* kivy-deps.gstreamer	0.2.0	0.2.0
* kivy-deps.gstreamer-dev	0.2.0	0.2.0
* kivy-deps.sdl2	0.2.0	0.2.0
* kivy-deps.sdl2-dev	0.2.0	0.2.0
* kivymd	0.103.0	0.103.0

## 追加するファイル
mainファイルと同じ階層に、
* hook-kivymd （kivyMDをexe化するときにフックさせるため）
* Roboto-Regular （使用するフォント, kivyMD→fontsにある）  

を追加する。  
hook-kivymdは以下のように記述する。  

```
# file goes to pyinstaller/hooks
# will be recognized by pyinstaller, no need for hidden modules

from PyInstaller.utils.hooks import (
    collect_data_files,
    copy_metadata,
    collect_submodules
)

datas = copy_metadata('kivymd')
hiddenimports = collect_submodules('kivymd')

datas = collect_data_files('kivymd')
```






## EXE化
アプリは以下のファイルで構成されている。
* main.py（アプリの動作を定義するPythonスクリプト）
* theme.kv(アプリのレイアウトを定義するKivy Languageファイル)
* loading_bouningen.gif（Loading中に流すgif）
* その他pyファイルやjsonファイル

以下にEXE化の手順を示す。  
(参考URL : https://qiita.com/kouki_tsuji/items/5848d82143fc135f1c62)  

### **1. PythonスクリプトをPyinstallerでEXE化**  
Pyinstallerを用いてEXE化する。
今回はAnaconda Promptで以下を実行。

>> pyinstaller main.py --onefile

ディレクトリdirが作られ、この中にEXEファイルが生成されるが、この段階ではまだ無視してよい。
(依存ファイルが含まれていないため起動しません)
使うのは、main.pyと同階層に生成される[EXE_NAME].specファイル。


### **2. SPECファイルに依存ファイルを記述**  
生成されたSpecファイルに追記を行う。
  
  
 
1. 公式から依存ファイルのインポート、カレントディレクトリの取得、kivyMDからhooks_pathをインポートする。  
KivyMDはhookされていないため、EXE化するときに認識されない。そのため、手動で設定する必要がある。  
(参考：https://stackoverflow.com/questions/43741763/import-error-using-kivymd-and-pyinstaller)  
ただし、kivyのみを使用する場合はhooks_pathは不要。

2. mainのパスを設定する。

3. kvファイルとgifファイルのパスを設定する

4. モジュールを.specファイルのhiddenimportsに指定。  
   pyinstallerが生成した実行ファイルでは、pipenv installでinstallしたモジュールが、exec関数が動かすコードに引き継がれない。  
　(参考：https://qiita.com/kanedaq/items/e65507878c52ad67d002)

5. kivyMDのhookが記述されたファイルのパスを設定する

6. コンソール表示をFalseにする。

7. 公式から依存ファイルのインポート

8. 生成後のアプリ名を変更

9. 生成後のアイコンを変更
10. numpyやPandasなど不要なファイルを含めないようにする設定。これがないとファイルサイズがめちゃくちゃ大きくなる。
```
# -*- mode: python ; coding: utf-8 -*-
# 追記1, 3-7行目
import sys
import os
from kivy_deps import sdl2, glew
from kivymd import hooks_path as kivymd_hooks_path
path = os.path.abspath(".")
block_cipher = None

a = Analysis(['main.py'],
             pathex=[path], # 追記2
             binaries=[],
             datas=[('theme.kv', 'path'), ('loading_bouningen.gif', 'path')], # 追記3
             hiddenimports=['pkg_resources.py2_warn'], # 追記4
             hookspath=[kivymd_hooks_path], # 追記5
             runtime_hooks=[],
             excludes=[],
             win_no_prefer_redirects=False,
             win_private_assemblies=False,
             cipher=block_cipher,
             noarchive=False) # 追記6
pyz = PYZ(a.pure, a.zipped_data,
             cipher=block_cipher)
# 追記10---------------------------ここから
Key = ['mkl']

def remove_from_list(input, keys):
    outlist = []
    for item in input:
        name, _, _ = item
        flag = 0
        for key_word in keys:
            if name.find(key_word) > -1:
                flag = 1
        if flag != 1:
            outlist.append(item)
    return outlist

a.binaries = remove_from_list(a.binaries, Key)

# ---------------------------ここまで

exe = EXE(pyz,
          a.scripts,
          a.binaries,
          a.zipfiles,
          a.datas,
          *[Tree(p) for p in (sdl2.dep_bins + glew.dep_bins)], # 追記7
          name='WhiteWhale', # 追記8
          debug=False,
          bootloader_ignore_signals=False,
          strip=False,
          upx=True,
          upx_exclude=[],
          runtime_tmpdir=None,
          console=False,
          icon='white.ico') # 追記9
coll = COLLECT(exe, Tree('.'),  # 追記11 以下行すべて
               a.binaries,
               a.zipfiles,
               a.datas,
               *[Tree(p) for p in (sdl2.dep_bins + glew.dep_bins)],
               strip=False,
               upx=True,
               name='WhiteWhale')

```

### **3.  SPECファイルを使ってPyinstallerでEXE化**  
SPECファイルを指定して、EXE化しなおします。  
>>pyinstaller [EXE_NAME].spec
