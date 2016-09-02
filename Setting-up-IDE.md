## 開発環境を整える

### 1. eclipseのインストール
まず，eclipseをインストールします．既にインストールされている方は飛ばしてください．  
注釈：ここではインストーラを用いてインストールさせているが，zipを落として手動でインストールしても勿論問題ない．  
[ここ](https://wiki.eclipse.org/Eclipse_Installer)から自分のOSと対応するインストーラをダウンロードして実行します．  
インストール可能なエディションが一覧表示されている中から，Eclipse IDE for C/C++ Developersを選択してインストールしてください．  

ここでエラーが出る場合はJavaランタイムがインストールされていない可能性があります．
その際は[ここ](https://java.com/en/download/manual.jsp)から自分のOSに対応するJavaのインストーラをダウンロードしてインストールしてください．  

### 2. SW4STM32のインストール
eclipseのインストールが終わったら，次はSW4STM32のインストールです．このソフトウェアはeclipseの中からインストールすることができます．  
メニューからHelp，Install new softwareを選択して，Available Softwareダイアログを表示します．  
Addボタンを押して，Add repositoryダイアログを表示します．  
Nameには適当な名前（例えば：System Workbench for STM32 - Bare Machine edition）を入力し，Locationにはhttp://www.openstm32.org/Eclipse-updates/org.openstm32.system-workbench.site と入力してOKを押します．
OpenSTM32 toolsの項目にチェックを入れ，Nextをクリックします．あとはわかるでしょう．

### 3. STM32CubeMXのインストール
最後に，STM32CubeMXをインストールします．  
[このページ](http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-configurators-and-code-generators/stsw-stm32095.html)の下の方にGet softwareと書かれたボタンがあるのでそれを押してダウンロードします．登録が必要です．  
ダウンロードが完了したら 2.で行った操作と同様の操作で，Add repositoryダイアログを表示します．  
Nameには適当な名前（例えば：STM32CubeMX）を入力します．  
Locationには触らず，その右のArchiveボタンを押して，先ほどSTのサイトからダウンロードしたSTM32CubeMXのzipファイルを選択して，OKを押します．  
STM32CubeMX_Eclipse_Pluginの項目にチェックを入れ，Nextをクリックします．あとはインストールが完了するまで指示に従ってください．

### 4. Done!
これで開発環境の構築は完了です．簡単でしょ？
