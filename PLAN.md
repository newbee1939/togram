# togram — 実装計画

> **ステータス: 確定版。** 方針を変えるときは本ファイルを直し、PR で履歴を残す。

前提は [CONCEPT.md](./CONCEPT.md) と [ARCHITECTURE.md](./ARCHITECTURE.md)。
1 タスク = 1 PR。完了は `- [x]`、やめたものは `- [~]` ＋理由。想定と違ったら `実績:` を追記する。

## P1 — 骨組みと道

**Goal**: 本番 URL でグループを作り、体重を 1 件保存して、再読み込みしても残っている。

### P1-1. リポジトリの足場

- [ ] **やること**: `.gitignore`（`.env` を含む）、`.tool-versions`（`node 25.6.0`）、`.npmrc`、`.github/workflows/ci.yml`、`.github/dependabot.yml`、`AGENTS.md`、`CLAUDE.md`（`@AGENTS.md` の 1 行のみ）を置く。`gh api -X PATCH repos/newbee1939/togram` で `delete_branch_on_merge` と secret scanning / push protection / dependabot security updates を有効化する。内容は `~/.claude/skills/new-product/references/repo-baseline.md` をそのまま使う
- **成果物**: 上記ファイル一式
- **DoD**: PR 上で CI が green。`gh api repos/newbee1939/togram --jq '.delete_branch_on_merge, .security_and_analysis'` が有効を返す

### P1-2. Worker を立てて本番に出す

- [ ] **やること**: `npm init` → Hono / Vite / Vitest / Biome / wrangler を入れる。`src/index.ts` で `/api/health` が `{"ok":true}` を返し、`public/index.html` を静的アセットとして配信する。`wrangler.jsonc` の `assets.not_found_handling` を `"single-page-application"` にする。`npm run lint` / `test` / `build` / `deploy` を定義し、`wrangler deploy` で本番に出す
- **成果物**: `package.json`, `wrangler.jsonc`, `src/index.ts`, `public/index.html`
- **DoD**: `curl https://<本番URL>/api/health` が `{"ok":true}`。`curl -o /dev/null -w '%{http_code}' https://<本番URL>/g/dummy` が `200`（SPA フォールバックの確認）

### P1-3. D1 とスキーマ

- [ ] **やること**: `wrangler d1 create togram` で DB を作り `wrangler.jsonc` に binding を追加。`migrations/0001_init.sql` に `groups` / `members` / `entries` を書き（定義は ARCHITECTURE.md「データ」）、ローカルと本番の両方に適用する
- **成果物**: `migrations/0001_init.sql`, `wrangler.jsonc` の d1_databases
- **DoD**: `wrangler d1 execute togram --remote --command "SELECT name FROM sqlite_master WHERE type='table'"` が 3 テーブルを返す

### P1-4. ID 生成とグループ作成 API

- [ ] **やること**: `src/id.ts` に `crypto.getRandomValues` から 128bit を base64url 22 文字にする関数を書く。`POST /api/groups`（body: `{name, unit, members:[{name, goalKg}]}`）で groups と members を insert し `{groupId}` を返す。メンバー 10 人・ボディ 4KB の上限で 400 を返す
- **成果物**: `src/id.ts`, `src/db.ts`, `src/types.ts`, `src/index.ts`
- **DoD**: `npm test` が exit 0（ID が 22 文字・1000 回生成して重複なし、11 人で 400、正常系で 200）

### P1-5. 記録の読み書き

- [ ] **やること**: `GET /api/groups/:id` でグループ・メンバー・全 entries を返す。`PUT /api/groups/:id/members/:mid/entries/:date`（body: `{kg}`）で upsert する。`date` は `YYYY-MM-DD` 形式を検証し、不正なら 400。存在しない id は 404
- **成果物**: `src/db.ts`, `src/index.ts`, テスト
- **DoD**: `npm test` が exit 0（同じ日に 2 回 PUT して 1 行だけ・値が後勝ち、不正な date で 400、未知の groupId で 404）

### P1-6. 最小の画面

