# skill-evolve

LLM エージェントに渡す **「スキル文書(SKILL.md / プロンプト / マニュアル)」を自動で進化させる** ための汎用メタスキル。

> **本書は背景・キーアイデア・位置づけ(概念)のみ**を扱う。
> ワークフロー仕様の単一情報源は [SKILL.md](./SKILL.md)、人間の実務手順は [USAGE.md](./USAGE.md)。

## 背景

LLM エージェントが何を出力するかは、モデル本体の賢さよりも **「どんなスキル文書(プロンプト / カンペ / マニュアル)を横に置いて作業させているか」** で大きく決まる。問題はそのスキル文書をどう育てるか。素朴に「LLM 自身に直しといて」と頼むと、自分が書いたものを自分で評価できないため、退行や肥大化を見つけられないまま「直したつもり」で終わる。

近年の研究はこの壁に対し、**スキル文書(テキスト)を学習対象のパラメータと見なし、テスト集合に対する「採点 → 編集案 → 検証 → 採用 or 却下」のループで自動進化させる** 方向に進んでいる。ニューラルネット訓練で確立された規律 — 勾配 / 学習率 / 検証セット / モメンタム / 過学習防止 — を、そのままテキスト空間に持ち込む発想だ(具体的な対応関係は次節 [キーアイデア](#キーアイデア) の対応表を参照)。

本ツールはこの系譜の代表的 2 論文を、Claude Code の subagent パターンに合うよう統合した実装である:

- **SkillOpt** — *Self-Evolving Agent Skills* (Microsoft Research Asia ほか, 2026 / https://arxiv.org/abs/2605.23904)
  - 「テキスト勾配 + held-out validation + 暴走防止」をコアに、ミニバッチ更新 / エポック単位のメタ最適化 / コーチ自身のメタプロンプト更新という多層の自己進化アーキテクチャを提案
- **GEPA** — *Reflective Prompt Evolution Can Outperform Reinforcement Learning* (ICLR 2026 Oral / https://arxiv.org/abs/2507.19457)
  - 「自然言語リフレクション + Pareto frontier + 進化的探索」でサンプル効率を稼ぐ。GRPO 比でロールアウトを約 35 倍削減

本リポジトリで「**SkillOpt 方式**」と書いてあるときは、上記 SkillOpt 論文に由来する「テキスト勾配でスキル文書を最適化するループ構造そのもの」を指す。GEPA 由来の要素(リフレクション分離・棄却バッファ・将来拡張の Pareto frontier)は SkillOpt の骨格に乗せる形で取り込まれている。

---

## 目次

- [背景](#背景)
- [概要](#概要)
- [なぜ必要か(背景)](#なぜ必要か背景)
- [処理フロー(概観)](#処理フロー概観)
- [いつ使うか / 使わない場面](#いつ使うか--使わない場面)
- [位置づけと棲み分け](#位置づけと棲み分け)
- [将来拡張](#将来拡張)
- [リポジトリ構成](#リポジトリ構成)
- [使い方(クイックスタート)](#使い方クイックスタート)
- [参考文献](#参考文献)

---

## 概要

### 何をするツールか

任意の `SKILL.md`(あるいはプロンプト / 業務マニュアル / カンペ)を入力として受け取り、テストケース集に対する性能を上げる方向に **少しずつ自動編集** していくメタスキル。

エージェントの精度はモデル本体の賢さよりも「どんなカンペを横に置いて作業させているか」で大きく決まる、というのが直近 1〜2 年の常識になりつつある。問題はそのカンペをどう育てるか。本ツールはこの問いに、ニューラルネット訓練と同等の規律を **テキスト空間** に持ち込むことで答える。

### キーアイデア

| ニューラルネット訓練 | skill-evolve(テキスト最適化) |
|---|---|
| 重み (parameters) | スキル文書のテキスト |
| 勾配 (gradient) | 編集案(`add` / `delete` / `replace`) |
| オプティマイザ | コーチ subagent |
| 学習率 | `edit_budget`(1 イテレーションで採用する編集の上限数) |
| 訓練データ | train ケース |
| 検証データ | validation ケース(held-out) |
| モメンタム | 棄却バッファ(過去に効かなかった編集の記憶) |
| 学習率スケジューラ | (将来拡張)エポック単位のメタ更新 |

### 何が嬉しいか

1. **自己評価バイアスの排除** — 選手・リフレクタ・コーチを別 subagent に分離。同じ LLM が「実行→評価→修正」を兼任しない
2. **過学習の防止** — held-out validation で確かに改善したケースだけ採用
3. **退行(regression)の検出** — baseline スコアを下回ったら直前の編集をロールバック
4. **長期失敗の長期記憶** — per-run / permanent の 2 層棄却バッファでセッション跨ぎの再提案を防ぐ
5. **モデル非依存** — 改善対象はテキスト 1 枚なので、Claude で磨いたものを他モデルで使ってもそのまま効く

---

## なぜ必要か(背景)

「カンペ改善くらい、AI に『直しといて』と一発で頼めば済む」と思いがちだが、実際にやると **構造的に失敗する**:

| やりがちな素朴方法 | 何がダメか |
|---|---|
| 「直しといて」と LLM に丸投げ | 自分が書いたものを自分で評価できない。**自己評価バイアス**で「直したつもり」になる |
| 「念のため書き足そう」を繰り返す | スキルが長文化。**長いスキルは読み飛ばされて**かえって精度が落ちる(肥大化バイアス) |
| 「良くなった気がする」で採用 | 別タスクで動いていた機能が壊れても気付かない(**退行混入**) |
| 同じ失敗を毎回提案させる | 学習しない。同じ案で時間と LLM コストを溶かす |

本ツールはこれら 4 つの失敗モードに、それぞれ次の構造で対処する:

- **役割分離**(選手 / リフレクタ / コーチ)→ 自己評価バイアス対策
- **編集予算 + 局所修正のみ**(`add` / `delete` / `replace`)→ 肥大化対策
- **held-out validation + 採用閾値 + ロールバック** → 退行混入対策
- **2 層棄却バッファ(per-run + permanent)** → 同一失敗反復対策

---

## 処理フロー(概観)

各 Step の正確な仕様(入出力・判定条件・パス)は [SKILL.md](./SKILL.md) を参照。以下は概念図。

```mermaid
flowchart TD
    PM1["<b>Step -1</b> pilot + feedback function 設計<br/>少数サンプルで μ_f を実証<br/>採点が壊れていればここで止める"]
    S0["<b>Step 0</b> 静的整合チェック + 準備<br/>description ↔ body 乖離を潰す<br/>per-run 棄却バッファ初期化"]
    S1["<b>Step 1</b> 並列ミニバッチ rollout<br/>train を n 分割 → 独立な選手 subagent で並列試走<br/>完全トレース(reasoning + tool calls + tool outputs)を回収"]
    S2["<b>Step 2</b> ミニバッチ単位リフレクション<br/>各ミニバッチで独立にリフレクタを走らせ<br/>失敗パターン仮説を自然言語で診断"]
    S3["<b>Step 3</b> 提案統合 → 学習率まで圧縮<br/>add/delete/replace 提案を統合 → 重複削除 → 優先順位付け<br/>edit_budget 件まで truncate"]
    S4{"<b>Step 4</b> minibatch ゲート<br/>仮適用して σ' &gt; σ ?"}
    S5["<b>Step 5</b> held-out validation 評価<br/>通過案のみ validation 全件で再試走"]
    S6{"<b>Step 6</b> 採否判定<br/>delta &gt;= acceptance_margin ?"}
    APPLY["採用<br/>SKILL.md に書き戻し<br/>changelog 記録"]
    REJ["却下<br/>rejection-buffer-run.yaml 追記"]
    S7{"<b>Step 7</b> 終了判定<br/>max_iter / 連続採用ゼロ / 連続ロールバック"}
    S9["<b>Step 9</b> 棄却バッファ昇格<br/>per-run → permanent<br/>頻度3回以上 or 構造的失敗を恒久ルール化"]
    DONE["停止 + サマリー出力"]

    PM1 --> S0
    S0 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 -- Yes --> S5
    S4 -- No --> REJ
    S5 --> S6
    S6 -- Yes --> APPLY
    S6 -- No --> REJ
    APPLY --> S7
    REJ --> S7
    S7 -- 継続 --> S1
    S7 -- 停止 --> S9
    S9 --> DONE

    classDef pilot fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef phase fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#000
    classDef gate fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#000
    classDef accept fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000
    classDef reject fill:#ffebee,stroke:#c62828,stroke-width:1px,color:#000

    class PM1 pilot
    class S0,S1,S2,S3,S5,S9 phase
    class S4,S6,S7 gate
    class APPLY accept
    class REJ reject
```

ループ本体は Step 1〜7 を `max_iterations` 回まで繰り返す。**Step 8(安全装置)は各イテレーション
開始時に横断的に作動** し、baseline 下回りを検出したら直前の編集をロールバックする。
**Step 9(棄却バッファ昇格)はループ停止後に 1 回だけ実行** され、次セッションへの長期記憶として残る。

実行中に出てくる「合理化」への警戒リストは [references/red-flags.md](./references/red-flags.md) を参照。

---

## いつ使うか / 使わない場面

### 使うとき

- 頻繁に使われる対象スキルを継続改善したい(同じスキルを毎週叩いている等)
- 偽陽性 / 偽陰性が増えてきて再チューニングしたい
- モデル切替(例: sonnet → opus 等)で挙動が変わった
- 改善対象が複数(10+ スキル)あり、人手で運用しきれない

### 使わないとき(正直な限界)

- **1〜3 個のスキルしか扱わない** → 立ち上げコストが見合わない。人手でレビューしながら直す方が早い
- **rubric が立てられないタスク** → 採点不能 → 自動最適化は機能しない
- **1 回限りのアドホック改善** → pilot 1〜2 時間が割に合わない
- **orchestrator スキル** → 単体 SKILL 最適化とは別問題
- **新規 / 大幅改訂直後の骨格作り** → 人間が直接編集する方が速い。本ループは骨格固め後の継続改善向き

### 適用範囲マトリクス

| 状況 | 本ツール | 代替手段 |
|---|---|---|
| スキル数 1〜3、改善頻度 月 1 回未満 | △ | 人手レビュー |
| スキル数 5〜10、たまに改善 | ◯ | minimal モードで触る |
| スキル数 10+、継続改善が必要 | ◎ | これが本領 |
| 新規スキルの骨格作り | × | 人手で書く |
| rubric が曖昧 / 主観的 | × | 適用不可 |

---

## 位置づけと棲み分け

本ツールは「人間が手で回す改善手法」を **置き換える** ものではなく、**継続改善フェーズを引き取る** ためのもの。

| フェーズ | 推奨手段 | 理由 |
|---|---|---|
| 新規スキルの骨格作り | 人間が直接編集 | 構造設計は人間の質的判断が必須 |
| 大幅改訂・構造欠陥の解消 | 人間が直接編集 | 局所修正では対処できない |
| 骨格が固まった後の継続改善 | **skill-evolve** | 自動化のメリットが効く領域 |
| 頭打ち / structural defect が貯まってきた | 人間に戻す | リフレクタが `structural` ラベルを付けるのがシグナル |

`structural_defects` が 3 件以上溜まったら、本ループを継続する前に手動で構造再編成する方が ROI が高い。本ツールはそのシグナルを定量的に出す機構として機能する。

---

## 将来拡張

本 SKILL の範囲外。別 SKILL(例: `skill-evolve-pareto`)として分離する想定。

| 拡張 | 概要 | 必要になる場面 |
|---|---|---|
| エポック単位メタ最適化 | コーチのメタプロンプト自体をエポック境界で更新 | 同じスキルを何ヶ月も継続改善するとき |
| multi-task Pareto frontier | 候補プールを Pareto frontier で管理 | 局所最適に頻繁にハマる場面 |
| System Aware Merge | 2 候補の良いとこ取りで新候補を作る genetic crossover | 系統樹分岐後の統合 |
| multi-objective Pareto(デプロイ選択) | 精度 / 簡潔さ / 安定性 / tool_economy の 4 軸 Pareto | 用途別に最適候補を選ぶ |

本 SKILL で `rejection-buffer-permanent.yaml` と `coach_meta_prompt.md` を蓄積しておくと、v2 移行時の入力として活用できる。

---

## リポジトリ構成

```
skill-evolve/
├── README.md                          ← このファイル(背景・概念のみ)
├── USAGE.md                           ← 人間の実務手順(Phase A〜D + Tips)
├── SKILL.md                           ← 本体。ワークフロー仕様の単一情報源
├── references/                        ← SKILL.md から参照される詳細(progressive disclosure)
│   ├── contracts.md                   ← 選手 / リフレクタ / コーチの起動契約
│   ├── formats.md                     ← 全データフォーマット(編集案・バッファ・config)
│   └── red-flags.md                   ← 「合理化」全パターン表
├── scripts/
│   └── skill-evolve                   ← 運用 CLI(install / init / status / check / promote)
└── examples/
    ├── pilot-template.md              ← Step -1 起動キットの汎用テンプレート
    └── coach_meta_prompt_template.md  ← コーチ subagent へのドメイン依存メタプロンプト雛形
```

対象プロジェクト側に作られる状態ディレクトリ(`.claude/skill-evolve/`)のレイアウトは
[SKILL.md のパス規約](./SKILL.md) を参照。

---

## 使い方(クイックスタート)

```bash
# 1. 本リポジトリを clone し、スキルを 1 回だけユーザーレベルにインストール
#    (~/.claude/skills/skill-evolve への symlink。全プロジェクトから使える)
git clone <this-repo> && cd skill-evolve
./scripts/skill-evolve install

# 2. 対象プロジェクトで、改善したいスキルの状態ディレクトリを scaffold
cd /path/to/your/project
/path/to/skill-evolve/scripts/skill-evolve init <対象skill名>

# 3. pilot(Step -1)を実施 — USAGE.md Phase B 参照
#    tests/test_cases.md と assets/{feedback_spec,coach_meta_prompt,pilot_report}.md を確定

# 4. Claude Code から本ループを起動
#    > /skill-evolve target=<対象skill名> で実行
```

詳細な手順・判断ポイント・トラブルシューティングは [USAGE.md](./USAGE.md)。

---

## 参考文献

- **SkillOpt: Executive Strategy for Self-Evolving Agent Skills** (Yifan Yang et al., 2026) — https://arxiv.org/abs/2605.23904
  - テキスト勾配 + 検証セット + 暴走防止 + 3 層構造(ミニバッチ更新 / エポック単位のメタ最適化 / コーチ自身のメタプロンプト更新)
- **GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning** (ICLR 2026 Oral) — https://arxiv.org/abs/2507.19457
  - 自然言語リフレクション + Pareto frontier + 進化的探索 + サンプル効率(GRPO 比 35x ロールアウト削減)
