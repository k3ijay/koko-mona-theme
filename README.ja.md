# koko-mona-theme

[English](README.md) | **日本語**

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![For: Markdown Preview Enhanced](https://img.shields.io/badge/for-Markdown%20Preview%20Enhanced-0969da.svg)](https://shd101wyy.github.io/markdown-preview-enhanced/)

VS Code の拡張機能 **Markdown Preview Enhanced (MPE)** に、GitHub および [QLMarkdown](https://github.com/sbarex/QLMarkdown) 風の外観を適用できるドロップインテーマ（既存環境を大きく変えず、ファイルを貼り付けるだけですぐ使えるテーマ）です。

名前の由来は、GitHub のマスコット猫「**Mona**」と、日本語の「**ここもな**」（「ここもね」「ここもそうだよね」といった意味合い）を掛けた言葉遊びです。「ここ（お使いの環境）でも GitHub と同じ見た目になる」という意味を込めています。

## `koko-mona` を選ぶ理由

- **1 ファイルでライト／ダーク両対応** — VS Code 内ではエディタのテーマ（`body.vscode-dark` / `body.vscode-high-contrast`）に追従し、単体 HTML エクスポートでは OS の `prefers-color-scheme` に自動フォールバックします。
- **純正風の GitHub Alerts** — MPE が出力する `.callout[data-callout=...]` を、背景透明・左側の縦線・公式 Octicons SVG アイコンのスタイルに整えます。
- **GitHub Primer & PrettyLights 配色** — ライト／ダーク双方の Prism.js シンタックスハイライトを内蔵し、`diff` の追加・削除カラーも公式値に合わせています。
- **書き出し時も崩れにくい** — プレビューのリサイズ、HTML エクスポート、PDF 印刷、PNG / JPEG 書き出しに対応しています。
- **サイズ調整が簡単** — `font-size` の 1 行を変えるだけで、文書全体が `em` 基準でバランスよく拡大・縮小します。

## クイックスタート

1. VS Code でコマンドパレット（`Cmd + Shift + P` / `Ctrl + Shift + P`）を開きます。
2. **`Markdown Preview Enhanced: Customize CSS (Global)`** を実行します。
   - macOS / Linux（新しいバージョン）：`~/.local/state/crossnote/style.less`
   - 旧バージョン：`~/.mume/style.less`
3. [`style.less`](style.less) の内容をそのまま貼り付けて保存します。
4. MPE のプレビューを再読み込み（または開き直し）します。

## 推奨設定

内蔵プレビューテーマとの干渉を避けるため、VS Code の `settings.json` に以下を追加してください。

```json
{
  "markdown-preview-enhanced.previewTheme": "none.css",
  "markdown-preview-enhanced.codeBlockTheme": "auto.css"
}
```

### 任意設定

- **改行の扱い**：GitHub / QLMarkdown と同じ挙動（単一改行を `<br>` にしない）にしたい場合は、`"markdown-preview-enhanced.breakOnSingleNewLine": false` を設定してください。

## カスタマイズ

### 全体の表示サイズを変える

`style.less` 内の `.markdown-preview.markdown-preview` にある `font-size` を変更するだけで、見出し・引用・水平線・インラインコード・`kbd` などのサイズが一括で変わります。

```less
.markdown-preview.markdown-preview {
  font-size: 14px; // 例: 13px, 15px, 16px
}
```

## 既知の制限

- **シンタックスハイライトの粒度**：MPE は **Prism.js**（正規表現ベース）を使用するのに対し、GitHub は **PrettyLights**（TextMate 文法ベース）を使用しています。色自体は GitHub 公式パレットに合わせていますが、トークナイザの違いにより一部の要素（TypeScript のテンプレート文字列補間、型名、一部演算子など）の色付けが純正と異なる場合があります。

## 元テーマとの変更点

[`sbarex/QLMarkdown`](https://github.com/sbarex/QLMarkdown) の `default.css` からの変更点（最終更新：`2026-12-27`）：

- セレクタを `.markdown-body` / `article` から MPE の `.markdown-preview.markdown-preview` 向けに移植
- ダークモード判定を VS Code / MPE のテーマクラス（`body.vscode-dark`、`body.vscode-high-contrast`、`body[data-preview-theme="dark"]`）優先に変更し、VS Code 外向けに `:root:has(...)` と `prefers-color-scheme` フォールバックを追加
- ライト／ダーク配色を GitHub Primer に合わせて更新
- MPE の `.callout[data-callout=...]` 形式のアラートを Octicons SVG アイコンと GitHub 配色に再スタイル
- GitHub PrettyLights 配色と公式 `diff` カラーによる Prism.js シンタックスハイライトルールを追加
- `blockquote` の背景・枠線・余白をリセットし、インライン `code`、`kbd`、`mark`、`strong`/`b`、`th`/`td`、`dt` の文字色を修正
- 基準タイポグラフィを `em` 単位の `14px` に調整
- 902px 以上の枠線余白（角丸 `6px`・内外同色）、HTML エクスポート時の中央寄せ干渉、上部の白い帯（マージン相殺）を修正
- テーブルの折り返しルールおよび `@media print` スタイル（ライト配色固定、背景色維持、`pre` 折り返し、`thead` 繰り返し、改ページ制御）を追加

## クレジット・ライセンス

- **ベースとなるスタイルシート**：[QLMarkdown (`sbarex/QLMarkdown`)](https://github.com/sbarex/QLMarkdown) の `default.css`
  - Copyright (c) sbarex
- **改変部分**：
  - Copyright (c) 2026 k3iJay ([@k3ijay](https://github.com/k3ijay))
- **ライセンス**：**GNU General Public License v3.0 (GPL-3.0)** — 詳細は [LICENSE](LICENSE) を参照してください。

本プロジェクトは `sbarex/QLMarkdown` の派生物として、GPL-3.0 のもとで無保証で配布されています。
