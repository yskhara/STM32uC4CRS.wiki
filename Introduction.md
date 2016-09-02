## この講座について
この講座では，32ビットマイコンであるSTM32マイコンを例にとって，開発環境の構築から開発までを学ぶ．  
将来的には新入生に対して行いたい．

## 使用するソフトウェア/ハードウェアのリスト：

#### ソフトウェア(PC)
- [Eclipse](https://eclipse.org/) - Javaランタイム上で動く統合開発環境(IDE)．JavaなのでLinuxでもWindowsでもOS Xでも動きます．
- [SW4STM32](http://www.openstm32.org/) - EclipseをSTM32の開発に特化させるためのソフトウェアです．
- [STM32CubeMX](http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-configurators-and-code-generators/stsw-stm32095.html) - プロジェクトの作成に使います．マイコンを初期化するコードを自動で書き出してくれます．
- ([Java](https://java.com) ランタイム) - Eclipseを使うのに必要です．

#### ソフトウェア(マイコン)
- HAL(Hardware Abstraction Layer) ドライバ - マイコンを（若干）抽象的に扱えるようになります．

#### ハードウェア
- 開発ボード - STM32F103C8T6というモデルのSTM32マイコンが搭載された開発ボードです．ブレッドボードに挿せます．
- [ST-Link v2](http://www.st.com/content/st_com/en/products/development-tools/hardware-development-tools/development-tool-hardware-for-mcus/debug-hardware-for-mcus/debug-hardware-for-stm32-mcus/st-link-v2.html) - STM32向けのデバッガ/プログラマです．本講座で用意するものはST社の純正品ではありません．ごめんね
