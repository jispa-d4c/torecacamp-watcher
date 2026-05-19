# トレカキャンプ商品監視・通知システム 実装仕様書 v2

## 0. このドキュメントについて

トレカキャンプ (https://torecacamp-pokemon.com/) のポケモンカード商品を監視し、在庫変動・価格変動を LINE で通知する個人用 Web アプリの実装仕様書。Claude Code に渡して実装してもらう前提で書かれている。

**v2 変更点 (v1 → v2):**
- データストアを Vercel KV → **Supabase (PostgreSQL)** に変更 (Vercel KV はサンセット済み、また価格履歴を持つ要件のため RDB が望ましい)
- 認証も Auth.js + Google → **Supabase Auth (Google Provider)** に統一
- 価格・在庫の履歴テーブルを追加し、価格推移グラフを実装可能に
- 状態の種類が商品ごとに可変であること(4種類〜6種類確認済み)を明示

---

## 1. ゴール

### 機能要件

- 指定した商品の在庫状態 (variant 単位) と価格を 1 時間ごとに監視
- 状態 (例: 【状態A】【状態A-】【状態B+】【状態B】【状態C】【状態D】) ごとに監視したい状態をフィルタ指定可能
  - **状態種類は商品によって可変** (メガゲッコウガは 4 種類、リザードンは 6 種類)
  - フィルタ UI は商品個別の variants から動的に選択肢を生成する
- 以下のイベント発生で LINE 通知
  - 監視対象状態の在庫切れ → 在庫復活
  - 監視対象状態の価格変動 (値下がり・値上がり両方)
  - 価格上限を設定している場合、上限以下になったら強調通知
- Web UI から監視対象の追加・編集・削除
- Google アカウントで認証
- 同一カードの別ページ商品 (例: `【状態A-】ゲッコウガex...` の独立 URL) を半自動でグループ化
- **価格・在庫の履歴を保持し、商品ごとに推移グラフを表示**

### 非機能要件

- 月額運用費 0 円 (各サービスの無料枠で完結)
- モバイルアプリは作らない (Web のみ)
- 個人利用 (他人と共有しない)

---

## 2. 技術スタック (確定事項)

| 役割 | サービス / 技術 | 備考 |
|---|---|---|
| Web UI フレームワーク | Next.js (App Router) | TypeScript |
| ホスティング | Vercel Hobby | 無料 |
| 認証 | Supabase Auth (Google Provider) | Supabase に統一 |
| データストア | Supabase PostgreSQL | 無料枠: 500MB / プロジェクト2つ |
| 監視ロジック実行 | Vercel Functions (API Route `/api/cron/check`) | Hobby 制約があるので Vercel Cron は使わない |
| 定期実行トリガー | GitHub Actions (cron schedule) | 1 時間ごとに API を HTTP GET で叩く |
| 通知 | LINE Messaging API (Push message) | 月 200 通まで無料 |
| 監視対象データソース | トレカキャンプの Shopify 公開 JSON エンドポイント | 認証不要、`{product_url}.js` 形式 |
| グラフ描画 | Recharts または Chart.js | クライアント側で描画 |

### Vercel KV を採用しなかった理由

2026 年現在、Vercel KV プロダクトはサンセット (廃止) されており、新規プロジェクトでは Vercel Marketplace 経由で Upstash / Supabase / Neon を選ぶ必要がある。価格推移グラフ要件があるため、時系列クエリが書きやすい Supabase (PostgreSQL) を採用。

### Supabase を採用するメリット

- PostgreSQL の表現力 (履歴クエリ、集計、JOIN)
- Supabase Auth で Google OAuth が即座に使える(Auth.js セットアップ不要)
- Table Editor でデータを直接確認・編集できる
- 自動バックアップ
- 後でモバイル/別 UI を作るときも同じバックエンドを再利用可能
- Row Level Security (RLS) でデータ保護

### その他の不採用案

- **HTML スクレイピング**: Shopify 公開 JSON エンドポイントの方が軽量・安定・規約面で優位
- **Shopify Storefront API**: 店舗側がトークンを発行しないと使えない
- **Vercel Cron**: Hobby プランは 1 日 1 回までの制限のため不可
- **cron-job.org**: GitHub Actions の方が利用者の使い慣れた技術スタック

---

## 3. データソース仕様 (トレカキャンプ)

### 3.1 認識事項

- トレカキャンプは Shopify で構築されている (HTML の `meta-shopify-checkout-api-token` から確認済み)
- サイト利用規約に自動アクセス・スクレイピング禁止の明示的条項は確認時点では存在しない
- 公開 JSON エンドポイントは Shopify が標準提供する公開機能 (認証不要)

### 3.2 使用するエンドポイント

商品 1 件取得 (variant 含む):

```
GET https://torecacamp-pokemon.com/products/{handle}.js
```

- `.json` 版と `.js` 版があるが、`.js` 版は variant ごとに `available` (boolean) フィールドを返すため **必ず `.js` 版を使う**

関連商品検索 (グループ化に使用):

```
GET https://torecacamp-pokemon.com/search/suggest.json?q={query}
GET https://torecacamp-pokemon.com/search.json?q={query}&type=product
```

### 3.3 レスポンス構造 (実データから確認済み)

#### メガゲッコウガex (状態 4 種類のケース)

```json
{
  "id": 9045397799086,
  "title": "メガゲッコウガex SAR M4 114/083【KK】",
  "handle": "rc_it6om9qg9d2g_0kwn",
  "vendor": "トレカキャンプ Torecacamp",
  "tags": ["#M4_ニンジャスピナー", "#MEGA", "#拡張パック", "ポケモンカードシングル"],
  "price": 3480000,
  "available": true,
  "variants": [
    { "id": 47632315842734, "title": "【状態A】",  "option1": "【状態A】",  "available": true,  "price": 4980000 },
    { "id": 47632750936238, "title": "【状態A-】", "option1": "【状態A-】", "available": true,  "price": 4480000 },
    { "id": 47737101516974, "title": "【状態B+】", "option1": "【状態B+】", "available": false, "price": 3980000 },
    { "id": 47737101549742, "title": "【状態B】",  "option1": "【状態B】",  "available": false, "price": 3480000 }
  ],
  "options": [
    { "name": "コンディション", "position": 1, "values": ["【状態A】", "【状態A-】", "【状態B+】", "【状態B】"] }
  ],
  "url": "/products/rc_it6om9qg9d2g_0kwn",
  "featured_image": "//cdn.shopify.com/s/files/..."
}
```

#### リザードンVMAX (状態 6 種類のケース)

```json
{
  "id": 8888953012398,
  "title": "リザードンVMAX SSR S4a 308/190 【KK】",
  "handle": "rc_it5tdanwk3w4_wuuc",
  "tags": ["#S4a_シャイニースターV", "#ソード&シールド", "#ソード&シールド拡張パック", "ポケモンカードシングル"],
  "variants": [
    { "id": 47075913859246, "title": "【状態A】",  "available": false, "price": 2680000 },
    { "id": 47075913892014, "title": "【状態A-】", "available": false, "price": 2480000 },
    { "id": 47075913924782, "title": "【状態B+】", "available": false, "price": 2180000 },
    { "id": 47075913957550, "title": "【状態B】",  "available": false, "price": 1780000 },
    { "id": 47075913990318, "title": "【状態C】",  "available": true,  "price": 1280000 },
    { "id": 47075914023086, "title": "【状態D】",  "available": false, "price": 798000  }
  ],
  "options": [
    { "name": "コンディション", "values": ["【状態A】", "【状態A-】", "【状態B+】", "【状態B】", "【状態C】", "【状態D】"] }
  ]
}
```

### 3.4 重要な仕様メモ

- **価格は円 × 100 (セント単位) で返る**。`4980000` は ¥49,800。UI 表示時は `/ 100`、ユーザー入力時は `* 100` する。DB 保存は **円単位** (シンプルさのため)
- **在庫数 (`inventory_quantity`) は取得できない**。`available: true/false` の boolean のみ
- **状態種類は商品によって可変** (確認済みで 4 種類と 6 種類)。状態フィルタは商品の `options[0].values` から動的生成すること
- **コンディション option を持つ商品は `options[0].name === "コンディション"`** で判定可能
- variants には別 option タイプの商品(状態以外)も含まれる可能性があるため、状態フィルタは `option1` と `options[0].name === "コンディション"` で安全に判定
- `variants[i].title` は単一 option の場合は `option1` と同一

### 3.5 同一カードの別ページ問題

トレカキャンプには 2 種類の登録パターンが混在する:

| パターン | 例 | 扱い |
|---|---|---|
| A: variants 方式 | `メガゲッコウガex SAR M4 114/083【KK】` (1 URL に全状態) | URL 1 つ登録で完結 |
| B: 別ページ方式 | `【状態A-】ゲッコウガex SAR SV5a 090/066` (独立 URL) | 別 URL を追加する必要あり |

→ カード型番 (例: `M4 114/083`) を識別キーとして同一カードを認識、半自動でグループ化 (詳細は 6 章)

### 3.6 アクセスマナー

- User-Agent に識別子と連絡先を入れる: 例 `torecacamp-watcher/1.0 (personal-use; contact: <自分のメール>)`
- 1 時間に 1 回、監視対象商品ぶんだけのリクエスト。並列化しない (sequential、間に 1〜2 秒のスリープ)
- 429 / 5xx が返ったらリトライせずスキップ。次回まで待つ
- robots.txt は監視開始前に必ず確認する

---

## 4. 全体アーキテクチャ

```
┌──────────┐    Google認証     ┌────────────────────┐         ┌──────────────┐
│ ブラウザ │ ───────────────→ │ Next.js (Vercel)   │ ──────→ │ Supabase     │
│  (自分)  │   Supabase Auth   │ 監視UI + 履歴グラフ │  SQL    │ (Postgres)   │
└──────────┘                   └────────────────────┘         │ + Auth       │
                                          ↑                   └──────────────┘
                                          │ HTTP POST (CRON_SECRET)    ↑
┌──────────────┐  cron schedule  ┌────────────────────┐               │
│GitHub Actions│ ──────────────→ │ /api/cron/check    │ ──────────────┘
│ (1時間毎)    │                 │ (Vercel Function)  │   履歴記録
└──────────────┘                 └────────────────────┘
                                          │
                                          │ GET /products/{handle}.js
                                          ↓
                                  ┌─────────────────────┐
                                  │ トレカキャンプ      │
                                  │ (Shopify)           │
                                  └─────────────────────┘
                                          │
                                          ↓ 差分検出時
                                  ┌─────────────────────┐
                                  │ LINE Messaging API  │
                                  │ (Push to 自分)      │
                                  └─────────────────────┘
```

---

## 5. データモデル (Supabase / PostgreSQL)

### 5.1 テーブル定義

```sql
-- ユーザー設定 (Supabase Auth が auth.users を自動管理するので、追加情報のみここに)
CREATE TABLE user_settings (
  user_id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  line_user_id TEXT,                          -- LINE userId (通知先)
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- カードグループ (同一カードの集約)
CREATE TABLE card_groups (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  card_key TEXT NOT NULL,                     -- 例: "M4_114/083"
  card_name TEXT NOT NULL,                    -- 表示名 例: "メガゲッコウガex SAR M4 114/083"
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (user_id, card_key)
);

-- 監視エントリ (1 商品 = 1 watch)
CREATE TABLE watches (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  card_group_id UUID REFERENCES card_groups(id) ON DELETE SET NULL,

  product_url TEXT NOT NULL,                  -- https://torecacamp-pokemon.com/products/xxx
  product_handle TEXT NOT NULL,               -- Shopify handle
  display_name TEXT NOT NULL,                 -- 表示名 (デフォルトは商品 title)

  -- フィルタ
  watched_conditions TEXT[],                  -- 例: ARRAY['【状態A】', '【状態A-】']
                                              -- NULL or 空配列は「全状態を監視」

  -- 通知設定
  notify_back_in_stock BOOLEAN NOT NULL DEFAULT true,
  notify_price_change BOOLEAN NOT NULL DEFAULT true,
  price_ceiling_yen INTEGER,                  -- 円単位、NULL なら無効

  enabled BOOLEAN NOT NULL DEFAULT true,
  error_count INTEGER NOT NULL DEFAULT 0,
  last_checked_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  UNIQUE (user_id, product_handle)
);

CREATE INDEX idx_watches_user_enabled ON watches(user_id, enabled);

-- 価格・在庫履歴 (毎回 cron 実行時に各 variant の状態を 1 行ずつ記録)
CREATE TABLE variant_snapshots (
  id BIGSERIAL PRIMARY KEY,
  watch_id UUID NOT NULL REFERENCES watches(id) ON DELETE CASCADE,
  fetched_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  variant_id BIGINT NOT NULL,                 -- Shopify variant id
  condition_label TEXT NOT NULL,              -- 例: "【状態A】"
  available BOOLEAN NOT NULL,
  price_yen INTEGER NOT NULL
);

-- グラフ表示のため、watch_id + condition_label + fetched_at で頻繁にクエリされる
CREATE INDEX idx_snapshots_watch_condition_time ON variant_snapshots(watch_id, condition_label, fetched_at DESC);

-- 通知履歴 (二重通知防止 & デバッグ用)
CREATE TABLE notifications (
  id BIGSERIAL PRIMARY KEY,
  watch_id UUID NOT NULL REFERENCES watches(id) ON DELETE CASCADE,
  event_type TEXT NOT NULL,                   -- 'back_in_stock' | 'price_drop' | 'price_rise' | 'below_ceiling'
  condition_label TEXT NOT NULL,
  payload JSONB NOT NULL,                     -- 詳細データ (旧価格・新価格など)
  message_sent TEXT NOT NULL,                 -- 実際に送信した LINE メッセージ
  line_response JSONB,                        -- LINE API のレスポンス
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notifications_watch_time ON notifications(watch_id, created_at DESC);
```

### 5.2 Row Level Security (RLS)

Supabase ではデフォルトで RLS を有効化し、自分のデータしかアクセスできないようにする:

```sql
ALTER TABLE user_settings ENABLE ROW LEVEL SECURITY;
ALTER TABLE card_groups ENABLE ROW LEVEL SECURITY;
ALTER TABLE watches ENABLE ROW LEVEL SECURITY;
ALTER TABLE variant_snapshots ENABLE ROW LEVEL SECURITY;
ALTER TABLE notifications ENABLE ROW LEVEL SECURITY;

-- 例: watches テーブル
CREATE POLICY "Users can view their own watches" ON watches
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can insert their own watches" ON watches
  FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Users can update their own watches" ON watches
  FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can delete their own watches" ON watches
  FOR DELETE USING (auth.uid() = user_id);

-- variant_snapshots は watch_id 経由でユーザーチェック
CREATE POLICY "Users can view snapshots of their watches" ON variant_snapshots
  FOR SELECT USING (
    EXISTS (SELECT 1 FROM watches w WHERE w.id = watch_id AND w.user_id = auth.uid())
  );

-- 同様のポリシーを他テーブルにも設定
-- cron 実行は service_role キーで動かすので RLS をバイパスする
```

### 5.3 サービスロールの使い分け

| 用途 | キー | アクセス範囲 |
|---|---|---|
| Web UI (ブラウザ側) | `anon` キー | RLS 経由でユーザー自身のデータのみ |
| API Route (Next.js サーバー側) | `anon` キーをセッション付きで使用 | RLS 経由でユーザー自身のデータのみ |
| Cron 実行 (`/api/cron/check`) | `service_role` キー | RLS をバイパス、全データアクセス可 |

`service_role` キーは絶対にクライアント側で使わない。

### 5.4 履歴データの保管期間

- `variant_snapshots`: 全保持 (年間でも数十万行レベルなので問題ない)
  - 1 商品あたり 1 時間に variant 数の行が追加: 平均 5 variants × 24 時間 × 365 日 = 約 4.4 万行/年/商品
  - 10 商品監視で年間 44 万行、Supabase 無料枠 (500MB) で十分余裕
- 必要に応じて 1 年以上前のデータを別テーブルに archive する SQL を将来追加可能

---

## 6. カード識別キーの抽出ロジック

### 6.1 形式

`{セット略号}_{カード番号}` 例: `M4_114/083`, `SV5a_090/066`, `S4a_308/190`

### 6.2 抽出元 (実例)

商品 title 例:

- `メガゲッコウガex SAR M4 114/083【KK】` → `M4_114/083`
- `リザードンVMAX SSR S4a 308/190 【KK】` → `S4a_308/190`
- `【状態A-】ゲッコウガex SAR SV5a 090/066` → `SV5a_090/066`

### 6.3 正規表現案

```typescript
// セット略号: 英大文字1-3文字 + 数字 + 任意の英小文字 (例: M4, SV5a, S4a, S12a)
// カード番号: 数字/数字 形式
const CARD_KEY_REGEX = /([A-Z]{1,3}\d{1,2}[a-z]?)\s+(\d{1,3}\/\d{1,3})/;

function extractCardKey(title: string): string | null {
  const match = title.match(CARD_KEY_REGEX);
  if (!match) return null;
  return `${match[1]}_${match[2]}`;
}
```

- 抽出失敗時 (`null`) はグループ化しない (単体監視として登録)
- ユーザーが Web UI で手動編集可能にする
- tags 配列 (例: `["#M4_ニンジャスピナー"]`) もセット略号確認の補助情報として利用可能

### 6.4 関連商品検索

新規 watch 登録時、`card_key` が抽出できたら以下で関連商品を探す:

```
GET https://torecacamp-pokemon.com/search/suggest.json?q={セット略号}+{カード番号}
```

- ヒットした商品のうち、すでに登録済みでないものを「同一カードらしき商品が見つかりました。グループに追加しますか?」と Web UI 上で確認
- ユーザーが Yes と答えたら、その商品も新規 watch として登録し、同じ card_group に紐付ける

---

## 7. 監視ロジック (`/api/cron/check`)

### 7.1 トリガー

GitHub Actions が 1 時間ごとに HTTP POST:

```yaml
# .github/workflows/cron.yml
name: Cron check
on:
  schedule:
    - cron: '0 * * * *'      # 毎時0分 (UTC)
  workflow_dispatch:           # 手動実行も可

jobs:
  ping:
    runs-on: ubuntu-latest
    steps:
      - name: Hit Vercel endpoint
        run: |
          curl -fsS -X POST "${{ secrets.VERCEL_URL }}/api/cron/check" \
            -H "Authorization: Bearer ${{ secrets.CRON_SECRET }}"
```

### 7.2 認証

- 環境変数 `CRON_SECRET` を Vercel と GitHub Actions の両方に設定
- API Route 側で `Authorization: Bearer <secret>` ヘッダを検証
- 一致しなければ 401 を返す

### 7.3 処理フロー

```
1. CRON_SECRET 検証
2. Supabase (service_role) から enabled な全 watch を取得 (全ユーザー分)
3. 各 watch について順次:
   a. {product_url}.js を fetch (1〜2秒スリープ挟む)
   b. レスポンスから variants を抽出
   c. その watch の前回 variant_snapshots を取得 (各 variant の最新 1 行ずつ)
   d. 差分計算 (lib/diff.ts)
   e. 通知対象イベントがあれば LINE に push し、notifications テーブルに記録
   f. 今回の状態を variant_snapshots に INSERT (履歴として常に追加)
   g. watches.last_checked_at を更新
4. 全体のサマリ (チェック数, 通知数, エラー数) を JSON で返す
```

### 7.4 差分検出ロジック (`lib/diff.ts`)

```typescript
type DiffEvent =
  | { type: 'back_in_stock'; condition: string; priceYen: number }
  | { type: 'price_drop'; condition: string; oldYen: number; newYen: number }
  | { type: 'price_rise'; condition: string; oldYen: number; newYen: number }
  | { type: 'below_ceiling'; condition: string; priceYen: number; ceilingYen: number };

type PrevVariantState = {
  variantId: number;
  conditionLabel: string;
  available: boolean;
  priceYen: number;
};

type CurrentVariant = {
  variantId: number;
  conditionLabel: string;
  available: boolean;
  priceYen: number;
};

function detectEvents(
  prev: PrevVariantState[],     // 各 variant の最新 1 行 (前回値)
  current: CurrentVariant[],
  watch: {
    watchedConditions: string[] | null;
    notifyBackInStock: boolean;
    notifyPriceChange: boolean;
    priceCeilingYen: number | null;
  }
): DiffEvent[] {
  // 監視対象の状態にフィルタ (null/空なら全状態)
  const watched = !watch.watchedConditions || watch.watchedConditions.length === 0
    ? current
    : current.filter(v => watch.watchedConditions!.includes(v.conditionLabel));

  const events: DiffEvent[] = [];

  for (const cur of watched) {
    const prevV = prev.find(v => v.variantId === cur.variantId);

    // 初回 (prev なし) は通知しない、履歴のみ記録
    if (!prevV) continue;

    // 在庫復活
    if (watch.notifyBackInStock && !prevV.available && cur.available) {
      events.push({ type: 'back_in_stock', condition: cur.conditionLabel, priceYen: cur.priceYen });
    }

    // 価格変動
    if (watch.notifyPriceChange && prevV.priceYen !== cur.priceYen) {
      events.push({
        type: cur.priceYen < prevV.priceYen ? 'price_drop' : 'price_rise',
        condition: cur.conditionLabel,
        oldYen: prevV.priceYen,
        newYen: cur.priceYen,
      });
    }

    // 価格上限 (前回 上限超 → 今回 上限以下、かつ在庫あり、のときのみ通知)
    if (watch.priceCeilingYen && cur.available
        && cur.priceYen <= watch.priceCeilingYen
        && prevV.priceYen > watch.priceCeilingYen) {
      events.push({
        type: 'below_ceiling',
        condition: cur.conditionLabel,
        priceYen: cur.priceYen,
        ceilingYen: watch.priceCeilingYen,
      });
    }
  }

  return events;
}
```

### 7.5 エラー処理

- 個別商品の取得失敗は他の商品の処理を止めない (try/catch で吸収)
- 失敗時は `watches.error_count` をインクリメント、成功時は 0 にリセット
- LINE 送信失敗もログのみ、リトライしない (1 時間後の次回実行で復旧)
- `error_count >= 3` の watch は Web UI で警告表示

### 7.6 実行時間制約への対応

Vercel Hobby の Function 実行時間制限は 10 秒 (Node.js runtime デフォルト)。1 watch あたり 2〜3 秒かかるとすると、1 回の実行で 3〜4 watch しか処理できない可能性がある。

対策:

- **オプション 1**: watch 数が増えたら GitHub Actions で複数回 (5 分間隔で4回など) 叩き、API 側で「未チェックの watch から優先処理」する分散実行
- **オプション 2**: `maxDuration` を `vercel.json` で明示的に 60 秒に設定 (Hobby でも 60 秒まで可)
- 当面はオプション 2 で対応、watch が 20 件超えたらオプション 1 を検討

```json
// vercel.json
{
  "functions": {
    "app/api/cron/check/route.ts": {
      "maxDuration": 60
    }
  }
}
```

---

## 8. LINE 通知

### 8.1 セットアップ手順 (ユーザー作業)

1. https://developers.line.biz/ で LINE Developers アカウント作成
2. プロバイダー作成
3. Messaging API チャネル作成
4. チャネルアクセストークン (長期) を取得 → `LINE_CHANNEL_ACCESS_TOKEN`
5. チャネルシークレットを取得 → `LINE_CHANNEL_SECRET` (Webhook 署名検証用)
6. 自分のスマホで作成した Bot を友だち追加
7. Web UI の `/setup` 画面の指示に従い、Webhook URL (`/api/line/webhook`) を Bot に登録
8. 自分の LINE 上で Bot に何かメッセージを送る → Webhook で `userId` を受け取り `user_settings.line_user_id` に保存

### 8.2 通知メッセージフォーマット

```
🎯 メガゲッコウガex SAR M4 114/083
━━━━━━━━━━━━━━
✅ 【状態A-】 在庫復活 ¥44,800
📉 【状態A】 値下がり ¥49,800 → ¥47,800
━━━━━━━━━━━━━━
https://torecacamp-pokemon.com/products/rc_it6om9qg9d2g_0kwn
```

- 1 watch のイベントは 1 通にまとめる (複数 watch は別メッセージ)
- variant 指定 URL は `?variant={variant_id}` を付けると当該状態を直接選択可能

### 8.3 API 呼び出し

```typescript
// lib/notifier.ts
async function pushLineMessage(userId: string, text: string) {
  const response = await fetch('https://api.line.me/v2/bot/message/push', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.LINE_CHANNEL_ACCESS_TOKEN}`,
    },
    body: JSON.stringify({
      to: userId,
      messages: [{ type: 'text', text }],
    }),
  });
  return response;
}
```

---

## 9. Web UI 仕様

### 9.1 認証

- Supabase Auth + Google Provider
- Supabase ダッシュボードで Google OAuth を設定 (Client ID/Secret を入力)
- 環境変数で `ALLOWED_EMAILS` (カンマ区切り) を定義し、それ以外のメールでログインしようとしたら拒否
  - Supabase の Auth Hook (Custom Access Token Hook) で実装、または middleware で実装

### 9.2 画面構成

#### `/` ホーム (監視対象一覧)

- ログイン必須
- 監視対象を一覧表示
  - カラム: カード名 | 監視状態 | 直近価格範囲 | 在庫ありの状態 | 通知設定 | 詳細 | 削除
- カードグループでまとめて表示するオプション (デフォルト ON)
- ヘッダに「+ 新規追加」ボタン
- 各 watch の右側に「📈 グラフ」ボタン → `/watches/[id]/chart`

#### `/watches/new` 新規登録

- フォーム:
  - 商品 URL
  - URL を入力すると裏で `.js` を fetch、商品情報をプレビュー表示
  - プレビュー: タイトル、画像、variant 一覧 (状態 / 価格 / 在庫)
  - **監視対象状態**: 商品の `options[0].values` から動的にチェックボックスを生成 (デフォルト全選択)
  - 通知設定 (在庫復活, 価格変動, 価格上限)
- 登録後、`card_key` が抽出できたら関連商品検索を実行
- 別ページ商品が見つかれば「関連商品があります、グループ追加しますか?」モーダル表示

#### `/watches/[id]` 編集

- 同じフォーム、編集モード
- ただし URL は変更不可 (削除→新規作成にする)

#### `/watches/[id]/chart` 価格・在庫推移グラフ

- variant_snapshots テーブルから過去データを取得して描画
- 状態 (variant) ごとに別の折れ線
- X 軸: 日時、Y 軸: 価格
- 在庫切れ期間はグラフ上で別色 / 破線で表現
- 期間切替: 1週間 / 1ヶ月 / 3ヶ月 / 全期間
- Recharts または Chart.js を使用 (推奨は Recharts、Next.js との相性が良い)

データ取得 SQL 例:

```sql
SELECT condition_label, fetched_at, available, price_yen
FROM variant_snapshots
WHERE watch_id = $1
  AND fetched_at >= now() - INTERVAL '30 days'
