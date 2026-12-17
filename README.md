# zenn-content

Zenn に載せる記事と画像を置くリポジトリです。main へ push すると、Zenn の GitHub 連携で反映されます。

Zenn CLI の使い方: [📘 How to use](https://zenn.dev/zenn/articles/zenn-cli-guide)

## プレビュー

zenn-cli の版は `package.json` で 0.5.20 に固定しています。zenn-cli 0.5.20 は Node.js 22.12 以上で動きます。

```sh
npm install
npx zenn preview
```

`package-lock.json` はまだ置いていないので、zenn-cli が使うほかのパッケージの版は `npm install` した時点で決まります。

## 記事と画像の名前

- 記事は `articles/YYYYMMDD-<slug>.md` に置きます。`<slug>` には英小文字・数字・`-` だけを使います。拡張子を除いたファイル名が Zenn の slug になります（例: `articles/20260101-my-first-article.md`）。
- 画像は `images/` に置き、本文からは `/images/<ファイル名>` で参照します。
- 2026-09-27 以降の記事の画像は `NN_YYYY-MM-DD_<記事の短い名前>_<種類>.png` です。`NN` は本文に出る順の 2 桁、種類は `hero`・`infographic`・`fig1`・`illustration-<内容>` などです（例: `images/01_2026-10-10_sales-dm_hero.png`）。
- それより前の記事の画像は、`YYYY-MM-DD_<名前>_<種類>.png`・`YYYYMMDD-<slug>_<種類>.png`・記事ごとのフォルダ（`images/20260724-opus-4-8-thinking-only-hang/`）が混ざったまま残っています。

## 公開と下書きの切り替え

記事の front matter の `published` で決まります。

- 公開する: `published: true` にして main へ push します。commit の件名は `publish: <記事のタイトル>` にしています。
- 下書きに戻す: `published: false` にして main へ push します。

## Zenn の投稿数の上限に当たったとき

Zenn の投稿数の上限に当たった記事は、`published: false` に戻して Zenn での公開を見送り、Qiita や note など別の媒体で公開します（2026-09-30 と 2026-10-05 にこの扱いをしました）。
