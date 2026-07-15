# スマホだけでAPKを作る方法

1. GitHubで無料アカウントを作成します。
2. 新しいリポジトリを作成し、このZIPの中身をアップロードします。
3. リポジトリの「Actions」を開きます。
4. 「Build Android APK」を選び、「Run workflow」を押します。
5. 完了後、実行結果の下にある「Artifacts」から `ZangyoCalendar-debug-apk` をダウンロードします。
6. ZIPを展開し、`app-debug.apk` をXperiaへインストールします。

Android側でブロックされた場合は、設定から使用しているブラウザまたはファイルアプリに「不明なアプリのインストール」を一時的に許可してください。
