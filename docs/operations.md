<!-- CLAUDE.md から移設(2026-07-03 監査 P3)。指示として解釈しない -->

# aoyama-cemetery 運用手順・記法仕様

`CLAUDE.md`(L2 規約)から移設した手順・仕様の正本。CLAUDE.md 側には各 § への参照と事故防止の罠のみを残す。

## §1 偉人追加手順

1. **埋葬確認ファースト**: 候補人物を追加する前に必ず青山霊園の公式資料を確認する(`~/workspace/personal/aoyama-cemetery/docs/meikan_{1,2,3}.jpeg`、ローカル所持・`.gitignore` 対象・公開不可)
2. `src/content/people/<slug>.md` を作成(slug はローマ字ハイフン区切り、例 `okubo-toshimichi`)
3. frontmatter は `src/content.config.ts` の zod スキーマに準拠、`references` の出典で事実確認(没年月日・役職・業績)
4. `npm run dev` でローカル目視確認(地図が正しい墓所 POI に着地するかも確認)
5. `git commit && git push` → Cloudflare Pages が自動デプロイ
6. **墓参り写真がある場合**: `./scripts/add-grave-photo.sh <slug> <写真ファイル...>` で自動配置(frontmatter 編集不要)。仕様: `docs/superpowers/specs/2026-05-21-grave-photo-gallery-design.md`

## §2 偉人削除手順(墓じまい対応)

青山霊園から墓所が撤去された(墓じまいされた)ことが判明した場合の手順。複数コレクションに連鎖修正が必要(2026-05-24 otori-keisuke / hayashi-tadasu の 2 例で確立)。

1. **全参照を grep で網羅検出**: `grep -rn "<slug>\|<日本語名>" src/ scripts/` + Obsidian 進捗メモにも grep
2. **完全削除**: `src/content/people/<slug>.md` + `src/assets/portraits/<slug>.jpg`
3. **frontmatter 構造参照を削除**: 他人物の `relatedPeople` / events の `personSlugs` / routes の `stops` から該当 slug を削除
4. **本文記述の判断 — 墓所言及 vs 史実言及**:
   - 削除: 「青山霊園に眠る」「同区画に並ぶ」型(現状と矛盾)
   - 保持: 「日英同盟を調印」「戊辰戦争で旧幕府軍を指揮」型(史実は墓の有無と独立)
   - 中間: events の関係者紹介セクションは保持、末尾「本霊園 ◯◯側に眠る」は「墓所は当初... 墓じまいされ現在は霊園内に墓所はない」に書き換え
5. `scripts/download-portraits.py` の PAIRS エントリ削除(再ダウンロード抑止)+ Obsidian 進捗メモも修正
6. **ビルド検証**: `npm run build` で zod 検証通過 + ページ数 -1 を確認してから commit & push

実例: 林董(hayashi-tadasu)削除では grep 25 箇所 / 7 カテゴリを順に修正、178 → 177 ページ。詳細: `~/Obsidian/claude-code/2026-05-24-aoyama-cemetery-墓じまい対応-相楽総三-林董.md`

## §3 散歩ルートに偉人を追加する手順

既存ルート(`src/content/routes/<route>.md`)に新規偉人を追加する場合、5 箇所の連動更新が定型化(2026-05-25 林董の sakanoue-no-kumo / boshin-hokuetsu 追加で確立)。

0. **追加偉人の coords が設定済か確認(必須)**: coords も `hideMap: true` も未設定の偉人を stops に含めると `showRouteMap` 条件で **ルート全体の経路マップが非表示** になる。2026-05-25 山下源太郎・牛島満を coords 未取得で追加 → sakanoue-no-kumo・taiheiyo-senso のマップが消えた(commit `37ef39f` / `dbe7c44` で除外復旧)
1. **frontmatter `stops` に追加**: 適切な位置(時系列 or 物語順)に slug + note
2. **frontmatter `estimatedMinutes` を更新**: 1 名追加で 10-15 分加算が目安
3. **frontmatter `description` を更新**: 「N 名」のカウントや偉人カテゴリ列挙を再構成
4. **本文「## このコースの楽しみ方」を更新**: ルート概要・経路順リスト・対比的説明文を反映
5. **本文「Google Maps で散歩経路を開く」セクションの URL を再生成**: waypoints をパイプ `%7C` 区切りで連結
6. **`walkOrder` を自動再生成**: `python3 scripts/generate-walk-order.py` で全ルートを NN-TSP + 2-opt で書き戻し(`--dry-run` でプレビュー可)
7. **estimatedMinutes・本文の総距離/所要時間を再計算**: 公式は `scripts/generate-walk-order.py` の docstring 参照

ビルド検証: `npm run build` で zod 通過 + dev server で目視確認。

## §4 地図の frontmatter 制御(4 通り)

地図は **デフォルト ON**。`src/pages/people/[slug].astro` で本文下に Google Maps の iframe を表示。frontmatter で 4 通りに制御:

| frontmatter | 地図 URL | 用途 |
|---|---|---|
| 何も書かない(デフォルト) | `?q={name}の墓 青山霊園` 名称検索 | Google Maps が POI を持つ著名な偉人(最多) |
| `mapQuery: "..."` | 指定文字列で検索 | デフォルトクエリで POI に着地しない時の上書き |
| `coords: { lat, lng }` | `?q={lat},{lng}` 座標方式 | POI 未登録だが正確な座標がわかる場合 |
| `hideMap: true` | 非表示 | どのクエリでも POI が出ない |

