# fridge-to-meal

冷蔵庫にある食材を登録しておくと、その在庫で作れる献立を出してくれる Web アプリです。
夕方に「今日なに作ろう」と考える時間を減らしたくて作っています。

https://fridge-to-meal.tkdev106.workers.dev

## できること

- 食材を名前・分量・期限つきで登録する。名前は前に入れたものから補完される
- 「新しい献立を求める」を押すと、今の在庫から Gemini が献立を3件まで作る。期限の近い食材から使う
- 献立ごとに、材料が今の在庫で足りているか、手順、注意書きを見る。作ったら「作った」を記録する（在庫は自動では減らさない）
- 以前見た献立と作った献立を、日付ごとに振り返る
- 招待リンクを送って、家族と同じ冷蔵庫を使う
- ホーム画面に追加して使う（PWA）

スマホ版（Expo）は別のリポジトリで作っています。

## 技術

- web: React 19 + Vite（PWA）
- api: Hono on Cloudflare Workers
- DB・認証: Supabase（Postgres + Auth）、Drizzle、Hyperdrive
- 献立の生成: Gemini（`gemini-3.6-flash`）

## 作りについて

- api は在庫・献立・世帯のコンテキストごとにディレクトリを分け、その中をドメイン・ユースケース・インフラ・API の層に分けています。層をまたぐ依存の向きは dependency-cruiser で検査しています
- 世帯ごとのデータは Postgres の RLS で分けています。api は1リクエストを1トランザクションにして、その中でだけ利用者のクレームを張ります
- LLM の応答はぶれるので、そのまま保存していません。Gemini の出力は JSON スキーマで縛ったうえでコードでも形と中身を検証し、さらに TypeSafe AI の判定モデル Jev で評価します。避けたい献立と書き方が違うだけのものや、同じ提案の中で主な食材と調理法がかぶるものを確率で判定して落とし、足りなくなった分は1回だけ作り直します
- 設計の判断は [`docs/adr.md`](docs/adr.md) に ADR として残しています
- 開発の大半は Claude Code に任せています。そのためのルールとエージェントの定義が [`CLAUDE.md`](CLAUDE.md) と `.claude/` にあります

ほかの文書は [`docs/`](docs/) にあります。要件は `requirements.md`、ドメインモデルは `domain-model.md`、構成と環境変数は `architecture.md` です。

## 手元で動かす

Node 22 以上と pnpm 10 を使います。環境変数は [`docs/architecture.md`](docs/architecture.md) を見てください。

```sh
pnpm install
pnpm db:up      # ローカルの Postgres（Docker が無ければ pnpm db:up:native）
pnpm dev        # web は :5173、api は :8787
```

`pnpm verify` と `pnpm test:db` が両方通れば完了です。
