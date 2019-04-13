# フォレスドンのみなさまへ - Mastodon v2.8.0 のざっくりまとめ

3か月ぶりに Mastodon のマイナーバージョンアップがリリースされ、今回もたくさんの機能追加や改修が入りました。今回もわかりやすい変更をいくつかピックアップしておきますね♪

## アンケート機能

アンケートを作成して他の人達に投票してもらう機能が追加されました！ v2.8.0 の目玉機能かと思います♪

![poll01](https://user-images.githubusercontent.com/32974885/56079258-f8f6b300-5e2c-11e9-9996-9f4e4dbc7351.gif)

投票する側はこんな感じです。

![poll02](https://user-images.githubusercontent.com/32974885/56079259-fd22d080-5e2c-11e9-924d-6962b21f045f.gif)

項目は4つまでで、手打ちすればカスタム絵文字も使えるようです♪

![image](https://user-images.githubusercontent.com/32974885/56079285-6571b200-5e2d-11e9-912d-30378864cc6c.png)

## 注目のハッシュタグ機能

プロファイルディレクトリとは別に、アカウントのページに掲載できるハッシュタグを設定できるようになりました！

![profile-hashtag03](https://user-images.githubusercontent.com/32974885/56079323-d2854780-5e2d-11e9-8b03-5af443c67de3.png)

設定画面の「プロフィール」「注目のハッシュタグ」から設定できます。

![profile-hashtag01](https://user-images.githubusercontent.com/32974885/56079321-cf8a5700-5e2d-11e9-952c-92835e2ed619.png)

プロファイルディレクトリはフォレスドンサーバー全体の注目のハッシュタグだったのに対して、わたしはこのハッシュタグが好きなんだ！と、アカウント単位で宣言できる機能……みたいな感じでしょうか？


## 【いい地味！】複数画像の一括アップロード機能

画像のアップロードが4つまとめてできるようになりました！とてもいい地味です！

![multiple-upload](https://user-images.githubusercontent.com/32974885/56079354-34de4800-5e2e-11e9-8def-4a0b0ab3f6e1.gif)

## 【いい地味！】トゥートのリンクをコピーする機能

トゥートのメニューから、そのトゥートへのリンクをさっとコピーできるようになりました！

![copylink](https://user-images.githubusercontent.com/32974885/56079373-77078980-5e2e-11e9-9550-20346fda5d00.gif)

## フォレスドン独自改造

Mastodon v2.8.0 の機能追加とは別に、今回フォレスドンでは以下の改造を施しました。

- 新規アカウントで一番最初にログインした時の画面に「ローカルタイムライン」も表示されるようにしました ([commit: 05421b8](https://github.com/kedamaDQ/mastodon/pull/32/commits/05421b8969c2857fa7cf388d4456162dc95e0a68))
- 背景透過テーマを作りなおしました (Thanks! [@ka_ri_n@foresdon.jp](https://foresdon.jp/@ka_ri_n))

## というわけで……

今回もほんの一部のわかりやすい機能を紹介してみました。その他の機能追加や変更については https://github.com/tootsuite/mastodon/releases/tag/v2.8.0 を参照してみてください♪
