# gyoshin-timer(行軍タイマー集計ツール)

名前と行軍時間(秒)を入力すると、最速者を0秒とした差分秒数(カウント)を自動計算し、ソート可能な表で表示するツールです。

- `index.html` — ツール本体(このファイル1つで完結。ブラウザで開くだけで動作)

## 使い方

1. `index.html` をダブルクリックしてブラウザで開く(またはGitHub Pagesで公開したURLを開く)
2. 各行に名前と行軍時間(秒)を入力(行が足りなければ「＋ 行を追加」)
3. 「計算する」を押すと、最速者を0秒とした差分(カウント)が表示される
4. 表の見出し(順位・名前・行軍時間・カウント)をクリックするとその項目でソートできる

## GitHubで公開する手順

1. https://github.com/new でリポジトリを新規作成(リポジトリ名の例: `gyoshin-timer`、Public を選択)
2. 作成した空のリポジトリ画面で「uploading an existing file」リンクから `index.html` と `README.md` をアップロードしてコミット
3. リポジトリの Settings → Pages を開く
4. 「Build and deployment」の Source を `Deploy from a branch` にし、Branch を `main` / `/(root)` に設定して Save
5. 数分後、`https://<ユーザー名>.github.io/gyoshin-timer/` でツールにアクセス可能になる

以後、内容を修正したい場合は GitHub 上で `index.html` を直接編集(鉛筆アイコン)してコミットすれば、Pages に自動反映されます。
