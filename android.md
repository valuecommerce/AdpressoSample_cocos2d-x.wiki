###AdpressoCocosSample for Android

AdpressoをAndroidに組み込むサンプルです

JNIを使ってAdpressoライブラリを実行するサンプル実装になります

*注意*：
**以前のCocos2d-xのプラグイン機構を利用してのサンプルは
Cocos2d-xのPlugin-X廃止により、サポートされなくなりました**

組み込み方法
=========
- cocos2dディレクトリーを AdpressoCocosSample/ の下にコピー.
  cocos new で新しいプロジェクトを作成し、その下のcocos2dをコピーすることを推奨します。

- build.gradleに下記を追加しGooglePlayServiceを有効にする(X.X.XはGppglePlayServiceのバージョン)


  ```
  compile 'com.google.android.gms:play-services:X.X.X'
  ```

- build.gradleに下記を追加しAdpressoライブラリを有効にする

  - リポジトリ情報を追加します

  ```
  repositories {
    maven {
      url 'https://valuecommerce.github.io/Adpresso_repository/'
    }
  }
  ```

  - ライブラリを追加します

  ```
  compile 'com.valuecommerce.android:android-sdk:2.0.0'
  ```

- cocos compile を実行してください。

  **NDKのバージョンは10eをご利用ください。**

  **AndroidSDKのバージョンをbuild.gradleのcompileSdkVersionに合わせてください**
```
$ cocos cpmpile -p android --android-studio
```

- Cocos2d-xからJNI経由でAdpressoライブラリを呼び出します


Tips
====

インポートした時にAndroidStudioのバージョンによりプラグインのバージョンアップのメッセージが出ることがありますので その場合はアップデートを実施してください

![gradle-plugin-update](images/gradle-plugin-update.png)
