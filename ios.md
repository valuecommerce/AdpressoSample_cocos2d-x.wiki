###AdpressoCocosSample for iOS


AdpressoをiOSに組み込むサンプルです

*注意*：
**Cocos2d-xのプラグイン機構を利用してのサンプルは
Cocos2d-xのPlugin-X廃止により、今後サポートされなくなる可能性があります**

組み込み方法
=========

- cocos2dディレクトリーを adlantisSample/ の下にコピー.
  cocos new で新しいプロジェクトを作成し、その下のcocos2dをコピーすることを推奨します。
- adlantis ディレクトリー を adlantisSample/cocos2d/plugin/plugins/ の下にコピーしてください。
- 実行方法
  - adlantisSample/proj.ios/adlantisSample.xcodeproj をクリックしてXcodeでプロジェクトを開いてください。
  - Security.framework , SystemConfiguration.framework , libiconv をリンクしてください。
  ![link_binary](images/link_binary.png)
  - **注意:** 64-bitをビルドするために, `issue navigator` で`cocos2d_libs.xcodeproj`と`PluginProtocol.xcodeproj` を選択して "Validate project Settings. Update to recommended settings"がポップアップします、そのメニューで"Perform Changes" ボタンをクリックして実行してください。
  - プロジェクトをビルドし、実行してください。
  - **Xcode7以上をお使いの場合、「Build Settings」→「Build Options」→「Enable Bitcode」をNoに設定してく ださい。  これは現状のCocos2d-xがBitcodeをサポートしていないためです。将来的にCocos2d-xがサポー トをした場合はAdlantisのSDKは対応済みですのでこの設定をYesにしてください。**
  ![Bitcode](images/bitcode_enable.png)
