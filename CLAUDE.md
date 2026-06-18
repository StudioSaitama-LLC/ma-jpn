@AGENTS.md

# 間｜MA（ma-jpn）

「間（ま）」＝立ち止まること・余白を持つことの価値を扱うメディアのポータルサイト。Next.js を**静的書き出し**して GitHub Pages に配信する。

## Stack
- Next.js（**非標準版** — 上の `@AGENTS.md` の警告参照）＋ React（React Compiler 有効）＋ TypeScript
- Tailwind CSS v4（`@tailwindcss/postcss`）
- 静的書き出し（`next.config.ts` の `output: "export"` → `out/`）

## Key commands
- `npm run dev` — `next dev`（ローカル開発）
- `npm run build` — `next build`（静的書き出し → `out/`）
- `npm run start` — `next start`
- `npm run lint` — `eslint`

## Structure
- `src/app/` — App Router ページ
- `src/components/` — UI コンポーネント
- `src/lib/` — ユーティリティ
- `content/` — コンテンツデータ（`note.json` / `podcast.json` / `youtube.json`）
- `public/` — 静的アセット

## Notes
- **デプロイ**: push で GitHub Actions（`.github/workflows/deploy.yml`）が `out/` を GitHub Pages に配信＝独立デプロイ単位。
- コンテンツ更新は `content/*.json`（note / podcast / youtube）を編集。
- repo 名は `ma_jp`（package.json）だがプロダクトは「間｜MA」。案件 docs は別 repo `clients/manaka/docs`（manaka-docs）。
