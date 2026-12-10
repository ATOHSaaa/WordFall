# PedantryFall（衒学の滝）

外部の Google Apps Script（GAS）から語彙データを取得し、画面上に語句が滝のように流れ落ちるビジュアライゼーションを表示する静的 Web ページです（ページタイトル: PedantryFall - 衒学の滝）。

## 公開URL・デモ

- [https://atohsaaa.github.io/WordFall/](https://atohsaaa.github.io/WordFall/)（GitHub Pages）

## 主な機能

- Google Apps Script（GAS）の Web アプリ URL から JSON 形式の語彙リストを取得する
- 取得した各語句を、ランダムな横位置・落下速度で画面上部から落下させる CSS アニメーション
- 語句はリンクとして表示され、クリックすると別タブで `url` 先を開く
- ホバー時に文字色と太さが変わる
- データ取得に失敗した場合は、画面上にエラーを示すメッセージを表示する

## 使い方

1. [公開URL](https://atohsaaa.github.io/WordFall/)をブラウザで開く
2. 流れ落ちる語句をクリックすると、紐づいたページが新しいタブで開く

語彙データの内容やリンク先は、`index.html` が参照する GAS 側の実装に依存します（本リポジトリには GAS のソースは含まれていません）。

## ローカルでの動かし方

ビルドツールや `package.json` はありません。`index.html` のみで動作します。

### ファイルを直接開く

```bash
# 例: Linux で既定のブラウザから開く
xdg-open index.html
```

`fetch` で外部 URL（GAS）にアクセスするため、ブラウザやファイルの開き方によっては CORS 等の制限でデータ取得に失敗することがあります。その場合はローカル HTTP サーバー経由での確認を推奨します。

### 簡易 HTTP サーバーで配信する

Python 3 が入っている環境では、リポジトリのルートで次を実行します。

```bash
python3 -m http.server 8000
```

ブラウザで [http://localhost:8000/](http://localhost:8000/) を開きます。

### データソース URL の変更

`index.html` 内の `gasUrl` 定数に、語彙 JSON を返す GAS Web アプリの URL を設定します。GAS は `{ word, url }` のオブジェクトを要素とする JSON 配列を返す想定です。

## 使っている技術

- HTML5
- CSS（`@keyframes` による落下アニメーション）
- JavaScript（`fetch` API、DOM 操作）
- [Google Apps Script](https://developers.google.com/apps-script)（外部データ API、本リポジトリ外）

## 作者

伊藤祥太（あとーす）

- Web: [https://atohs.me](https://atohs.me)
- X: [@atohsaaa](https://x.com/atohsaaa)