ORDER BY fetched_at ASC;
```

#### `/setup` 初回セットアップ

- LINE userId 未設定の場合に表示
- 「LINE Bot を友だち追加 → メッセージ送信」までの手順表示
- 設定済みかチェック、テスト通知ボタン

#### `/history` 通知履歴 (オプション)

- notifications テーブルから過去の通知を一覧
- フィルタ: watch, イベントタイプ, 日付範囲

### 9.3 ページネーション

監視対象が 50 件超えたら一覧にページネーション追加 (初期は不要)

---

## 10. API エンドポイント一覧

| Method | Path | 認証 | 用途 |
|---|---|---|---|
| GET | `/auth/callback` | - | Supabase OAuth コールバック |
| GET | `/api/watches` | Supabase Auth | 監視対象一覧取得 |
| POST | `/api/watches` | Supabase Auth | 監視対象作成 |
| GET | `/api/watches/[id]` | Supabase Auth | 個別取得 |
| PATCH | `/api/watches/[id]` | Supabase Auth | 更新 |
| DELETE | `/api/watches/[id]` | Supabase Auth | 削除 |
| GET | `/api/watches/[id]/snapshots` | Supabase Auth | 履歴データ (グラフ用) |
| POST | `/api/products/lookup` | Supabase Auth | URL から商品情報取得 (プレビュー) |
| POST | `/api/products/related` | Supabase Auth | カード型番から関連商品検索 |
| POST | `/api/cron/check` | CRON_SECRET | 監視実行 (GitHub Actions から) |
| POST | `/api/line/webhook` | LINE 署名 | LINE Bot Webhook (userId 取得) |
| POST | `/api/line/test` | Supabase Auth | テスト通知送信 |

---

## 11. 環境変数一覧

| 変数名 | 用途 | 設定場所 |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase URL | Vercel |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase 公開キー (ブラウザ用) | Vercel |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase 管理キー (cron で使用、絶対に公開しない) | Vercel |
| `ALLOWED_EMAILS` | 許可するメールアドレス (カンマ区切り) | Vercel |
| `LINE_CHANNEL_ACCESS_TOKEN` | LINE Messaging API トークン | Vercel |
| `LINE_CHANNEL_SECRET` | LINE Webhook 署名検証用 | Vercel |
| `CRON_SECRET` | Cron エンドポイント認証 | Vercel + GitHub Secrets |
| `VERCEL_URL` | デプロイ先 URL (`https://xxx.vercel.app`) | GitHub Secrets |
| `TORECACAMP_USER_AGENT` | アクセス時の UA | Vercel |

