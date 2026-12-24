# Research Dashboard

AC-LGAD / EPIC BTOF の解析ToDo・プロット進捗・メモを管理する静的Webアプリです。

## 機能
- Plot List：プロット作成チェックリスト
- Analysis ToDo：タスクの追加・編集・削除、優先度・期限・状態
- Analysis Memo：日付付きメモの追加・編集・削除
- Dashboard：進捗率・カテゴリ別進捗・未完了タスク
- JSONバックアップの書き出し・読み込み

## データ保存について
データはブラウザの `localStorage` に保存されます。同じブラウザ・同じサイトURLで利用してください。
ブラウザデータの削除、別端末・別ブラウザへの変更でデータが引き継がれない場合があります。定期的に「バックアップを書き出す」を実行し、JSONファイルを安全な場所に保管してください。

## GitHub Pagesで公開する手順
1. GitHubで新しいリポジトリを作成します（例：`research-dashboard`）。
2. `index.html` と `README.md` をリポジトリのルートにアップロードします。
3. リポジトリの **Settings → Pages** を開きます。
4. **Build and deployment** の Source を `Deploy from a branch` にします。
5. Branch を `main`、Folder を `/(root)` にして Save します。
6. 表示されたURLを開いて動作を確認します。

## 注意
GitHub PagesのサイトURLは公開されます。localStorageのデータそのものはGitHubリポジトリに送信されませんが、サイトを開ける人はアプリ画面を表示できます。機密情報・個人情報は入力しないでください。
