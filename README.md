# FAQ アコーディオンメニュー

美容液LPの「よくある質問」セクションに組み込むため、独立したコンポーネントとして作成したアコーディオンメニュー。

![アコーディオンメニューのデモ画面](screenshot.png)

## デモ内容

- 質問ボタンをクリックすると回答がスライドして開閉する
- 開閉に合わせて矢印（▼）が180度回転する
- 開閉・矢印ともCSS transitionによるアニメーション付き

## 技術構成

- HTML / CSS / JavaScript（ライブラリ不使用）
- 開閉は `max-height` の切り替えで実装（`display` では transition が効かないため）
- JSは `querySelectorAll` + `forEach` で全ボタンに一括でイベントを設定し、`nextElementSibling` で対応する回答を取得。質問数が増えてもJSの変更は不要
- 矢印は擬似要素 `::after` で実装し、HTMLを汚さない構成

## 使い方

`accordion.html` をブラウザで開く。

## 今後の予定

- 美容液LP（AURÉLIA）のFAQセクションへ組み込み
