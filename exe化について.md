# kivyアプリをPyinstallerでEXE化する
kivyアプリのEXE化の手順や注意事項などを以下にまとめる。

## exe化の準備  
使用するソフトを示す。
* Pycharm 2019.2.5(Community Edition) Runtime version １１．０．4＋10－b３０４.77 amd64
* Python 3.7.5

## パッケージのinstall
https://qiita.com/sakura-crowd/items/dfddf55723e41225ee6b を参考に，以下のパッケージをインストールした。
Pycharmからのパッケージのインストールは

File → Settings → Project: (Project name) → Project Inter Preter → +ボタン

で行える。  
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



以下にEXE化の手順を示す。
1. 
