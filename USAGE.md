# skill-evolve 運用手順書

この手順書は、**自分のプロジェクトの Claude Code スキル(SKILL.md)を skill-evolve で継続改善したい開発者**向け。読み終えると、初回の立ち上げ(半日以内)と、以降繰り返す改善サイクル(1 回 45 分〜2 時間、うち人間の作業は 40 分以下)を、事故らずに回せるようになる。Claude Code の基本操作を知っていれば読める。SkillOpt / GEPA の理論は知らなくてよい。

初回は上から順に読む。2 回目以降は目次から今いるフェーズを引く。文書の分担:

| 知りたいこと | 読む文書 |
|---|---|
| **人間が何をいつやるか**(本書) | USAGE.md |
| なぜこの仕組みか(背景・キーアイデア) | [README.md](./README.md) |
| ループ内部の仕様(Step -1〜9) | [SKILL.md](./SKILL.md) |
| 起動契約・データ形式・Red flags 全表 | [references/](./references/) |

---

## 目次

- [運用の全体像: 立ち上げ 1 回 + 改善サイクルの繰り返し](#運用の全体像-立ち上げ-1-回--改善サイクルの繰り返し)
- [始める前の確認: rubric が書けないスキルには使えない](#始める前の確認-rubric-が書けないスキルには使えない)
- [Phase A: セットアップ — コマンド 2 つ、5 分で終わる](#phase-a-セットアップ--コマンド-2-つ5-分で終わる)
- [Phase B: pilot — 採点関数を人間の直感に合わせ込む](#phase-b-pilot--採点関数を人間の直感に合わせ込む)
- [Phase C: 本ループ — 投げて待つ。人間の仕事は停止判断だけ](#phase-c-本ループ--投げて待つ人間の仕事は停止判断だけ)
- [Phase D: 結果判定 — スコアではなく編集の中身で合否を決める](#phase-d-結果判定--スコアではなく編集の中身で合否を決める)
- [継続運用: 複数スキルは status で俯瞰し、1 つずつ回す](#継続運用-複数スキルは-status-で俯瞰し1-つずつ回す)
- [手作業をさらに減らす小技](#手作業をさらに減らす小技)
- [困ったとき: 症状から引くトラブルシューティング](#困ったとき-症状から引くトラブルシューティング)
- [チェックリスト(印刷用)](#チェックリスト印刷用)
- [FAQ](#faq)

---

## 運用の全体像: 立ち上げ 1 回 + 改善サイクルの繰り返し

運用は 2 部構成になっている。**立ち上げ(Phase A〜B)は対象スキルごとに 1 回だけ**行い、以降は **改善サイクル(Phase C〜D)を必要になるたびに繰り返す**。

```mermaid
flowchart LR
    A["Phase A<br/>セットアップ<br/>(5 分)"] --> B["Phase B<br/>pilot<br/>(1〜5 時間)"]
    B --> C["Phase C<br/>本ループ実行<br/>(自動 45 分〜2 時間)"]
    C --> D["Phase D<br/>結果判定<br/>(人間 10〜30 分)"]
    D -->|"改善が続く"| C
    D -->|"頭打ち"| I["1〜3 ヶ月あけて<br/>test_cases を追補"]
    I --> C
    D -.->|"モデル切替時"| B

    classDef human fill:#fff3e0,stroke:#e65100,color:#000
    classDef auto fill:#e3f2fd,stroke:#1976d2,color:#000
    class A,B,D,I human
    class C auto
```

**原則は「設計と判断は人間、実行と計測は自動」**。自動側では 3 種の subagent が分業する — **選手**(対象スキルでテストケースを実行)・**リフレクタ**(失敗を診断)・**コーチ**(編集案を生成)。本書ではこの 3 つの名前だけ覚えれば足りる(内部仕様は SKILL.md)。人間の作業は次の表が全量で、これ以外はコマンドとループが引き取る。

| フェーズ | 人間がやること | 所要目安 |
|---|---|---|
| A: セットアップ | コマンドを 2 つ打つだけ | 5 分 |
| B: pilot | rubric 起草・直感との突合・編集案の試読 | minimal 1〜2 時間 / full 3〜5 時間 |
| C: 本ループ | (任意)観察と、危ないサインでの停止判断 | 0〜10 分 |
| D: 結果判定 | 採用編集のレビュー・恒久ルール化の判断 | 10〜30 分 |

逆に、次の 4 つは **自動化してはいけない**(理由は [references/red-flags.md](./references/red-flags.md)):rubric の自動修正 / Red flags の自動却下 / permanent buffer への自動昇格 / スコアだけでの結果判定。いずれも「判断ミスがそのまま採点基準や恒久ルールに固定される」ため、最終判断は人間に残す。

---

## 始める前の確認: rubric が書けないスキルには使えない

先に適用可否を判定する。**「これが落ちたら全体失敗」という要件(`[critical]`)を 1〜3 個言語化できないスキルは適用対象外**。採点できないものは自動最適化できない。無理に進めず、対象スキル自体の見直しか別の改善手段を検討する。

適用できる場合は、以下が揃っていることを確認してから Phase A へ進む:

| 前提 | 確認方法 |
|---|---|
| Claude Code がインストール済み | `claude --version` |
| 対象スキルが `.claude/skills/<name>/SKILL.md` に存在 | `ls .claude/skills/` |
| 対象スキルを 1〜2 回は通常実行し、入出力の形を理解している | 手動で `/<対象skill名>` を実行 |
| 対象スキルの frontmatter description と body に乖離がない | 乖離があれば先に手で修正(SKILL.md の Step 0a) |

---

## Phase A: セットアップ — コマンド 2 つ、5 分で終わる

セットアップは全て CLI が引き取るので、手作業はない。

### A-1. install: skill-evolve をマシンに 1 回だけ配置する

```bash
# 本リポジトリを clone した場所で
./scripts/skill-evolve install
```

`~/.claude/skills/skill-evolve` に symlink が張られ、**全プロジェクトから同じ 1 箇所を参照できる**。以降は本リポジトリで `git pull` するだけで、全プロジェクトに更新が届く。symlink を使えない環境では `install --copy` でコピー配置する(更新時は再実行)。

### A-2. init: 対象スキルの状態ディレクトリを生成する

改善したいスキルを持つプロジェクトで実行する:

```bash
cd /path/to/your/project
/path/to/skill-evolve/scripts/skill-evolve init <対象skill名>
```

これ 1 コマンドで、`.claude/skill-evolve/targets/<対象skill名>/` 配下に設定(`config.yaml`)・恒久資産の雛形(`assets/`)・テスト置き場(`tests/`)が揃い、`.gitignore` に per-run データの除外ルールが追記される。**対象スキルのディレクトリには何も置かれない**(SKILL.md 1 枚のままクリーンに保たれる)。

> [!note] git 管理の方針(init が設定済み。手作業は不要)
> `assets/` と `tests/` はコミット対象。履歴に残ることが「育つ知識ベース」の正体。
> gitignore 対象は使い捨ての `runs/` 配下だけ。

---

## Phase B: pilot — 採点関数を人間の直感に合わせ込む

**本ループの品質は採点関数 μ_f の精度で決まる。pilot はその μ_f を人間の直感と一致させる工程で、飛ばすと後段が全部無駄になる**(壊れた採点で最適化すると、スキルは誤った方向に歪む)。完了条件は「**μ_f の採点と人間直感の一致率 90% 以上**」と「コーチの編集案が妥当」の 2 つ。

### B-1. pilot_mode を選ぶ: まず minimal、手応えが出たら full

立ち上げ投資は 2 段階から選ぶ。**初めての対象スキルは minimal から始める**。minimal でも permanent buffer(効かない編集の記憶)は通常通り蓄積されるので、後から full に格上げしても学びは引き継がれる。

| pilot_mode | test_cases | 立ち上げ目安 | 使いどころ |
|---|---|---|---|
| `minimal` | 6 件 (train 4 / val 2) | 1〜2 時間 | 効きそうか先に確認したい / お試し |
| `full` | 12 件 (train 8 / val 4) | 3〜5 時間 | 本格運用、継続改善 |

minimal で 1 サイクル回して手応えがあれば full に格上げ、手応えゼロなら手動チューニングに戻る。選んだモードは `targets/<name>/config.yaml` の `pilot_mode` に書く。

### B-2. test_cases と採点基準(feedback_spec)を書く

pilot の材料は 2 つ — テストケースと、それを採点する物差し(μ_f)。両方ともここで書く。

**まず test_cases**: `init` が生成した雛形 `targets/<name>/tests/test_cases.md` を埋める(形式の正本は [references/formats.md](./references/formats.md))。**素材は「ユーザーから実際に上がった不具合報告」が理想**。合成データは rubric が甘くなりがちで、本番との乖離が出る。ゼロから書くと筆が止まるので、過去の PR コメントや Slack スレッドからの半自動生成も使える([小技 1](#小技-1-test_cases-を過去ログから半自動生成))。

書くときの目安:

| 項目 | 目安 |
|---|---|
| 1 ケースの prompt サイズ | 5〜30 行(長すぎると pilot で手が動かなくなる) |
| 1 ケースの rubric 項目数 | 4〜8 個 |
| `[critical]` の数 | 各ケースの rubric に 1 個以上。ただし critical として扱う **要件の種類** はスキル全体で 1〜3 個に絞り、複数ケースで再利用する(全部 critical にすると優先度が消える) |
| 成功ケース : 失敗ケース | 6:4 〜 7:3 |
| 境界ケース(判定が分かれる微妙な入力) | 必ず 1 件入れる |

入力データが要るケースは `tests/fixtures/case-XX/` に 1 ケース 1 ディレクトリで置く。ケースごとに「期待される出力の要点(ground truth)」も添えておくと、次の B-3 の採点が楽になる。

**次に採点基準**: rubric が書けたら、その判定文言を `targets/<name>/assets/feedback_spec.md` に転記して **μ_f(採点関数)の仕様として起草する**。`init` が雛形を生成済みで、埋め方の実例は [examples/pilot-template.md](./examples/pilot-template.md) の 1 節にある。**スコアは 0〜100(rubric 加重達成率 × 100)** — 本ループの採用判定 `acceptance_margin: 5` と同じ単位なので、ここを 0〜1 で書くと margin を永遠に満たせなくなる。

### B-3. 手動で走らせ、採点と直感を突合する — ここが pilot の本丸

不一致が出たら **rubric を直す**。対象スキルが悪いのではなく、採点の物差しが悪い。手順:

1. **対象スキルを手動実行する**: `/<対象skill名>` に test_cases の prompt を順に投げ、出力を保存する
2. **μ_f の採点を見る前に「第一印象」を記録する**: 各出力の「OK っぽさ」を 1〜5 で書く。先に書くことで、採点を見たあとの後出しジャンケン(直感の歪み)を防ぐ
3. **feedback_spec.md の rubric で採点する**: 自分で rubric を当ててもよいし、`claude -p "feedback_spec.md に従って次の出力を採点して: <出力>"` と採点させてもよい(採点がブレるようなら[小技 2](#小技-2-採点の-ブレ-を早期検出する)で項目を特定して二者択一化する)
4. **第一印象と μ_f を表で並べ、不一致の原因を rubric に反映する**

```markdown
| case | 第一印象 (1=明らかに失敗, 5=満点) | μ_f 採点 | 一致? | 不一致なら原因 |
|---|---|---|---|---|
| case-01 | 5 | ○ (95) | ✅ | — |
| case-02 | 2 | ○ (72) | ❌ | r4 が甘い → [critical] 化 |
| case-03 | 4 | × (41) | ❌ | r2 が厳しすぎる → 「部分的」許容に修正 |
```

一致率で次の行き先を決める:

- **90% 以上** → B-4 へ進む
- **70〜90%** → rubric を 1〜2 回修正して再突合
- **70% 未満** → rubric が根本的に間違っている。test_cases から見直す

### B-4. コーチの編集案を試読する: 効かない提案を見分ける

コーチが妥当な案を出せるかを、採用なしの 1 イテレーション(試読専用の指示)で確認する:

```
Claude Code セッションで:
> /skill-evolve target=<対象skill名> で、train を 4 件選んで
  1 イテレーションだけ回してください。
  コーチの編集案は出力だけして、採用はしないでください。
```

出てきた編集案を読んで、3 点を確認する:

- [ ] 編集が rubric の失敗ケースに対応している
- [ ] 過剰な抽象化や全書き換えではない(局所修正に留まっている)
- [ ] [references/red-flags.md](./references/red-flags.md) の合理化パターンに該当する提案が混ざっていない(該当はしないが「明らかに効かない」と直感する提案があれば、後で恒久禁止ルール化する候補として控えておく)

1 つでも ❌ なら `assets/coach_meta_prompt.md` のドメイン前提・禁止事項を直して再試行する。

### B-5. コストを見積もり、Go / No-Go を決める

1 イテレーションの LLM 呼び出しはおよそ 30〜80 回。内訳で見積もる:

```
選手:     train 全件(ミニバッチに分割して並列実行)
リフレクタ: n_minibatches 個
コーチ:    1 個
ゲート:    編集案数 × train 件数
validation: 編集案数 × validation 件数
→ 合計 × max_iterations × 1 呼び出しの平均トークン × 単価 = 想定総コスト
```

計算例(minimal: train 4 / val 2 / 編集案 3 件 / 2 イテレーション):
`(4 + 2 + 1 + 3×4 + 3×2) = 25 回/イテレーション × 2 = 約 50 回`。
1 呼び出しを平均 1〜3 万トークンと置き、使うモデルの料金表を掛けて総額を出す。
予算オーバーなら `n_minibatches` や `max_iterations` を下げる。

### B-6. 成果物 3 ファイルを assets/ に確定して pilot 完了

```
targets/<name>/assets/
├── feedback_spec.md         ← μ_f の最終仕様(B-3 の突合で確定)
├── coach_meta_prompt.md     ← コーチへのドメイン前提(B-4 で調整)
└── pilot_report.md          ← 一致率 + コスト試算 + Go/No-Go 判定
```

3 ファイルが揃い、一致率 90% 以上・編集案妥当・コスト予算内の 3 条件が ✅ なら Phase C へ。
なお `assets/` には `init` が生成した baseline.md(起点バックアップ)・changelog.md・rejection-buffer-permanent.yaml も並んでいる。後の 2 つは本ループが自動で更新していくファイルで、pilot では触らない。

---

## Phase C: 本ループ — 投げて待つ。人間の仕事は停止判断だけ

ループ本体(試走 → 診断 → 編集案 → ゲート → validation → 採否)は全自動で回る。人間は観察し続ける必要はなく、**危ないサインが出たときに止める判断だけ**を持つ。

### C-1. config を pilot の結果で確定する

`init` が生成済みの `targets/<name>/config.yaml` を開き、pilot の結果で調整する:

```yaml
skill_path: .claude/skills/<name>/SKILL.md
pilot_mode: full             # minimal で立ち上げ → 手応えが出たら full
max_iterations: 3            # minimal なら 2
n_minibatches: 4             # minimal なら 2
shared_permanent_buffers: []
```

`edit_budget`(既定 4)と `acceptance_margin`(既定 5)は共通デフォルトから継承される。**edit_budget は安易に上げない** — 4 がアブレーションでの最適値で、上げると編集ごとの寄与が混ざって測れなくなる。5 以上にするなら根拠を pilot_report に記録する。

### C-2. 起動する: バックグラウンドで投げて別作業に戻る

```
> /skill-evolve target=<対象skill名> で本ループを実行してください
```

パラメータは config.yaml から解決されるため、長い設定を貼る必要はない。一時的に変えたいときだけ `max_iterations=2` のように添える。

実行は 45 分〜2 時間かかるので、観察に張り付かない。Claude Code セッションならバックグラウンド実行を指示して投げっぱなしにするか、ヘッドレス実行 + 通知([小技 3](#小技-3-通知で待ち時間を消す))で別作業に戻る。完了すると停止サマリー(累積スコア差分・採用/試行数・主要却下パターン)が報告される。

### C-3. 危ないサインが出たら止める

途中経過は 2 箇所で見る: ループが逐次報告する **セッション出力**(ヘッドレスならリダイレクト先のログ)と、**`targets/<name>/runs/<run-id>/` 配下**(却下の記録は rejection-buffer-run.yaml、イテレーションごとの作業ファイルは iter-N/)。確認するのは次の 5 シグナルだけで足りる:

| シグナル | 良いサイン | 危ないサイン |
|---|---|---|
| 選手の不明瞭点・裁量補完 | 数が減っていく | 増えていく(スキルが余計に曖昧になっている) |
| tool_uses 偏り | ケース間で均等 | 1 ケースだけ突出(構造的欠陥の疑い) |
| コーチの編集案の重複度 | 複数ミニバッチで一致 | 毎回バラバラ(診断が定まっていない) |
| minibatch ゲート通過率 | 50〜70% | 100%(ゲートが機能していない)or 0%(コーチが空振り) |
| validation スコア推移 | 単調増加 or 安定維持 | 振動 / 単調減少 |

次の 3 つはただちに実行を止めて介入する:

1. **validation スコアが baseline を下回った** — 本来は自動ロールバック(SKILL.md Step 8)が発動する。発動していなければバグなので、手動で `assets/baseline.md` から戻す
2. **同じ編集案が 3 イテレーション連続で却下されている** — `promote` で候補を確認し、恒久禁止ルールに昇格させる(Phase D-3)
3. **選手レポートに「指示が矛盾している」が頻出** — description ↔ body の乖離が広がっている。ループを止めて手で整合を取り直す

止め方はセッション実行なら中断(Esc / Ctrl+C)、ヘッドレスならプロセスの kill でよい。**対象スキル本体への書き込みは編集の採用確定時にしか起きない**(仮適用は runs/ 配下の別ファイル)ため、途中で止めても対象スキルは壊れない。

---

## Phase D: 結果判定 — スコアではなく編集の中身で合否を決める

**validation スコアが上がっていても、frontmatter 改変や肥大化が混ざっていれば失敗**。機械で検出できる違反を `check` で先に潰し、残った「編集の質」を人間が読んで判定する。所要 10〜30 分。

### D-1. check で機械的な違反を先に潰す

```bash
/path/to/skill-evolve/scripts/skill-evolve check <対象skill名>
```

`check` は 4 つを検出する: frontmatter 改変(コーチの絶対禁止事項)/ baseline 比 +50 行超の肥大化 / 総行数 500 行超 / 追加行の保険的表現(「念のため」等)。🚨 が出たら D-2 で該当編集を revert する。

**警告ゼロでも changelog は必ず読む**。スコア改善の裏の質的劣化は機械では見えない。`targets/<name>/assets/changelog.md` で確認するのは 4 点:

- [ ] baseline からの累積 train / validation スコア差分が正
- [ ] 採用編集 / 試行編集の比が 20〜40%(外れていたら要因を確認)
- [ ] ミニバッチ別の提案採用率に大きな偏りがない
- [ ] 主要却下パターンが理解できる失敗モードである

### D-2. 採用編集を読む: 局所修正か、肥大化していないか

採用された編集の本文を読み、3 点を確認する:

- **局所修正に留まっているか** — 構造を書き換える大変更は禁止
- **frontmatter に変更がないか** — `check` が検出するが目視でも確認
- **「念のため」追加や過剰な抽象化が混ざっていないか** — 肥大化バイアスの典型

問題のある編集は手で revert し、`assets/rejection-buffer-permanent.yaml` の `coach_instruction` に「以降この種の編集は禁止」と明記する。これで同じ提案は二度と出てこない。

### D-3. promote の候補から恒久ルールを人間が選ぶ

候補の抽出とクラスタリングは CLI がやる。**人間の仕事は採否の判断だけ**:

```bash
/path/to/skill-evolve/scripts/skill-evolve promote <対象skill名>
```

`promote` は全 run を横断して「3 回以上却下された類似編集」と「structural テーマ(局所修正では直らない構造欠陥)」を列挙し、permanent buffer への追記スケルトンを出力する。それを読んで:

1. **本当に恒久ルール化してよいか判断する**(3 回却下でも偶然のことがある。迷ったら昇格させず次の run の様子を見る)
2. OK ならスケルトンを `assets/rejection-buffer-permanent.yaml` に貼り、`coach_instruction` を仕上げる
3. 同ドメインの複数スキルに共通するパターンは、`assets/` ではなく `.claude/skill-evolve/shared/<domain>.yaml` に書き、各 target の `config.yaml` の `shared_permanent_buffers` に登録する

> [!important] 昇格の最終判断は必ず人間
> 自動昇格を組むと判断ミスが恒久ルール化する。CLI は候補を出すだけに留めてある。

なお恒久ルールの置き場所は permanent buffer だけでよい(コーチは毎回 buffer 全文を読む)。`coach_meta_prompt.md` への転記は不要で、触るのは「ドメイン前提そのものが変わったとき」だけ。

### D-4. 結果に応じて次サイクルを決める

| 結果 | 次アクション |
|---|---|
| 頭打ちまで回した(連続 2 イテレーション採用ゼロで自動停止) | 1〜3 ヶ月あけ、test_cases に新ケースを追補してから再実行 |
| 採用編集ゼロで終了 | 構造設計に問題あり。手動チューニングに戻る |
| 大幅改善 | 同じスキルを別モデルで実行して転移性を確認 |

---

## 継続運用: 複数スキルは status で俯瞰し、1 つずつ回す

複数の対象スキルを運用し始めたら、全体把握は `status` に任せる:

```bash
/path/to/skill-evolve/scripts/skill-evolve status
```

target ごとの pilot 状態・run 数・最終実行日・permanent buffer / structural_defects 件数が一覧され、**structural_defects が 3 件以上の target には警告が付く**。これが「自動改善をやめて手動で構造再編成すべきスキル」の順番待ちリストになる。

継続運用の勘所は 4 つ:

- **展開は 1 つずつ**。Phase D の人間判断(編集レビュー・昇格判定)は並列処理しきれない。まず 1 スキルで A〜D を一通り回して感覚を掴む
- **頭打ちになったら間隔を空ける**。直近 2 サイクルの改善幅が +2 pt 未満になったら、実行間隔を週次 → 月次 → 四半期と 1 段ずつ広げる
- **モデル切替時は必ず再 pilot**。sonnet → opus 等の切替で μ_f の挙動は微妙にズレる。test_cases はそのままでよいので、B-3 の突合と B-4 の試読だけ通し直す
- **permanent buffer は「効かないパターン辞典」として育てる**。3 ヶ月も運用すると、そのドメイン固有の「LLM が考えがちだが実際は効かない提案」が分類されてくる。別チーム・別プロジェクトへ移植するときの最初の入力になる

---

## 手作業をさらに減らす小技

「人間がやるべき」と言っても、毎回ゼロから書くのは消耗する。**「人間が判断しやすい状態」まで自動で持っていく**のが王道。ただし[全体像](#運用の全体像-立ち上げ-1-回--改善サイクルの繰り返し)で挙げた自動化禁止 4 項目 — 特に [B-3 の第一印象記録](#b-3-手動で走らせ採点と直感を突合する--ここが-pilot-の本丸)と [D-3 の昇格判断](#d-3-promote-の候補から恒久ルールを人間が選ぶ) — は LLM 化しない。そこを自動化すると突合と昇格の意味が消える。

### 小技 1: test_cases を「過去ログ」から半自動生成

対象スキルがコードレビュー系なら、過去の PR レビューコメントが宝の山:

```bash
claude -p "以下の PR コメント群から、test_cases.md の case 雛形を 8 件生成して。
            各 case には prompt(対象ファイルパスを含む)と rubric を書く。
            rubric は実際にレビュアーが指摘した観点をベースに、[critical] を 1〜3 個含めること。
            <PR コメントを貼る>"
```

生成されたケースは **そのまま使わず、5 分眺めて 1〜2 個修正する**。80% できているものを直す方が、ゼロから書くより遥かに速い。

### 小技 2: 採点の "ブレ" を早期検出する

同じ出力を 3 回採点させ、スコアがブレる rubric 項目を特定する:

```bash
for i in 1 2 3; do
  claude -p "feedback_spec に従って次の出力を採点して、JSON で結果を返して: <出力例>" \
    > pilot_scoring_$i.json
done
jq -s '[.[].rubric_scores] | transpose | map({item: .[0].id, scores: map(.score)})' \
  pilot_scoring_*.json
```

ブレる項目は主観的すぎるサイン。判定基準を二者択一化する(例:「○/部分的/×」の 3 段階を「○/×」に圧縮)。

### 小技 3: 通知で待ち時間を消す

```bash
claude -p "/skill-evolve target=<対象skill名>" > /tmp/skill-evolve-$$.log 2>&1 &
PID=$!
(wait $PID && osascript -e 'display notification "skill-evolve 完了" with title "Claude"') &
# 別作業に戻る
```

Claude Code から起動するならバックグラウンド実行の指示で同じことができる。**観察するな、通知を待て**。
なおヘッドレスの `claude -p` は権限プロンプトで止まりやすい。必要なツール許可を事前に settings.json の allowlist か `--permission-mode` で与えておく。

### 小技 4: 2 個目以降の pilot は既存 target から複製する

新スキルにも `init` を済ませたうえで、既存 target の feedback_spec を複製し、差分だけ LLM に書き換えさせる:

```bash
NEW=review-fooo
cp .claude/skill-evolve/targets/review-bar/assets/feedback_spec.md \
   .claude/skill-evolve/targets/$NEW/assets/feedback_spec.md

claude -p "次のスキル間の差分を踏まえて、feedback_spec.md を新スキル用に書き換えて。
            ただし [critical] の数と weight 構造は維持すること:
            旧: <.claude/skills/review-bar/SKILL.md>
            新: <.claude/skills/$NEW/SKILL.md>"
```

### 小技 5: ナイトリーで再実行を忘れない

頭打ち後の「数ヶ月あけて再実行」を忘れがちなら cron に載せる:

```bash
# crontab -e — 月次で全対象スキルを回す
0 3 1 * * cd /path/to/project && \
  for T in $(ls .claude/skill-evolve/targets/); do \
    claude -p "/skill-evolve target=$T で本ループを実行" \
      >> .claude/skill-evolve/monthly-$(date +\%Y-\%m).log 2>&1; \
  done
```

ただし **Phase D のレビューは人間が朝イチで実施**。レビューなしの自動マージは厳禁。

### 小技 6: 学びを次のスキルに転用する

複数回実行したら、changelog と permanent buffer から「効く編集 / 効かない編集」の特徴を抽出して再資産化する:

```bash
claude -p "次の changelog.md と rejection-buffer-permanent.yaml を読んで、
            このスキルに固有の『効く編集の特徴』と『効かない編集の特徴』を
            それぞれ 3 パターンずつ抽出して。
            出力先: .claude/skill-evolve/targets/<name>/assets/patterns_summary.md"
```

これが次の対象スキルの `coach_meta_prompt.md` の初期材料になる。

---

## 困ったとき: 症状から引くトラブルシューティング

### minibatch ゲートで全提案が落ちる(編集後スコア σ' が編集前 σ を超えない)

| 原因 | 対処 |
|---|---|
| μ_f が変動的(同じ出力でも採点がブレる) | feedback_spec を見直し、判定基準を二者択一化([小技 2](#小技-2-採点の-ブレ-を早期検出する)) |
| ミニバッチが小さすぎてノイズ支配 | `n_minibatches` を減らす(4→2)か train を増やす |
| コーチが train 過学習の編集を出している | `assets/coach_meta_prompt.md` に「train 特定ケースを名指しした編集禁止」を追記 |

### validation で baseline を下回り続ける(ロールバックが毎回発動)

| 原因 | 対処 |
|---|---|
| validation ケースが train と質的に違う | データ分割を見直し、性質が近いペアにする |
| acceptance_margin が緩すぎてノイズ採用 | margin を 5→8 程度に上げる |
| スキル設計に構造的欠陥 | ループを止めて手動チューニングに戻る |

### コーチが同じ提案を繰り返す

- per-run buffer が run 開始時に新規作成されていない → run ディレクトリ(`runs/<run-id>/`)が作られているか確認
- permanent buffer に昇格させていない → `promote` で候補を確認し、D-3 の手動昇格を実施

### 選手レポートの「不明瞭点」がイテレーションごとに増える

- 採用編集が追加方向に偏っている(肥大化バイアス) → coach_meta_prompt に「`add` と `delete` のバランスを取る」「冗長セクションは積極的に `delete`」を追記
- description と body の乖離が広がっている → ループを止めて整合を取り直す(SKILL.md Step 0a)

### コストが想定の 2〜3 倍になる

- subagent のレポートが膨らんで context が肥大 → 起動契約の「ツール戻り値要約」「推論メモ」を箇条書きに圧縮
- ゲートの通過案が多すぎる → 通過条件を「σ' >= σ + 1」程度に厳格化

---

## チェックリスト(印刷用)

### Phase A: セットアップ

- [ ] `install` 実施済み(マシンごとに 1 回)
- [ ] `init <対象skill名>` を実行し、`targets/<name>/` が生成された

### Phase B: pilot

- [ ] test_cases を pilot_mode 相当の件数用意した(critical 要件の種類 1〜3 個、境界ケース 1 件以上)
- [ ] feedback_spec.md を起草した(スコアは 0〜100)
- [ ] 第一印象 → μ_f 採点の順で突合した(後出しジャンケンなし)
- [ ] 一致率 90% 以上
- [ ] コーチ試読で 3 項目すべて ✅
- [ ] コスト試算が予算内
- [ ] assets/ に成果物 3 ファイルを確定した

### Phase C: 本ループ

- [ ] config.yaml を pilot の結果で調整した
- [ ] バックグラウンドで起動した(観察に張り付かない)
- [ ] 介入 3 条件のどれかが出たら止めた

### Phase D: 結果判定

- [ ] `check` の警告ゼロ(出たら revert)
- [ ] changelog の 4 点を確認した
- [ ] 採用編集を読み、局所修正に留まっていることを確認した
- [ ] `promote` の候補に昇格判断を下した
- [ ] 次サイクル(継続 / 放置 / 手動に戻す)を決めた

---

## FAQ

### Q1. 対象スキルが対話型(プロンプトを段階的に投げる)の場合は?

選手 subagent の起動契約に「複数ターン会話」を含める形に拡張できる。ただし pilot での再現性確保が難しくなるため、可能なら対象スキル側を「1 回の dispatch で完結する」形に再設計する方が安全。

### Q2. test_cases に機密情報が含まれる場合は?

`.gitignore` に `.claude/skill-evolve/targets/<name>/tests/` を追加してプロジェクト内に閉じるか、fixtures をマスキング済みデータで作る。`tests/` ごと別の private リポジトリに切り出す運用も可。

### Q3. 1 回の実行にどれくらい時間がかかる?

max_iterations=3 / n_minibatches=4 / train 8 / validation 4 で、1 イテレーション 15〜40 分、全体 45 分〜2 時間(subagent 平均 30 秒〜2 分)。バックグラウンドで投げて別作業しながら待つのが現実的。

### Q4. 複数スキルを並列実行できる?

技術的には可能だが推奨しない。Phase D の人間判断が並列処理しきれない。1 つずつ A→D を回す方が長期的には早い。

### Q5. permanent buffer が大きくなりすぎたら?

50 件を超えたあたりからコーチの context 消費が無視できなくなる。クラスタリングで代表案 1 件に統合するか、「最後の評価から 90 日以上再現していないパターンをアーカイブ」する運用を入れる。

---

## 関連ドキュメント

- [README.md](./README.md) — 背景 / キーアイデア / 位置づけ
- [SKILL.md](./SKILL.md) — ワークフロー仕様の単一情報源
- [references/](./references/) — 起動契約 / データフォーマット / Red flags 全表
- [examples/pilot-template.md](./examples/pilot-template.md) — pilot 起動キットのテンプレート
