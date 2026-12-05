# fridge-to-meal

冷蔵庫にある食材を登録しておくと、その食材で作れる献立を提案してくれる Web アプリです。
夕方に「今日は何を作ろう」と悩む時間を減らしたくて作りました。

https://fridge-to-meal.tkdev106.workers.dev

## できること

- 食材を名前・分量・期限と一緒に登録できます。名前は以前に入力したものから補完されます
- 「新しい献立を見る」を押すと、今ある食材から Gemini が献立を最大3件提案します。期限が近い食材ほど優先して使います
- 献立ごとに、材料が足りているか、作り方、注意事項を確認できます。作った献立は記録できます（在庫は自動では減りません）
- これまでに見た献立と作った献立を、日付ごとに振り返れます
- 招待リンクを送ると、家族と同じ冷蔵庫を共有できます
- ホーム画面に追加して、アプリのように使えます（PWA）

スマホアプリ版（Expo）は別のリポジトリで開発しています。

## 技術

- web: React 19 + Vite（PWA）
- api: Hono on Cloudflare Workers
- DB・認証: Supabase（Postgres + Auth）、Drizzle、Hyperdrive
- 献立の生成: Gemini（`gemini-3.6-flash`）

## 設計で工夫したこと

- api はコンテキスト（在庫・献立・世帯）ごとにディレクトリを分け、それぞれをドメイン・ユースケース・インフラ・API の4層で構成しています。層の依存の向きは dependency-cruiser で自動的にチェックしています
- 世帯ごとのデータは Postgres の RLS で分離しています。api は1リクエストを1トランザクションで処理し、利用者の情報（JWT のクレーム）はそのトランザクションの中でだけ設定します
- LLM の出力は毎回同じとは限らないため、そのままは保存しません。Gemini には JSON スキーマに沿って出力させ、コードでも内容を検証したうえで、TypeSafe AI の判定モデル Jev に評価させています。すでにある献立と言い回しが違うだけのものや、1回の提案の中で主な食材と調理法が同じものを見つけて除き、足りなくなった分は1回だけ作り直します
- 設計上の判断は [`docs/adr.md`](docs/adr.md) に ADR として記録しています
- 実装の大半は Claude Code に任せています。そのためのルールやエージェントの設定は [`CLAUDE.md`](CLAUDE.md) と `.claude/` にあります

ほかのドキュメントは [`docs/`](docs/) にあります。要件は `requirements.md`、ドメインモデルは `domain-model.md`、構成と環境変数は `architecture.md` にまとめています。

## ローカルで動かす

Node 22 以上と pnpm 10 が必要です。環境変数は [`docs/architecture.md`](docs/architecture.md) を参照してください。

```sh
pnpm install
pnpm db:up      # ローカルの Postgres を起動（Docker がなければ pnpm db:up:native）
pnpm dev        # web は :5173、api は :8787 で起動
```

変更を入れる前に、`pnpm verify` と `pnpm test:db` の両方が通ることを確認しています。
