# Daily Terms

IT用語を毎日すこしずつ覚えるための、個人用の学習アプリ（PWA）です。

- 用語の一覧・検索・絞り込み、4択クイズ、毎日5問の確認問題、学習カレンダー
- 用語はJSONで追加できます（アプリの「データ」タブに形式があります）
- 学習記録は端末内（localStorage）、画像は端末内（IndexedDB）に保存し、外部には送信しません

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| index.html | アプリ本体（画面・見た目・動き） |
| manifest.webmanifest | アプリ名・アイコン・起動方法の設定 |
| sw.js | Service Worker（オフライン用のキャッシュ） |
| icon-180.png / icon-192.png / icon-512.png | アイコン |

## 更新するとき

`index.html` の `VER` と `sw.js` の `VERSION` を同じ番号に上げてからコミットします。
