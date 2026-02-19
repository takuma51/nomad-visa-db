# 🌍 ノマドビザDB

**デジタルノマドビザ比較データベース** — 東南アジア・欧州 10カ国のノマドビザを一覧比較

🔗 **公開URL**: https://takuma51.github.io/nomad-visa-db/

---

## 概要

フリーランサー・リモートワーカー向けに、各国のデジタルノマドビザ情報をまとめた静的サイトです。

### 掲載国

| エリア | 国 |
|--------|-----|
| 🌏 東南アジア | タイ（DTV）、マレーシア（DE Rantau）、インドネシア（セカンドホームビザ）、フィリピン（9G/SRRV）、ベトナム（E-Visa） |
| 🇪🇺 欧州 | ポルトガル（D8）、エストニア（DNV）、ドイツ（Freiberufler）、クロアチア（DNV）、スペイン（Startup Act） |

### 比較項目

- 申請費用（USD換算）
- 月収・資産要件
- 滞在可能期間（最大延長含む）
- 申請難易度（易・中・難）
- 処理期間目安
- 税制優遇の有無
- 申請要件一覧
- 各国の特長・注意事項

### 機能

- **エリアフィルター**（東南アジア / 欧州）
- **難易度フィルター**（易 / 中 / 難）
- **国名・ビザ名 検索**
- **列ソート**（費用・月収・滞在期間・難易度・処理期間）
- **詳細モーダル**（クリックで全情報を表示）

---

## ファイル構成

```
nomad-visa-db/
├── index.html        # メインUI（ダークテーマ・日本語）
├── data/
│   └── visas.json    # ビザデータ（JSON）
└── README.md         # このファイル
```

---

## データ更新方針

### 更新タイミング

- 各国のビザ制度に変更があったとき（随時）
- 四半期ごとの定期レビュー（3月・6月・9月・12月目安）
- コミュニティからのPRがあったとき

### データ追加・修正方法

`data/visas.json` を編集してPull Requestを送ってください。

#### 新規ビザの追加フォーマット

```json
{
  "id": "xx-visatype",
  "country": "国名（日本語）",
  "country_en": "Country Name",
  "flag": "🏳️",
  "area": "東南アジア or 欧州",
  "visa_name": "ビザ正式名称",
  "stay_duration_months": 12,
  "extendable": true,
  "max_duration_months": 24,
  "cost_usd": 100,
  "income_requirement_monthly_usd": 2000,
  "income_note": "補足説明",
  "difficulty": "易 or 中 or 難",
  "difficulty_score": 1,
  "processing_days_min": 30,
  "processing_days_max": 60,
  "remote_work_allowed": true,
  "tax_benefit": false,
  "tax_note": "税務に関するメモ",
  "requirements": ["要件1", "要件2"],
  "highlights": ["メリット1", "メリット2"],
  "official_url": "https://...",
  "notes": "備考・注意事項",
  "last_updated": "YYYY-MM-DD"
}
```

### 情報の正確性について

- 掲載情報は参考目的です。ビザ要件は予告なく変更されます。
- 申請前に必ず各国の公式サイトまたは大使館で最新情報を確認してください。
- 費用はUSD換算目安であり、為替レートにより変動します。

---

## GitHub Pages 公開設定

### 設定手順

1. GitHub リポジトリの **Settings** タブを開く
2. 左サイドバー **Pages** をクリック
3. **Source** を `Deploy from a branch` に設定
4. **Branch** を `main`（または `master`）、フォルダを `/ (root)` に設定
5. **Save** をクリック

数分後に `https://<username>.github.io/<repository-name>/` で公開されます。

### カスタムドメインの設定（任意）

1. Pages 設定の **Custom domain** 欄にドメインを入力
2. DNS に CNAME レコードを追加（`<username>.github.io` を向ける）
3. **Enforce HTTPS** を有効にする

---

## ライセンス

データは [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) — 出典を明記すれば自由に利用可能。
