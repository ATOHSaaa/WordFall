# WordFall

**PedantryFall - 衒学の滝** と同じ UI の静的ページで、[物書きのための語彙辞典](https://scrapbox.io/monokaki-goi-jiten/)に収録されている語彙が、画面上から滝のように流れ落ちてくるビジュアライゼーションです（GitHub リポジトリ説明より）。

## 関連リポジトリ（PedantryFall）

[ATOHSaaa/pedantryfall](https://github.com/ATOHSaaa/pedantryfall) が **衒学の滝（PedantryFall）** の本体です。`index.html` の HTML・CSS・JavaScript は本リポジトリと同一で、**参照する GAS Web アプリ（`gasUrl`）だけが異なります**。

| | **WordFall（本リポジトリ）** | **pedantryfall** |
| --- | --- | --- |
| GitHub 説明 | 物書きのための語彙辞典に収録されている語彙が降ってきます。 | 衒学の滝です |
| 公開 URL | https://atohsaaa.github.io/WordFall/ | https://atohsaaa.github.io/pedantryfall/ |
| 語句のリンク先（GAS 経由） | Scrapbox（`scrapbox.io/monokaki-goi-jiten/…`） | 主に Wikipedia（`ja.wikipedia.org/…`） |

ブラウザのタブタイトルはどちらの Pages も **PedantryFall - 衒学の滝** です。リポジトリ名 **WordFall** は GitHub 上の配布用リポジトリ名で、表示名の PedantryFall とは別です。

## 公開URL・デモ

いずれも GitHub Pages（`main` ブランチルート、`status: built`、カスタムドメインなし）で配信しています。

| URL | 確認結果（2026-12-10） |
| --- | --- |
| https://atohsaaa.github.io/WordFall/ | HTTP 200、`index.html`（タイトル PedantryFall - 衒学の滝）を返す |
| https://atohsaaa.github.io/pedantryfall/ | HTTP 200（姉妹デプロイ・別データソース） |

## 主な機能

- Google Apps Script（GAS）の Web アプリ URL から JSON 形式の語彙リスト（`{ word, url }` の配列）を取得する
- 約 0.2 秒ごとに語句をランダムに選び、ランダムな横位置で落下アニメーション（約 20〜40 秒）させる
- 語句はリンクとして表示され、クリックすると別タブで辞典ページなどを開く
- ホバー時に文字色と太さが変わる
- データ取得に失敗した場合は、画面上にエラーを示すメッセージを表示する

## 使い方

1. [https://atohsaaa.github.io/WordFall/](https://atohsaaa.github.io/WordFall/) をブラウザで開く
2. 流れ落ちる語句をクリックすると、紐づいたページが新しいタブで開く

語彙リストの中身と更新は、本リポジトリに含まれない GAS 側に依存します。

## ローカルでの動かし方

ビルドツールや `package.json` はありません。`index.html` のみで動作します。

### ファイルを直接開く

```bash
# 例: Linux で既定のブラウザから開く
xdg-open index.html
```

`fetch` で GAS にアクセスするため、`file://` ではブラウザによってデータ取得に失敗することがあります。その場合は下記の HTTP サーバーを使ってください。

### 簡易 HTTP サーバーで配信する

```bash
python3 -m http.server 8000
```

ブラウザで [http://localhost:8000/](http://localhost:8000/) を開きます。

### データソース URL の変更

`index.html` 内の `gasUrl` に、語彙 JSON を返す GAS Web アプリの URL を設定します。

## 使っている技術

- HTML5
- CSS（`@keyframes` による落下アニメーション）
- JavaScript（`fetch` API、DOM 操作）
- [Google Apps Script](https://developers.google.com/apps-script)（外部データ API、リポジトリ外）

## 作者

伊藤祥太（あとーす）

- Web: [https://atohs.me](https://atohs.me)
- X: [@atohsaaa](https://x.com/atohsaaa)