---

## 12. ディレクトリ構成

```
torecacamp-watcher/
├── app/
│   ├── page.tsx                      # ホーム (一覧)
│   ├── layout.tsx
│   ├── login/page.tsx                # ログイン画面
│   ├── setup/page.tsx                # LINE 初期設定
│   ├── history/page.tsx              # 通知履歴 (任意)
│   ├── watches/
│   │   ├── new/page.tsx
│   │   ├── [id]/page.tsx             # 編集
│   │   └── [id]/chart/page.tsx       # グラフ
│   ├── auth/callback/route.ts        # Supabase OAuth callback
│   └── api/
│       ├── watches/
│       │   ├── route.ts              # GET / POST
│       │   ├── [id]/route.ts         # GET / PATCH / DELETE
│       │   └── [id]/snapshots/route.ts
│       ├── products/
│       │   ├── lookup/route.ts
│       │   └── related/route.ts
│       ├── cron/check/route.ts
│       └── line/
│           ├── webhook/route.ts
│           └── test/route.ts
├── lib/
│   ├── supabase/
│   │   ├── client.ts                 # ブラウザ用 Supabase client
│   │   ├── server.ts                 # サーバー用 Supabase client (cookies 経由)
│   │   └── admin.ts                  # service_role client (cron 用)
│   ├── shopify.ts                    # トレカキャンプ商品取得
│   ├── cardKey.ts                    # カード型番抽出
│   ├── diff.ts                       # 差分検出ロジック
│   ├── notifier.ts                   # LINE 送信
│   ├── database.types.ts             # Supabase CLI で自動生成
│   └── types.ts                      # アプリ独自の型
├── components/
│   ├── WatchList.tsx
│   ├── WatchForm.tsx
│   ├── ConditionFilter.tsx           # 状態フィルタ (動的選択肢)
│   ├── PriceChart.tsx                # Recharts ベース
│   └── RelatedProductsModal.tsx
├── supabase/
│   ├── migrations/
│   │   └── 20260517000000_init.sql   # 上記スキーマ + RLS
│   └── seed.sql                      # 初期データ (任意)
├── .github/
│   └── workflows/
│       └── cron.yml
├── vercel.json                       # maxDuration 設定
├── package.json
├── tsconfig.json
├── next.config.js
└── README.md
```

