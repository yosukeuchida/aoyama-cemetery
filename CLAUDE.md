# aoyama-cemetery — L2 規約

## 上位ルール参照

- L0: `~/workspace/CLAUDE.md`
- L1: `~/workspace/personal/CLAUDE.md`

## プロジェクト概要

- **アクセス: 完全 public**(GitHub public repo + Cloudflare Pages 配信、コミット内容は外部公開される前提)
- 公開 URL・スタック・ホスティング詳細は `README.md` 参照
- 設計書: `docs/superpowers/specs/2026-05-21-aoyama-cemetery-site-design.md` / 実装計画: `docs/superpowers/plans/2026-05-21-aoyama-cemetery-site.md`
- 運用手順・記法仕様の正本: `docs/operations.md`(偉人追加/削除・ルート編集・地図/walkOrder・era 判定・肖像取得・frontmatter 記法)

## 偉人の追加・削除

- 追加手順: `docs/operations.md` §1 参照
  - **罠**: 追加前に必ず埋葬確認(`docs/meikan_{1,2,3}.jpeg` — ローカル所持・`.gitignore` 対象・公開不可)
- 削除(墓じまい)6 step: `docs/operations.md` §2 参照
  - **罠**: 複数コレクションに連鎖修正が必要(relatedPeople / events personSlugs / routes stops / `download-portraits.py` PAIRS)。grep 網羅 → `npm run build` でページ数 -1 確認まで完了としない

## 管理画面(`admin/`、2026-05-28 新規)

既存偉人の coords / 墓写真 / frontmatter 編集はローカル Streamlit 管理画面から行う。新規偉人追加は引き続き `/add-person` スラッシュコマンド。起動方法・画面構成は `admin/README.md`、spec / plan は `docs/superpowers/{specs,plans}/2026-05-28-grave-admin*.md`、構築ログは `~/Obsidian/claude-code/2026-05-28-aoyama-admin-streamlit-build.md` を参照。本節は AI 改修時の挙動仕様と罠のみ。

### 自動 commit + push(重要)

保存操作ごとに **対象ファイルだけ単独 commit して `origin/main` に自動 push**。Cloudflare Pages が ~2 分で本番反映。

- 保存 = 本番反映。typo に注意。zod 失敗時は build が落ちて旧版が残る
- commit message は操作種別から自動生成(例: `feat(people): okubo-toshimichi coords 更新 (35.667, 139.722)`)
- main ブランチ以外では abort、push 失敗時は UI にエラー表示

### admin 改修時の注意

- `admin/lib/content_io.py` の ruamel.yaml round-trip は 136 件全件 byte 一致テスト済。PyYAML には差し戻さない(コメント・順序破壊)
- `admin/lib/photo_ops.py` のパス包含チェックは `Path.relative_to` を使う(`str.startswith` は sibling 漏れバグあり)
- `@st.cache_resource` は module-level 関数のみ適用(L1 アンチパターン)
- 墓写真サムネ(PIL 処理)は `ImageOps.exif_transpose` を必ず通す。iPhone 写真は EXIF orientation 付きで PIL が無視、ブラウザ/sharp は尊重するため「本番 OK / admin だけ横向き」非対称が起きる(2026-05-29 顕在化)
- pytest は `arch -arm64 admin/.venv/bin/pytest admin/tests/`

## SNS 自動投稿(`scripts/daily_bluesky_post/`、2026-06-03 新規 / 2026-06-04 X 並走化)

毎朝 8:05 JST に launchd + `claude -p`(Max plan)+ subagent 2 段 × 2 platform 構成で **Bluesky と X(旧 Twitter)に独立並走で自動投稿**。ディレクトリ名は歴史的経緯で `daily_bluesky_post` のままだが multi-platform 化済。

起動方法・シークレット配置・アーキテクチャ・初回セットアップ・テスト手順・gen_fail 再実行は `scripts/daily_bluesky_post/README.md`、spec は `docs/superpowers/specs/2026-06-03-{bluesky,x}-auto-post-design.md`、plan は `docs/superpowers/plans/2026-06-04-x-auto-post.md` を参照。本節は AI 改修時の罠のみ。

