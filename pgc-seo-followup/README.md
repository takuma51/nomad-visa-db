# PGC留学センター SEOフォローアップ調査プロジェクト

**対象サイト:** https://pheelgood.co.jp/

## 概要

PGC留学センターのSEO現状調査・改善提案・フォローアップ資料作成専用プロジェクト。
SEGOやnyappuなど他プロジェクトとは独立して管理する。

## ディレクトリ構成

```
pgc-seo-followup/
├── data/
│   ├── raw/
│   │   ├── youtube/        # YouTube動画・チャンネルデータ
│   │   ├── website/        # サイト構造・コンテンツデータ
│   │   └── search-console/ # Google Search Consoleデータ
│   └── processed/          # 加工済みデータ
├── scripts/                # データ収集・処理スクリプト
├── analysis/               # 分析レポート・メモ
├── deliverables/           # クライアント提出資料
└── prompts/                # 分析・生成に使用したプロンプト
```

## 作業ルール

- `data/raw/` には生データのみを置き、加工しない
- `data/processed/` には分析用に整形したデータを置く
- `deliverables/` にはクライアント提出前の最終版のみを置く
- `prompts/` には再利用・改善のためプロンプトをバージョン管理する
