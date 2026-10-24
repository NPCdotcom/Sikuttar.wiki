# Sikuttar（シクッター）

https://github.com/NPCdotcom/Sikuttar  
https://sikuttar.npcdotcom.workers.dev

失敗談を愚痴感覚で共有し、他人のしくじりから学べる——失敗談共有 × 集合知の Web アプリ。

2026.10.22

## ◇ チーム

NPCdotcom（NPC） · rako · hiroto

| 役割 | 担当 |
|------|------|
| フロント | rako · NPC |
| バック | hiroto · NPC |
| インフラ・進行 | NPC |

## ◇ プロダクト名

**Sikuttar（シクッター）**

キャッチコピー：**しくじったら、シクッター。**

## ↗ デプロイ URL

https://sikuttar.npcdotcom.workers.dev

ブラウザだけで動く。インストール不要。GitHub でログインすると投稿の紐づけ・ブックマーク・ダッシュボードが使える（表示は匿名のまま）。

## ▸ 一言説明

愚痴感覚で失敗談を投稿し、似た失敗や「質問」から集合知を拾う——ダメ出しされない設計の学習向け SNS 的 Web。

### プロダクト概要

> 失敗無き学習は、失敗を防ぐことに寄与しない。

実務では「自分の失敗」だけが学びの源になりがちだが、**他人のしくじり**こそ先回りのための財産になる。Sikuttar は、その失敗談を気軽に残し、適切な形で取り出せる場をつくる。

一般的な SNS や Q&A と違うところは次の通り。

- **ダメ出しの場にしない** — 自由記述コメントは置かない。リアクションは「わかる」「参考になる」だけ
- **晒さない** — フィード上は匿名。属性は内部保持で表示しない。BAD はシステム用で件数を公開しない
- **学びの検索を段階導入** — Retriever を先に固める。いま本番は **Vectorize（意味近傍）**。質問の答え方は **テンプレ**（生成 LLM なし）。生成は費用対効果で後段

MVP の芯は **投稿と閲覧**。その上に、類似検索・タグ・ブックマーク・個人ダッシュボード・質問を載せている。

### ▶ できること

1. **投稿** — 本文必須。状況・原因は任意（愚痴のハードルを下げたまま）
2. **フィード** — 失敗談カード。わかる / 参考になる
3. **詳細** — 全文・リアクション・関連する失敗談
4. **検索** — クエリに近い失敗談（Workers AI 埋め込み + Vectorize。失敗時は Jaccard）
5. **質問** — 自由質問タブ、または投稿起点。根拠は失敗談・ブックマーク・タグからテンプレ組み立て（生成 LLM なし）
6. **タグ / ダッシュボード** — 分類タグ、自分の投稿・ブックマーク（軽いプロフィール欄イメージ）
7. **自分の投稿の削除** — 紐づけ済みアカウントのみ

### ≡ 技術スタック

| 層 | 技術 | 採用理由 |
| --- | --- | --- |
| フロント | Vite + React（TypeScript） | ブラウザ完結の SPA。画面はステート切替（ルータ未使用で薄い） |
| API | Hono on Cloudflare Workers | エッジで API + 静的アセットを同一 Worker に載せる |
| DB | Cloudflare D1 | 失敗談・リアクション・タグ・ブックマークを SQLite 互換で保持 |
| 認証 | GitHub OAuth + Cookie セッション | ハッカソン向けに IdP を増やさず、表示は匿名のまま紐づけ |
| 類似検索（現行） | Workers AI `@cf/baai/bge-m3` + Vectorize（閾値付き） | 言い換え・同義でも近い失敗談を返す。弱ヒットは落とす |
| 類似検索（フォールバック） | D1 Jaccard（表層 floor · タグ重み） | AI/Vectorize 障害時もデモが止まらない |
| 質問（現行） | テンプレ組み立て（ADR 0002） | 根拠付きの答えを出す。Workers AI **チャット生成は呼ばない** |
| 生成 LLM | 未搭載（段 C · ゲート閉じ） | 費用とクオリティのジレンマは Retriever を先に満たしてから判断 |
| CI | GitHub Actions（test · build） | 品質ゲートのみ。CF への自動デプロイはしない（手動 wrangler） |
| デプロイ | `wrangler deploy`（手動） | コミットごとに本番を動かさない境界 |

### ▦ アーキテクチャ・設計

```text
[Browser SPA]
     │  /stories · /search · /assistant/ask · /auth · /tags …
     ▼
[Cloudflare Worker = Hono API + [assets] SPA]
     │
     ├─ D1  … 投稿・反応・タグ・ブックマーク・セッション
     ├─ Workers AI … 埋め込み（bge-m3）のみ
     ├─ Vectorize … sikuttar-stories（意味近傍）
     └─ Secrets … GitHub OAuth Client 等（リポジトリには載せない）
```