**重要な挙動仕様**: 両 platform は独立並走。片方失敗してももう片方は継続。X auth_fail / rate_limit は当日以降の X 処理を bypass(Bluesky は影響なし、逆も同様)。

### 注意事項(両 platform 共通)

- 子プロセスから `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` を必ず strip(L0 知見、`claude_runner._child_env` 参照)
- `--allowed-tools` は `-p` より前に置く(L0 知見、`claude_runner.generate_post` 参照)
- subagent 定義 4 本(`aoyama-post-writer{,-x}` / `aoyama-fact-checker{,-x}`)は frontmatter + body のみを根拠にする厳格ルールを保つ
- post-writer が body 外の有名な逸話・統計値を加えがちなので「**body にあるかどうかが唯一の判定軸**」を subagent prompt で繰り返し明示(2026-06-04 「死後 8000 円の借金」等で顕在化、prompt §5a で禁止)
- `logs/posted_bluesky.jsonl` / `posted_x.jsonl` は git commit する(idempotency 保証 — 「ログだから ignore」と判断しない)
- launchd plist の `<key>ProcessType</key><string>Interactive</string>` 必須:
  L0 補助輪「launchd ProcessType=Interactive 必須」参照(本 L2 の 2026-06-05 自動投稿で顕在化した事例元)

### Bluesky 側の注意

- **facet の index は UTF-8 byte offset** で計算(grapheme/char ではない)。日本語混在で 1 文字 = 3 byte になるため `text.encode("utf-8").rfind(...)` で byte 位置計算が必要(`bluesky_client._build_url_facets` 参照)
- atproto SDK の embed.external.thumb は pydantic strict validation。テスト fixture には本物の `BlobRef(...)` を渡す(MagicMock は `ValidationError`)

### X 側の注意

- **URL 含みツイートは課金が 13 倍ジャンプ($0.015 → $0.200/req)**。本案件は **URL を本文に含めない方針**。post-writer-x.md §5a / fact-checker-x.md でも URL 混入を禁止。詳細単価・支出上限設定は `scripts/daily_bluesky_post/README.md` §「X API 料金の注意」
- 字数カウントは **X weighted units**(CJK=2, ASCII=1)、safe limit 270 で `x_text.x_weighted_length` 計測
- 出力構成・字数仕様は `.claude/agents/aoyama-post-writer-x.md`(subagent prompt 側に集約)

## events の personSlugs 記載基準(直接関与ファースト)

events の `personSlugs` は「**その事件に直接関与した青山霊園埋葬者**」のみ記載する。2026-05-26 に旧 `.min(1)` 制約下で 19 件の無理紐付けが発生(ユーザー指摘で schema を `.default([])` に変更、commit `6f12d63`)した再発防止ルール。

- **記載してよい役割**: 主導者・首謀者(王政復古の大久保利通)/ 指揮官・司令官(沖縄戦の牛島満)/ 当事者・参加者(桜田門外の変の有村次左衛門)/ 条約・法律の調印者・責任者(治安維持法の加藤高明首相)/ 殉死者など事件と一体化した行為者(明治天皇崩御の乃木希典夫妻)
- **記載してはいけない人物**: 同時代に生きていただけ(ペリー来航時に幼児だった乃木希典)/ 分野・領域が近いだけ(朝鮮戦争に経済政策で対応した蔵相)/ 事件の影響を後に受けた(安保闘争鎮静化を担った後継首相)/ 弾圧された側だが本人は無関係(桜田門外の有村を安政の大獄に紐付け)
- スキーマは `personSlugs: z.array(z.string()).default([])` で**空配列を許容**(`.min(1)` ではない)。全員に無理に紐付けるより、空配列のまま「青山霊園関係者が誰も関与していない歴史的背景事件」として残す方が正確
- `events/[slug].astro` は `relatedPeople.length > 0` のときのみ「関連する偉人」セクションと JSON-LD `about` を表示
- **本文最終段との整合**: personSlugs に残す → 「本霊園に眠る◯◯は...」段落も残す / 外す → 該当人物への本文言及も削除し史実の俯瞰文へ / 完全に空配列 → 「本霊園に眠る」段落自体を削除し事件の歴史的位置付けで締める

