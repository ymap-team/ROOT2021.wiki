Original author: 吉本<br>
Modified : 水越・吉本 (2020. Apr. 17)<br>
バグ・間違いを見つけた人はGitHubの[Issue](https://github.com/ymap-team/ROOT2021/issues/new)で報告してください。<br>
途中でうまくいかなかった人はGitHubの[Issue](https://github.com/ymap-team/ROOT2021/issues/new)で質問してください。<br>

## Ubuntu 20.04 LTSのインストール

WindowsにUbuntuをインストールする。

Microsoft公式の解説: [https://docs.microsoft.com/ja-jp/windows/wsl/install-win10](https://docs.microsoft.com/ja-jp/windows/wsl/install-win10)
(手動インストールの手順から実行する)
PowerShellを管理者で起動し、以下のコマンドを実行する。

```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

再起動が必要。


[Microsoft Store](https://www.microsoft.com/ja-jp/p/ubuntu-2004-lts/9n6svws3rx71)から「Ubuntu 20.04 LTS」をインストールする。Microsoftへのサインインを求められる場合もあるが無視して良い。

スタート画面からUbuntuの端末を起動する。

![Ubuntu](https://user-images.githubusercontent.com/18530814/98440615-112fd080-213d-11eb-8911-8e638b0ae283.png)


初期化にしばらくかかる。ユーザー名を決め、パスワードを入れる。端末上でパスワードはセキュリティの都合で表示されないが、正しく入力すれば良い。

2回目以降に起動するときは、「Windowsキー+R」からファイル名を指定して実行で「wsl」と入れて実行する。

このように実行すると、Windows側のホームディレクトリ「C:\Users\YourName」内をカレントディレクトリ(cd)として実行できる。

上のタイトルバーを右クリックして、プロパティ->オプションから、Ctrl+Shift+C/Vをコピー/貼り付けとして使用するはONにしておく。

注: 既にUbuntuをインストール済みで、以下のROOTのインストール作業が最後まで出来なかった人は、一度Ubuntuを削除して再インストールすることを強く勧める。 [#Windows 10からUbuntuを削除したいとき](https://github.com/ymap-team/ROOT2020/wiki/Install_ROOT_Windows#windows-10%E3%81%8B%E3%82%89ubuntu%E3%82%92%E5%89%8A%E9%99%A4%E3%81%97%E3%81%9F%E3%81%84%E3%81%A8%E3%81%8D) 参照

## 事前の準備

PowerShellで `wsl --list --verbose` を実行してwslのversionが1であることを確認する。2の場合はGUIのところで少しややこしい。

```
PS C:\Users\YourName> wsl --list --verbose
  NAME            STATE           VERSION
* Ubuntu-20.04    Running         1
```

Ubuntuの端末に戻り、Ubuntuのバージョンも確認しておく。以下、`$`から始まるコマンドは、断りのない限りUbuntuの端末上のコマンドである。`$`は入力する必要はない。

```
$ cat /etc/lsb-release
```

結果:
```
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=20.04
DISTRIB_CODENAME=focal
DISTRIB_DESCRIPTION="Ubuntu 20.04.2 LTS"
```

パッケージのリポジトリの参照先を地理的に近い場所に変更する。

```
$ sudo sed -i.bak -e 's%http://[^ ]\+%mirror://mirrors.ubuntu.com/mirrors.txt%g' /etc/apt/sources.list
```

下記のコマンドでインストールパッケージをアップデートする。 `-y` は途中のYes/No質問を自動で全てYesにするオプション。

```
$ sudo apt -y update
```

アップグレードする
```
$ sudo apt -y upgrade
```

下記のコマンドでビルドツール（パッケージ）を一括でインストール。gccやmakeなどがインストールされる。

```
$ sudo apt -y install build-essential cmake
```

## GUIを使えるようにする

Windows側にX-Serverとして[VcXsrv](https://sourceforge.net/projects/vcxsrv/)をインストールする。インストール前に色々警告が出るが無視する。

スタートメニューから、VcXsrv (メニュー上ではVcXsrv->XLaunch)を起動する。
次へ->次へ->次へ->完了とすすめる。Windows セキュリティの重要な警告はアクセスを許可する。

Ubuntu上で、xfce4パッケージをインストールする。途中で dgm3 か lightdm かと聞かれるが、dgm3で良いだろう。

```
$ sudo apt -y install xfce4-terminal xfce4
```

`~/.bashrc` を開き、以下の記述を末尾に追記する。`~/.bashrc` を開くには、 `$ nano ~/.bashrc` が便利だろう。追記と言われたら、既に書かれている文字列はそのままにして、その文字列の途中からではなく新しい行に書くこと。

```
export DISPLAY=:0.0
```
追記したら、「Ctrl+X」「Y」「Enter」で保存し閉じる。

`~/.bashrc` を再読み込みする。
```
$ source ~/.bashrc
```

xeyesでマウスを追随する目ん玉が表示されればOK。

```
$ xeyes
```

目玉の右上の×で閉じる。

注: Ubuntu上のROOTでグラフを表示させるなどのGUIを使う前に、必ずVcXsrv(VcXsrv->XLaunch)の起動を確認しておく。確認方法はタスクバーで「X」っぽい表示のアイコンがあることを確認する。`Error: Can't open display: 0.0` というエラーが出たら上記の通りVcXsrvを起動する。
起動していてもダメな場合は, [こちら](https://qiita.com/Engr_Coal33/items/6aabb6932b53bd43b843)


## ROOT6をビルド・インストールする

詳細は[CERNのBuilding ROOT](https://root.cern.ch/building-root)を参考にして欲しい。

水越氏のテキストを参考に、ROOT v6.22.08 をコンパイル方法を説明する。

ROOTのソースコードをホームディレクトリにダウンロードし、展開する。
```
$ cd ~
$ mkdir root_build
$ cd root_build
$ pwd
$ wget https://root.cern/download/root_v6.22.08.source.tar.gz
$ tar zxvf root_v6.22.08.source.tar.gz
$ mkdir build
$ ls
# build  root-6.22.08  root_v6.22.08.source.tar.gz と出力されるはず
$ cd build/
```

コンパイルに必要な各種パッケージを導入する。

そもそもcmakeに必要なパッケージ5つ
```
$ sudo apt -y install python3-dev libx11-dev libxpm-dev libxft-dev libxext-dev libssl-dev
```

OpenGLを使うために必要なパッケージ5つ

```
$ sudo apt -y install libglu1-mesa-dev freeglut3-dev libgl2ps-dev libglew-dev libftgl-dev
```

mathmoreを使うために必要なパッケージ1つ

```
$ sudo apt -y install libgsl-dev
```

cmakeする

```
$ cmake ../root-6.22.08 -DCMAKE_INSTALL_PREFIX=/opt/root/6.22.08
```

最後の方で以下のように出力されてれば成功

> -- Enabled support for:  asimage builtin_afterimage builtin_clang builtin_llvm builtin_lz4 builtin_lzma builtin_pcre builtin_tbb builtin_vdt builtin_xrootd builtin_xxhash builtin_zstd clad dataframe exceptions gdml http imt mathmore mlp opengl pyroot roofit runtime_cxxmodules shared ssl tmva tmva-cpu spectrum vdt x11 xrootd<br>
> -- Configuring done<br>
> -- Generating done<br>
> -- Build files have been written to: /home/YourName/root_build/build

makeする。自分のパソコンのCPUのスレッド数が分かる場合は、`$ make -j n_thread`とする。例えば8スレッドある場合は`$ make -j 8`とする。makeはかなり時間がかかる。(当方の環境で`-j 8`を付けても1時間ほどかかった)
```
$ make
```
インストールする
```
$ sudo make install
```

ROOTのパスを通すため、`~/.bashrc`に以下の4行を追記する。

```
export ROOTSYS=/opt/root/6.22.08
cd $ROOTSYS
source bin/thisroot.sh
cd - > /dev/null
```

`~/.bashrc` を再読み込み
```
$ source ~/.bashrc
```

## ROOTの起動の確認

ROOTを起動する。

```
$ root
```

以下のように表示されればOK
```
   ------------------------------------------------------------------
  | Welcome to ROOT 6.22/08                        https://root.cern |
  | (c) 1995-2020, The ROOT Team; conception: R. Brun, F. Rademakers |
  | Built for linuxx8664gcc on Apr 01 2020, 08:28:48                 |
  | From tags/v6-22-08@v6-22-08                                      |
  | Try '.help', '.demo', '.license', '.credits', '.quit'/'.q'       |
   ------------------------------------------------------------------
```

ROOTのインタラクティブモード内で、`.demo` を実行し、`Help Demos` `browser` `framework` などが沢山並んだGUIが出てくることを確認する。ボタンを色々押してみよう。

`.q` でROOTのインタラクティブモードから抜けられる。

これで、インストールは完了です。

## ROOTを削除したいとき

何らかのトラブルが起きて、ROOTを削除したい場合、Ubuntu内で以下のコマンドを実行する。

```
$ sudo rm -rf /opt/root/6.22.08
$ cd ~
$ rm -rf root_build/
```

`~/.bashrc` からROOT関連の記述を削除する

## Windows 10からUbuntuを削除したいとき

何らかのトラブルが起きて、Ubuntuを削除したい場合、「Win+R」で「cmd」を起動し、以下のコマンドを実行する。

```
wsl --unregister Ubuntu-20.04
```

バックアップを取る場合は、下記コマンドで `./Ubuntu-20.04.tar` としてバックアップされる。

```
wsl --export Ubuntu-20.04 ./Ubuntu-20.04.tar
```


## パッケージのインストールコマンド一覧

```
sudo apt -y update && sudo apt -y upgrade && sudo apt -y install build-essential cmake && sudo apt -y install xfce4-terminal xfce4 && sudo apt -y install python3-dev libx11-dev libxpm-dev libxft-dev libxext-dev && sudo apt -y install libglu1-mesa-dev freeglut3-dev libgl2ps-dev libglew-dev libftgl-dev && sudo apt -y install libgsl-dev
```

## ROOTのコンパイルコマンド一覧

```
cd ~ && mkdir root_build && cd root_build && wget https://root.cern/download/root_v6.22.08.source.tar.gz && tar zxvf root_v6.22.08.source.tar.gz && mkdir build && cd build/
cmake ../root-6.22.08 -DCMAKE_INSTALL_PREFIX=/opt/root/6.22.08
make
sudo make install
```

## 参照元
[https://phst.hateblo.jp/entry/2019/04/10/102907](https://phst.hateblo.jp/entry/2019/04/10/102907)