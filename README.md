# やさしいタスク

ブラウザーだけで使えるタスク管理ページです。タスクは利用中のブラウザーの`localStorage`に保存されます。

## GitHub Pages

このリポジトリには、`main`ブランチへのpush時にサイトをデプロイするGitHub Actionsワークフローがあります。初回のみ、GitHubのリポジトリ設定で **Settings → Pages → Build and deployment → Source** を **GitHub Actions** に設定してください。その後は`main`へのpushで自動的に更新されます。

## 更新版の保存

公開中の内容は`index.html`です。更新を公開するときは、変更後のHTMLを`index.html`へ反映し、同じ内容を`versions/v1.0.1.html`のようにバージョン番号付きで保存してください。既存のバージョンファイルは上書きせず、更新ごとに新しいファイルを追加します。