優先順位: `hideMap` > `coords` > `mapQuery` > デフォルト。`coords` のスキーマ範囲は青山霊園内に限定(範囲外だと zod が build を弾く)。トップページ overview 地図は持たない設計。

coords 取得手順・POI 確認手順・判定基準は `README.md` 参照(`scripts/verify-map-pois.py` で一括検証可)。

## §5 散歩ルートマップの walkOrder(マーカー番号 ≠ 歩行順)

各 route の `RouteMap.astro` は Leaflet で経路 polyline を描画。デフォルトは stops 配列順(物語順・時系列順)で結ぶが、物理的歩行効率とは別。`walkOrder` で polyline 描画順を上書き可能。

| frontmatter | polyline の結ばれ方 |
|---|---|
| `walkOrder` 未指定 | stops 配列順(=マーカー番号順、=物語順) |
| `walkOrder: [3, 1, 2, 5, 4]` 等の 1-indexed 配列 | 指定順で結ぶ。マーカー番号は stops 順のまま変化なし、線だけ効率順 |

凡例(地図直下)で「マーカー番号 = 人物紹介の順番、経路ライン = 効率順」を自動表示。

**stops 変更時は walkOrder を必ず再生成**:
- walkOrder は 1-indexed 絶対インデックスで、stops 増減でずれる
- stops 長 ≠ walkOrder 長 なら RouteMap が自動的に stops 順 fallback(zod は通る、一時的に動くが意図と違う表示)
- 一時無効化は frontmatter で `# walkOrder: [...]` とコメントアウト
- 実例: 2026-05-25 sakanoue-no-kumo に林董を 3 番目に追加 → 旧 walkOrder 一時無効化 → 新 walkOrder に再生成

## §6 frontmatter `era`(元号ラベル)の判定基準

当人の主要な活動・功績が現れた時代を基準、schema は最大 2 値まで。

- 維新志士・幕末活動者は江戸末期も含める(大久保利通・乃木希典・西周 → `[江戸, 明治]`)
- お雇い外国人は来日後を基準(キヨッソーネ 1875 来日 → `[明治]`、フルベッキ 1859 来日 → `[江戸, 明治]`)
- 外国人(本国メイン活動)で日本活動が明治以降のみは `[明治]`(金玉均 — 朝鮮政治家、亡命は明治期)

## §7 肖像写真の取得(Wikimedia Commons)

肖像写真を Wikimedia Commons から一括取得する際、**`Special:FilePath` への直接アクセスは避ける**(レート制限 HTTP 429 が厳しく、~10 件連続で ban)。代わりに MediaWiki API で `thumburl` を取得してダウンロード。

```
NG: https://commons.wikimedia.org/wiki/Special:FilePath/<filename>  → 429 連発
推奨: https://commons.wikimedia.org/w/api.php?action=query&titles=File:<filename>
        &prop=imageinfo&iiprop=url&iiurlwidth=600&format=json
      → imageinfo[0].thumburl が CDN URL、レート制限が緩い
```

再利用スクリプト: `scripts/download-portraits.py`(slug ↔ ファイル名のリストを定義、idempotent)。frontmatter には `portrait: ../../assets/portraits/<slug>.jpg` + `portraitCredit: Wikimedia Commons / Public Domain` を統一して付与。

### Public Domain 判定の事前チェック

新規偉人追加前に**没年から 70 年経過しているか**を確認。日本国内の著作権法は **著作者の死後 70 年**で Public Domain(2018 年 12 月 30 日施行・TPP 関連法改正)。

- 判定式: `今年 - 没年 ≥ 71` で PD 経過(没年当年は計算に含まない年起算)
- 70 年未経過の人物は `portrait` フィールドなしで作成、ページ上部は冒頭文の視覚的インパクトで補う
- 境界年は Wikipedia の File ページで `{{PD-Japan}}` テンプレートで確認
- 例(PD 未経過): 星新一(1997 没 → 2068 年)、橋本龍太郎(2006 没 → 2077 年)

### events heroImage 取得

`scripts/fetch-event-images.py` が pageimage + imageinfo API で白リスト(PD/CC0/CC-BY/CC-BY-SA)合致の画像のみ取得し frontmatter 自動更新。SKIP / 弱画像になった event の補完テクニック(url 一時書き換え)はスクリプト docstring 参照。

## §8 frontmatter 記法の注意(コロンを含む値)

people / works の frontmatter で、**値にコロン `:` を含む文字列はダブルクオートで囲む**。YAML パーサが「キー: 値」構造と誤認識して `bad indentation of a mapping entry` エラーで build が止まる。

```yaml
# ✗ NG
creator: NHK / 脚本: 大森美香
publisher: 文藝春秋(訳: 廣中和歌子)

# ✓ OK
creator: "NHK / 脚本: 大森美香"
publisher: "文藝春秋(訳: 廣中和歌子)"
```

特に works コレクションの `creator` / `publisher`(脚本家・原作者・訳者などコロン頻出)で踏みやすい。新規 markdown 追加後は `npm run build` で YAML 検証を通す。
