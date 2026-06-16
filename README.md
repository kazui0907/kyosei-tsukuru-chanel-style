# 株式会社共生 × CHANEL Style — テストモック

https://kyosei-tsukuru.com/ のサイトコンセプトを、[CHANEL.com/jp](https://www.chanel.com/jp/) のデザイン言語で
作り直したトップページ単体モック。

## 概要

- **クライアント**: 株式会社共生 / 共生サポートセンター
- **業種**: 高齢者・独居者向け 生活支援・身元保証・死後事務・後見サービス
- **トーン**: 純白×モノクロ／大胆な余白／英文セリフ + 和文セリフ
- **構成**: HERO → PHILOSOPHY → COLLECTION(4) → NUMBERS → EDITORIAL → GALLERY → JOURNAL → CTA → FOOTER
- **画像**: Unsplash 直リンク（人物なし。建築・空間・質感の写真で構成）

## カラーパレット

| 変数 | 値 | 用途 |
|------|----|----|
| `--white` | `#ffffff` | 背景 |
| `--black` | `#000000` | 強調背景 |
| `--ink` | `#1a1a1a` | 本文テキスト |
| `--grey` | `#8a8a8a` | サブテキスト |
| `--line` | `#d8d8d8` | 罫線・ボーダー |
| `--paper` | `#fafaf9` | セクション背景 |

## フォント

- 見出し（英文）: Cormorant Garamond 300/400/italic
- 本文（和文）: Noto Serif JP 200/300/400
- ユーティリティ: Inter 300/400

## ローカルプレビュー

```bash
cd /Users/apple/scripts/ai-employee/k.ryochiku/assets/products/kyosei-tsukuru-chanel-style
open index.html
```

## 注意事項

これは **テストモック** であり、本番運用前提ではありません。
画像はすべて Unsplash プレースホルダー。本制作時は実際の写真に差し替えること。

## 制作情報

- 制作日: 2026-06-16
- 制作: WEBクリエイティブ部「アオ」（LTSグループ AI社員システム）
- 元サイト: https://kyosei-tsukuru.com/
