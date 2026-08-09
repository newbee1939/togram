# togram — アーキテクチャ

> **ステータス: 確定版。** 方針を変えるときは本ファイルを直し、PR で履歴を残す。

前提は [CONCEPT.md](./CONCEPT.md)。ここには「どう作るか」だけを書く。

## 設計原則

1. **URL 1 本で完結する。** ログイン画面・招待メール・アプリ配布を増やさない。
2. **依存を増やさない。** フレームワークもチャートライブラリも入れない。系列 2〜5 本の折れ線に必要な SVG は自分で書ける量。
3. **体重は常に kg で保存する。** kg/lb は表示時の変換だけ。保存形式に単位を持ち込むと後から直せない。
4. **日付はクライアントが決める。** サーバは受け取った `YYYY-MM-DD` をそのまま保存する。
5. **不可逆なのはデータの持ち方だけ。** ホスティングもビルドツールも差し替え可能なので悩まない。

## 全体の流れ

```
ブラウザ (静的アセット / vanilla TS)
   │  fetch  /api/...
   ▼
Cloudflare Workers (Hono)
   ├─ 静的アセット配信（Workers Static Assets）
   └─ JSON API
        │
        ▼
   Cloudflare D1 (SQLite)
```

1. トップで「グループを作る」→ 名前・単位・メンバー（名前と目標体重）を入力
2. サーバが 128bit 乱数から `groupId` を発行し、`/g/<groupId>` を返す
3. その URL を家族に送る。開いた人は「あなたは誰？」で自分を選ぶ（`memberId` を localStorage に保存）
4. 体重を入力すると `(memberId, date)` に upsert される
5. 全員分の記録を 1 枚の折れ線に描く。既定は「目標まであと何 kg」、トグルで実体重

## ファイル構成

```
togram/
├── src/
│   ├── index.ts          # Hono: API ルーティングと静的アセット
│   ├── db.ts             # D1 クエリ（ここ以外に SQL を書かない）
│   ├── id.ts             # capability URL 用の ID 生成
│   └── types.ts          # サーバ / クライアント共有の型
├── public/
│   ├── index.html
│   └── app/
│       ├── main.ts       # 画面遷移と入力
│       ├── chart.ts      # SVG 折れ線（依存なし）
│       └── units.ts      # kg ⇄ lb
├── migrations/           # D1 スキーマ
└── wrangler.jsonc
```

**作らないもの** — 認証モジュール、状態管理ライブラリ、コンポーネントフレームワーク、共通 UI ライブラリ。

## 技術選定

すべて 2026-08-09 決定。

| 項目 | 採用 | 捨てた対抗馬 | 理由 | 可逆 |
|---|---|---|---|---|
| 実行環境 | Cloudflare Workers | Vercel / Fly.io | 既定スタック。静的配信と API を 1 つの Worker で賄える | ○ |
| サーバ | Hono | 素の `fetch` ハンドラ | ルーティングだけのために書く定型を省ける | ○ |
| DB | **D1 (SQLite)** | KV に JSON 1 個 | KV は read-modify-write なので、同じ朝に 2 人が同時入力すると片方が消える。**これが唯一の不可逆な決定** | × |
| フロント | vanilla TS + Vite | React | 画面は 3 つ、状態は「自分が誰か」だけ。フレームワークの利得が出ない | ○ |
| チャート | 自前 SVG | Chart.js / uPlot | 折れ線 2〜5 本・軸固定・アニメ無し。依存 0 で足りる | ○ |
| lint / format | Biome | ESLint + Prettier | 1 コマンド 1 設定 | ○ |
| test | Vitest | node:test | Vite と設定を共有できる | ○ |
| インフラ管理 | wrangler | Terraform | v1 は Worker と D1 が 1 つずつ。増えたら `~/work/terraform` に移す | ○ |

## データ

すべて Cloudflare D1。**体重は kg（REAL）で保存し、lb は表示時に変換する。**

```sql
groups   (id TEXT PK, name TEXT, unit TEXT, created_at TEXT)
members  (id TEXT PK, group_id TEXT, name TEXT, goal_kg REAL, created_at TEXT)
entries  (member_id TEXT, date TEXT, kg REAL, PRIMARY KEY (member_id, date))
```

- `date` は `YYYY-MM-DD`。クライアントのローカル日付をそのまま入れる。
- 個人情報は**体重と自己申告の表示名だけ**。メールアドレス・氏名・端末識別子は持たない。
- `groupId` / `memberId` は 128bit 乱数の base64url（22 文字）。連番やタイムスタンプ由来にしない。
- 削除機能は作らない。要らなくなった URL は捨てるだけ。

## セキュリティ

URL そのものが鍵（capability URL）。**リンクを知る全員が、閲覧も書き込みもできる。**親しい相手に配る前提の割り切りで、これは CONCEPT.md に明記済み。外れる判断だけ以下に書く。

- **ID は `crypto.getRandomValues` から作る。** `Math.random` は予測可能で、ここが破れると全部破れる。
- **`Referrer-Policy: no-referrer` を全レスポンスに付ける。** capability URL の最大の漏洩経路は Referer ヘッダ。ページ内から外部リンクを踏んだ瞬間、URL が相手のアクセスログに残る。
- **`X-Robots-Tag: noindex` を全レスポンスに付ける。** meta タグだけでは API レスポンスや共有プレビュー経由を防げない。
- 外部 API を叩かないので API キーを持たない。**請求書が跳ねる経路が無い。**
- 濫用対策は上限だけ — 1 グループ 10 メンバー、リクエストボディ 4KB。レート制限は入れない。

## 運用

- デプロイは `npm run deploy`（`wrangler deploy`）。v1 は手動。
- スキーマ変更は `migrations/` に追記し `wrangler d1 migrations apply`。
- 壊れたことに気づく手段は**自分が毎朝使うこと**。監視は入れない。
- バックアップは D1 の Time Travel（過去 30 日に巻き戻せる）に任せる。

## 落とし穴

- **Workers Static Assets は既定で `/g/xxx` を 404 にする。** `wrangler.jsonc` の `assets.not_found_handling` を `"single-page-application"` にしないと、共有 URL を開いた人が全員 404 を見る。
- **Workers の実行環境は UTC。** サーバで `new Date()` から日付を作ると、日本時間の朝 8 時が UTC の前日 23 時になり「昨日の記録」として保存される。日付は必ずクライアントが送る。
- **localStorage は消える。** 消えたら「あなたは誰？」からやり直せる導線を必ず残す。記録自体は `memberId` に紐づいて残っているので復帰できる。
- **lb 表示のまま入力させると丸め誤差が溜まる。** 入力値は即座に kg へ変換して保存し、画面には保存後の kg から再変換した値を出す。往復して数字がズレないことをテストで固定する。
- **D1 の `REAL` は浮動小数。** 表示は必ず小数第 1 位に丸める。

## ロードマップ

- **P1 — 骨組みと道** / DoD: 本番 URL でグループを作り、体重を 1 件保存して、再読み込みしても残っている
- **P2 — グラフ** / DoD: 2 人分の目標差分が 1 枚の折れ線に並び、トグルで実体重に切り替わる
- **P3 — 公開** / DoD: 家族に URL を送り、翌朝ふたりとも記録できている
