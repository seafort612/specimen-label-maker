# ミスターラベラー・Mr. Labeler
"Insect Specimen Label Maker / 昆虫標本ラベル作成ツール" (v4.4)

ブラウザだけで完結する、昆虫標本・生物標本向けの採集ラベル作成・自動面付けWebアプリです。

## ファイル
- `index.html`：アプリ本体（v4.4 ベース＋フッターリンク）
- `guide.html`：使い方ガイド
- `privacy.html`：プライバシーポリシー

## 公開URL
- https://seafort612.github.io/specimen-label-maker/

## 注意事項
- ローカルHTML（`file://`）で開くと外部APIが制限される場合があります。HTTPS（GitHub Pages等）での利用を推奨します。
- フォント：Tinos (Apache 2.0) / BIZ UDPMincho (SIL OFL 1.1) via Google Fonts。

## 更新履歴（主な改善）
- 印刷リスト「全消去」直後に数秒間復元できる「元に戻す」トースト通知を追加
- 設定パネルに「デフォルトに戻す」ボタンを追加（日英対応）
- ハガキサイズの用紙余白初期値を 4mm に調整（4列×11行・44枚/頁）
- Chromeでの印刷・PDF保存時に最下行のラベル枠と文字がズレる不具合を修正（印刷時 `zoom` 描画へ切り替え）