---

## 13. 実装順序 (Claude Code への推奨ステップ)

1. **Supabase プロジェクト作成**: Web UI で作成、URL/key 取得、Google OAuth 設定
2. **DB マイグレーション**: `supabase/migrations/` に SQL 配置、`supabase db push` で適用、RLS も含む
3. **プロジェクト雛形**: `create-next-app` で TypeScript + App Router + Tailwind
4. **Supabase クライアントセットアップ**: `lib/supabase/{client,server,admin}.ts`
5. **型定義生成**: `supabase gen types typescript --project-id <id> > lib/database.types.ts`
6. **shopify.ts**: 公開 JSON エンドポイントを叩く関数、レスポンスを型に変換
7. **cardKey.ts**: 型番抽出、テストも書く (vitest 推奨)
8. **diff.ts**: 差分検出ロジック、テストも書く
9. **notifier.ts**: LINE Push 関数
10. **`/api/cron/check`**: 監視ロジック組み立て、まず curl で動作確認
11. **GitHub Actions**: ワークフロー定義、`workflow_dispatch` で手動テスト
12. **Supabase Auth セットアップ**: Google OAuth、`/auth/callback`、`ALLOWED_EMAILS` チェック
13. **Web UI - 一覧 / 新規 / 編集** の順で実装
14. **LINE Webhook**: userId 取得フロー
15. **価格推移グラフ**: Recharts でグラフ実装
16. **関連商品検索の半自動グループ化** (最後)