## 地図機能

- 地図はデフォルト ON。frontmatter 4 通り(デフォルト名称検索 / `mapQuery` / `coords` / `hideMap`)の仕様表: `docs/operations.md` §4 参照
- 優先順位: `hideMap` > `coords` > `mapQuery` > デフォルト。`coords` のスキーマ範囲は青山霊園内に限定(範囲外だと zod が build を弾く)
- **罠: 立山墓地と本園で同じ番地表記が独立に存在する**。番地表記だけで位置を断定せず、必ず coords(または現地確認)と合わせて見る。立山墓地側は `graveSection` 末尾に「(立山墓地)」と注記する慣習(2026-05-25 立見尚文の実例、ユーザー現地確認済)
- coords 取得手順・POI 確認手順は `README.md` 参照(`scripts/verify-map-pois.py` で一括検証可)

### 散歩ルートマップの walkOrder(マーカー番号 ≠ 歩行順)

- 仕様(polyline 描画順の上書き・fallback 挙動・凡例): `docs/operations.md` §5 参照
- **罠: stops 変更時は walkOrder を必ず再生成**(1-indexed 絶対インデックスのため stops 増減でずれる。長さ不一致は zod を通るが stops 順 fallback で意図と違う表示になる)。再生成: `python3 scripts/generate-walk-order.py`

## 散歩ルートに偉人を追加する手順

- 8 step の定型手順(stops / estimatedMinutes / description / 本文 / Maps URL / walkOrder 再生成): `docs/operations.md` §3 参照
- **罠**: coords も `hideMap: true` も未設定の偉人を stops に含めると **ルート全体の経路マップが非表示** になる(2026-05-25 顕在化)。追加前に coords 設定済みか必ず確認

## コンテンツ方針

- 出典: Wikipedia(CC BY-SA)等の公開情報をベースに Claude が要約・再構成。直接コピペ禁止、必ず再構成 + `references` に出典明記
- 肖像写真は public domain(没後 70 年経過済)のみ
- 事実誤認は致命傷なのでビルド前にユーザー目視確認を必ず通す
- **本文に `**bold**` 記法を使わない**: プレーンテキストで記述(works コレクションも同様。structural な強調はセクション見出しで足りる)
- frontmatter `era`(元号ラベル)の判定基準(主要な活動時代を基準・最大 2 値): `docs/operations.md` §6 参照

## 肖像写真・event 画像の取得

- 取得手順(MediaWiki API / `scripts/download-portraits.py` / PD 判定式 / events heroImage): `docs/operations.md` §7 参照
- **罠**: Wikimedia Commons の `Special:FilePath` 直接アクセス禁止(レート制限 429 が厳しく ~10 件連続で ban)。MediaWiki API で `thumburl` を取得してダウンロードする
- **罠**: 新規偉人追加前に没年から 70 年経過(PD)を確認。未経過は `portrait` フィールドなしで作成

## frontmatter 記法の注意

- **罠**: 値にコロン `:` を含む文字列はダブルクオート必須(YAML が「キー: 値」と誤認識し `bad indentation` で build 停止)。works の `creator` / `publisher` で踏みやすい。例示: `docs/operations.md` §8 参照。新規 md 追加後は `npm run build` で検証

## 開発・デプロイ

開発コマンド・Cloudflare Pages のデプロイ前提(`NODE_VERSION=22` 必須 等)は `README.md` 参照。Astro 6 が >=22.12.0 を要求するため Node 20 ではビルドが落ちる点だけ AI 改修時の罠として留意。
