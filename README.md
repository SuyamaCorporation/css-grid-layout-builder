# CSS Gridレイアウト ビジュアルビルダー

CSS Gridレイアウトをビジュアルに設計してCSSコードを自動生成するツール。列数（1-12）・行数（1-8）・ギャップ設定、セルのクリック/ドラッグ選択でのgrid-area定義、カスタム列幅（fr/px/minmax混在）のプリセット、完全なCSS+HTMLコード自動生成とクリップボードコピーを備えたデザイン支援アプリ。

## 使い方

1. スライダーで列数・行数・ギャップを設定し、グリッドプレビューを確認する
2. セルをクリック/ドラッグで選択 → エリア名を入力 → 「設定」ボタンでgrid-areaを定義する
3. 生成されたCSS・HTMLコードを「コピー」ボタンでクリップボードにコピーして使用する

## 技術スタック

- 静的SPA（HTML/CSS/JavaScript）
- Tailwind CSS CDN
- CSS Grid（display:grid・grid-template-columns/rows/areas）のリアルタイムプレビュー
- マウスドラッグによる複数セル選択（mousedown/mouseenter イベント）
- localStorage：グリッド設定・定義済みエリア永続化
