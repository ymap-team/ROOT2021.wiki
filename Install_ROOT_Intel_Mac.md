## Mac へのROOTのインストール方法

 1. Webページからソースコードを入手し自力でコンパイルする
 2. パッケージマネージャー(homebrew)でインストールする
 3. ROOTがインストールされたVirtual machineをいれる

### 1. 自力でコンパイルする方法
まず, Macでターミナル (Terminal.app)を起動する.
コマンドが打ち込める画面になると, 以下を実行する.

```
sudo xcode-select --install
```
いろいろ言われるので, 指示に従う. パスワードを要求されると, Macのパスワードをいれる. (この際, セキュリティの理由でターミナルには何も表示されないことがおおい)

homebrewをいれる.
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

その後, ROOTに必要なパッケージ群を入れる.
```
brew install gcc
brew install cmake
brew install wget
brew install xquartz
brew install libx11
```
libx11 追記: 2021 5/6

コンパイルする場所を用意する.
```
mkdir root_build
cd root_build
wget https://root.cern/download/root_v6.22.08.source.tar.gz
tar xzvf root_v6.22.08.source.tar.gz
```

コンパイルの準備
```
mkdir build
cd build
cmake ../root-6.22.08 -DCMAKE_INSTALL_PREFIX=/opt/root/6.22.08 -DCMAKE_CXX_COMPILER=/usr/local/bin/g++-10 -DCMAKE_C_COMPILER=/usr/local/bin/gcc-10 -Dcocoa=OFF -Dx11=ON -Dmysql=OFF
```

なんとなくエラーが出ていなければ, コンパイルする.
これはマシンの性能によって結構時間がかかる.
```
make -j4
```

終わったらインストールする.
```
sudo make install
```


`~/.zshrc` に以下を記述する. (好きなエディタで)
```
# .bashrc - ROOT Setting
export ROOTSYS=/opt/root/6.22.08
cd $ROOTSYS/bin
source thisroot.sh
cd
```
または,すべてターミナルで作業する方法
```
echo '# .bashrc - ROOT Setting' >> .bashrc
echo 'export ROOTSYS=/opt/root/6.20.04' >> .bashrc
echo 'cd $ROOTSYS/bin' >> .bashrc
echo 'source thisroot.sh' >> .bashrc
echo 'cd' >> .bashrc
```


### 2. パッケージマネージャーで入れる方法
1. と同様に, homebrewをいれると,
```
brew install root
```

### 3. Virtual machine でやる方法
Geant4 virtual machineにROOTも入っているので, こちらをつかう
https://indico.cern.ch/event/865808/page/19021-geant4-virtual-machine