- [ ] **やること**: 3 画面を `public/app/main.ts` に書く — (a) グループ作成フォーム、(b) `/g/:id` を開いた初回の「あなたは誰？」（選ぶと `memberId` を localStorage に保存）、(c) 体重入力欄と全員の記録の素のリスト。localStorage が空なら必ず (b) に戻れること
- **成果物**: `public/index.html`, `public/app/main.ts`
- **DoD**: 本番 URL でグループを作り、体重を入れ、再読み込みして値が残る。ブラウザの localStorage を消すと「あなたは誰？」に戻り、選び直すと記録が見える

### P1-7. 振り返り

- [ ] **やること**: 詰まった箇所と想定とのズレを各タスクに `実績:` で追記する。ARCHITECTURE.md の落とし穴に、実際に踏んだものを足す
- **成果物**: PLAN.md, ARCHITECTURE.md
- **DoD**: P1 の全タスクに `実績:` があるか、無い理由が 1 行書かれている

## P2 — グラフ

**Goal**: 2 人分の目標差分が 1 枚の折れ線に並び、トグルで実体重に切り替わる。

### P2-1. SVG 折れ線

- [ ] **やること**: `public/app/chart.ts` に「系列の配列 → SVG 文字列」の純関数を書く。x 軸は日付、y 軸は値、点は直線で結ぶだけ（欠測日は補間しない）。自分の線を太く、他人を細く描く
- **成果物**: `public/app/chart.ts`, テスト
- **DoD**: `npm test` が exit 0（既知の入力に対する `path` の `d` 属性をスナップショットで固定。点 1 個・点 0 個でも例外を投げない）

### P2-2. 目標差分 ⇄ 実体重トグル

- [ ] **やること**: y 軸の計算だけを差し替える。既定は `kg - goalKg`（0 を基準線として描く）、トグルで生の `kg`。選択は localStorage に保存する
- **成果物**: `public/app/main.ts`, `public/app/chart.ts`
- **DoD**: 本番で 2 人分の記録を入れ、両モードを切り替えて線が変わる。再読み込みで選択が維持される

### P2-3. kg / lb 表示切替

- [ ] **やること**: `public/app/units.ts` に kg ⇄ lb（1 kg = 2.20462262 lb）を書く。入力は即 kg に変換して送り、表示は保存済みの kg から再変換する。表示は小数第 1 位に丸める
- **成果物**: `public/app/units.ts`, テスト
- **DoD**: `npm test` が exit 0（lb で入力 → kg 保存 → lb 表示、の往復で入力値と表示値が一致することを 0.1 刻み 100 通りで確認）

### P2-4. 振り返り

- [ ] **やること**: P1-7 と同じ
- **DoD**: P2 の全タスクに `実績:` があるか、無い理由が 1 行書かれている

## P3 — 公開

**Goal**: 家族に URL を送り、翌朝ふたりとも記録できている。

### P3-1. セキュリティヘッダ

- [ ] **やること**: 全レスポンスに `Referrer-Policy: no-referrer` と `X-Robots-Tag: noindex, nofollow` を付ける Hono ミドルウェアを入れる。`public/robots.txt` で全 disallow
- **成果物**: `src/index.ts`, `public/robots.txt`
- **DoD**: `curl -sI https://<本番URL>/g/dummy | grep -iE 'referrer-policy|x-robots-tag'` が両方を返す

### P3-2. 共有導線

- [ ] **やること**: グループ作成直後と画面上部に「リンクをコピー」ボタンを置く（`navigator.clipboard.writeText`）。共有相手が最初に見るのは「あなたは誰？」であることを実機で確認する
- **成果物**: `public/app/main.ts`
- **DoD**: スマホの実機で URL を開き、名前を選んで体重を記録できる

### P3-3. README と公開

- [ ] **やること**: README に「何か」「使い方」「URL を知る全員が閲覧・書き込みできること」を書く。本番 URL を家族に送る
- **成果物**: `README.md`
- **DoD**: CONCEPT.md の完成の定義（翌朝ふたりとも記録し、2 本線が並ぶ）を満たしたスクリーンショットが撮れている

### P3-4. 振り返りと 1 か月後の判定日

- [ ] **やること**: P1-7 と同じ振り返りに加え、README 末尾に「1 か月後（2026-09-XX）に自分が使っていなければ畳む」と判定日を書く
- **成果物**: PLAN.md, README.md
- **DoD**: 判定日が README に日付で書かれている