---

## 14. 未確定事項 / 監視中に判断が必要なこと

- **robots.txt の内容**: デプロイ前に必ず確認
- **利用規約改定の追跡**: 実装後も定期的にチェック
- **LINE 月 200 通制限**: 超えそうなら通知のバッチ化を検討 (1 時間以内のイベントをまとめる)
- **Vercel Function 実行時間**: 監視対象が増えたら分散実行を検討
- **状態の表記揺れ**: 全商品で `【状態X】` 形式が統一されているか継続観察 (現状 2 商品では統一)
- **Shopify レスポンス構造の変化**: 構造が変わった場合のフォールバック (`.json` 版にフェイルオーバーする等)
- **古い履歴データの削除**: 1 年以上溜まったら archive する処理を将来追加

---

## 15. 参考: 確認済みの実例データ

最初に登録する想定の商品:

| カード名 | URL handle | カード型番 | 状態種類数 |
|---|---|---|---|
| メガゲッコウガex SAR M4 114/083【KK】 | `rc_it6om9qg9d2g_0kwn` | M4_114/083 | 4 (A/A-/B+/B) |
| リザードンVMAX SSR S4a 308/190 【KK】 | `rc_it5tdanwk3w4_wuuc` | S4a_308/190 | 6 (A/A-/B+/B/C/D) |

実データレスポンス例は 3.3 章を参照。状態種類が商品によって異なることを示す好例として、これら 2 商品を初期テストデータに使うこと。

---

## 16. 補足: Supabase 無料枠の確認 (2026 年 5 月時点)

- プロジェクト数: 2 個まで無料
- データベース: 500 MB
- ストレージ: 1 GB
- 月間アクティブユーザー (MAU): 50,000
- Edge Functions の呼び出し: 月 500,000 回
- 自動バックアップ: 7 日分

本アプリの想定使用量は無料枠の数百分の一程度に収まる。
