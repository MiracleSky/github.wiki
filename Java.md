# Eclpse
## Gradle
### エラー
#### エラー: 17は無効なソース・リリースです
EclipseでJava17を選択し、SpringBootプロジェクトを作成。 Gradleタスクから build を実行するとエラーになる。
原因は Eclipse の設定で Gradle のJavaホームが Java11に設定されているから。

### ビルドバージョンを表示する
Spring Boot / Gradleプロジェクトでプロジェクトのバージョン/Gitのコミットハッシュ/ビルド日時をアプリケーション内で表示する
https://yusuke.blog/2022/04/03/3249

サンプルでは IndexController クラスを利用しているが、
おそらくControllerAdviceとかで横断すればすべての画面にバージョン表示することも可能。

また、build.gradle で gitの情報も表示するようにしているが、git未使用の場合はこの部分を削除すれば問題なく動作する。

あくまで jar 内のclassの情報を参照しているので、開発環境では確認出来ない。（取得処理の結果がnullになる）

# イディオム

## for文
```java
for (int i = 0; i < list.size(); i++) {
  System.out.println(list.get(i));
}
```
`void main() {`

``
