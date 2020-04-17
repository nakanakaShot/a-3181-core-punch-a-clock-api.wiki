# はじめに
本プロジェクトはIntelliJを使用し、下記プラグイン導入を推奨しています

# 導入プラグイン
- [Lombok](https://plugins.jetbrains.com/plugin/6317-lombok)
- [Save Actions](https://plugins.jetbrains.com/plugin/7642-save-actions)
- [QAPlug-FindBugs](https://plugins.jetbrains.com/plugin/4597-qaplug--findbugs)
- [CheckStyle-IDEA](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea)

# 導入後の設定やルール
## Lombok
インストール後、
File -> Settings -> Build,Excution,Depoyment -> Compiler -> Annotaion Proccessors
を開いて、Enable annotation proccessingをチェックしてください

## Save Actions
インストール後、
File -> Settings -> Other Settings -> Save Actions
を開いて、General,Formatting actionsの下記をチェックすることを推奨します。
- Activate save actions on save (before saving earch file, performs the configured actions below)
- Optimize imports
- Reformat file

## QAPlug-FindBugs
gradle build実行時に自動的にチェックが入るように設定していますので、取り立ててマストの設定はありません。

事前に手元で確認したい場合は、二つ方法があります。

- 確認対象のパッケージやファイルを右クリック -> Analyze -> Analyze Code
- IntelliJのGradle画面の「Tasks」からcheckを実行

## CheckStyle-IDEA
gradle build実行時に自動的にチェックが入るように設定していますので、取り立ててマストの設定はありません。

事前に手元で確認したい場合は、二つ方法があります。

- IntelliJのgit commit画面 -> before commits のScan with checkstyleをチェックしておくと自動的にチェックがかかる
- IntelliJのGradle画面の「Tasks」からcheckを実行
