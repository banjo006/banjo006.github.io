# Noto Sans Symbols 記号一覧

Google Fontsの[Noto Sans Symbols](https://fonts.google.com/noto/specimen/Noto+Sans+Symbols)と[Noto Sans Symbols 2](https://fonts.google.com/noto/specimen/Noto+Sans+Symbols+2)に収録された3,719文字（重複、空白、制御文字を除く）を並べた一覧ページです。記号をクリックするとコピーできます。

**公開ページ：** https://banjo006.github.io/

## できること

- 日本語、英単語、文字コードで記号を検索（例：矢印、arrow、2605）
- 文字、U+コード、HTML表記のいずれかでコピー
- フォントごとに絞り込み
- 複数の記号をためて、まとめてコピー
- 矢印、図形・星、チェス、点字などの種類別に表示

日本語での検索は、主な言葉と種類名に対応しています。

## Figmaでの使い方

1. 公開ページで記号をクリックしてコピーします。
2. Figmaのテキストに貼り付けます。
3. ページに表示されたフォント（Noto Sans Symbols または Noto Sans Symbols 2）に変更します。

フォントが一覧に出ない場合は、Google Fonts（[Symbols](https://fonts.google.com/noto/specimen/Noto+Sans+Symbols)／[Symbols 2](https://fonts.google.com/noto/specimen/Noto+Sans+Symbols+2)）からダウンロードしてインストールしてください。

## ファイル構成

| ファイル | 内容 |
|---|---|
| `index.html` | ページ本体 |
| `symbols.json` | 記号のデータ（文字コード、Unicode名、種類、収録フォント） |
| `NotoSansSymbols-Variable.woff2` | フォント（Google Fonts配布のTTFをWOFF2に変換） |
| `NotoSansSymbols2-Regular.woff2` | フォント（Google Fonts配布のTTFをWOFF2に変換） |
| `LICENSE` | ページのコードのライセンス（MIT） |
| `OFL.txt` | フォントのライセンス全文 |
| `UNICODE-LICENSE.txt` | 記号名データのライセンス全文 |
| `404.html` | 存在しないURLを開いたときの画面 |

## 手元で開く

`index.html`を直接開くと、ブラウザの制限で一覧を読み込めません。このフォルダで簡易サーバーを起動し、http://localhost:8000 を開いてください。

```sh
python3 -m http.server 8000
```

## ライセンス

対象ごとにライセンスが異なります。

| 対象 | ライセンス | 著作権表示 |
|---|---|---|
| ページのコード（`index.html`、`404.html`） | [MIT License](LICENSE) | Copyright (c) 2026 Koga Tatsuro |
| フォント（`NotoSansSymbols-Variable.woff2`、`NotoSansSymbols2-Regular.woff2`） | [SIL Open Font License 1.1](OFL.txt) | Copyright 2022 The Noto Project Authors (https://github.com/notofonts/symbols) |
| `symbols.json`の記号名 | [Unicode License V3](UNICODE-LICENSE.txt) | Copyright © 2001–2026 Unicode, Inc. |

`symbols.json`の種類分けなど、記号名以外の部分はMIT Licenseです。

Noto is a trademark of Google LLC. このページはGoogleおよびUnicode, Inc.の公式のものではありません。