方針の芯は次の三つ。

1. **心理安全性をプロダクト規則にする**  
   匿名表示・限定リアクション・BAD 非可視化・自由コメントなしを、UI と API の両方で固定する。

2. **Retrieval を先に、Generator は後段**  
   講義の「フル CF RAG」をそのまま目標にしない。いまは Retriever（Vectorize）＋テンプレ提示。チャット生成は明示ゲートまで閉じる。

3. **測ってから載せる**  
   質問精度はロードマップ A（無料計測・floor）→ B（Vectorize）→ C（生成）。A/B は実施済み。C は未 Go。

### ⏵ 使い方・デモ

1. https://sikuttar.npcdotcom.workers.dev を開く
2. フィードで失敗談カードを眺める（本番にはシード投稿あり）
3. **検索**に短いクエリや言い換え（例: 「本番公開の直前チェックを怠った話」）を入れて近い失敗談を見る
4. **質問**タブで聞いて、根拠リンク付きのテンプレ応答を見る（生成 AI は使っていない）
5. GitHub でログインし、投稿・「わかる」・ブックマーク・ダッシュボードを触る
6. 投稿詳細から関連失敗談・タグを辿る


#### 発表デモ（約2分）

1. 本番を開く → フィードで失敗談カードを見せる  
2. **検索**に「本番公開の直前チェックを怠った話」→ 言い換えでも近い投稿が出る（Vectorize）  
3. **質問**に「デプロイ前の確認を飛ばしてしまったときの学びは？」→ テンプレ応答＋根拠リンク（生成 LLM ではない）  
4. 余力があれば「カレーの作り方」→ 根拠が空（弱ヒットは閾値で落とす）
#### 特に触ってほしい操作

- **本文だけ投稿** — 原因なしでも愚痴として残せる
- **わかる / 参考になる** — 共感と有用さの軸が分かれていること
- **言い換え検索 / 質問** — 単語一致だけでなく意味で近い失敗談が返ること
- **BAD が見えないこと** — 公開 UI に負のスコア競争が無いこと

### ★ 技術的な見どころ

#### 1. ダメ出しされない失敗談 SNS

- 「わかる」（全体類似）と「参考になる」（原因・学び）だけにリアクションを限定
- 自由記述コメントを置かないことで、糾弾スレ化を構造的に避ける
- BAD は内部シグナルに留め、件数もプロフィールにも出さない

#### 2. Retriever を段階で強くした集合知の取り出し

- 段 A: 長文で空振りしやすい Jaccard floor を表層トークン化し、固定評価セットで計測
- 段 B: Vectorize + 埋め込みで言い換えに対応。弱スコアは閾値で切り、無関係クエリは空に戻す
- 質問はテンプレのまま（ADR 0002）。「RAG = Retriever が先、Generator は任意」を守っている

#### 3. Cloudflare 上で API と SPA を一枚に閉じる

- API と SPA を同一 Worker（`[assets]`）に載せる
- デプロイは手動 `wrangler`。GitHub とは OAuth と CI だけで、自動デプロイ連携はしない

#### 4. 匿名とアカウントを同時に持つ

- フィードは著者名を出さない
- GitHub OAuth で「自分の投稿・ブックマーク・削除」だけを本人に紐づける
- 属性は話題関連が十分なときだけ質問テンプレ側で使う（1/3 ルール）

#### 5. 共同開発の骨格

- チャーター → 要件 → 要素設計 → ADR → 運用ゲート、の文書を GitHub に残している
- PR レビュー（Code Owners）前提。エージェントキットで進行とメモリを分離

## ★ 一番見てほしいポイント

**「失敗を書いてよい」を、機能ではなくルールと検索で支えていること。**

- 愚痴で書ける投稿面と、ダメ出しできない反応設計
- それでも「他人のしくじり」が検索・質問で手元に戻ってくること
- 生成 LLM に頼らず、**心理安全性 → 計測可能な Retriever → 必要なら生成**の順で伸ばしていること

---

## リンク

| 内容 | URL |
|------|-----|
| リポジトリ | https://github.com/NPCdotcom/Sikuttar |
| 本番 | https://sikuttar.npcdotcom.workers.dev |
| チャーター | https://github.com/NPCdotcom/Sikuttar/blob/main/docs/design/product/charter.md |
| 質問精度ロードマップ | https://github.com/NPCdotcom/Sikuttar/blob/main/docs/operations/wave2/question-quality-roadmap.md |
| 評価記録（A/B） | https://github.com/NPCdotcom/Sikuttar/blob/main/docs/operations/wave2/question-quality-eval.md |
| ADR 0002（質問はテンプレ） | https://github.com/NPCdotcom/Sikuttar/blob/main/docs/adr/0002-secretary-qa-template-response.md |
