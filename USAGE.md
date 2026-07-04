# skill-evolve 使い方ガイドライン

`skill-evolve` で対象スキルを改善するまでの **人間の実務手順書**。
セットアップと定型作業は `scripts/skill-evolve` CLI が引き取るので、本書は **人間にしかできない判断**(rubric 起草・直感突合・編集レビュー・昇格判定)に絞って説明する。概念や理論は [README.md](./README.md)、ループの仕様は [SKILL.md](./SKILL.md) を参照。

---

## 目次

- [前提条件](#前提条件)
- [人間の作業 vs 自動の境界線](#人間の作業-vs-自動の境界線)
- [Phase A: セットアップ(コマンド 2 つで完了)](#phase-a-セットアップコマンド-2-つで完了)
- [Phase B: pilot(Step -1) — 最初の 1 回は必ず通す](#phase-b-pilotstep--1--最初の-1-回は必ず通す)
- [Phase C: 本ループの実行](#phase-c-本ループの実行)
- [Phase D: 結果の解釈と次アクション](#phase-d-結果の解釈と次アクション)
- [手作業を減らす Tips](#手作業を減らす-tips)
- [運用ノウハウ](#運用ノウハウ)
- [トラブルシューティング](#トラブルシューティング)
- [チェックリスト(印刷用)](#チェックリスト印刷用)
- [FAQ](#faq)

---

## 前提条件

本ガイドを実施する前に、以下が揃っていること。

| 項目 | 確認方法 |
|---|---|
| Claude Code がインストール済み | `claude --version` |
| 対象スキルが `.claude/skills/<name>/SKILL.md` に存在 | `ls .claude/skills/` |
| 対象スキルを一度通常実行して、入出力の形を理解している | 手動で `/<対象skill名>` を 1〜2 回実行 |
| 対象スキルの description ↔ body の乖離は事前に手で潰してある | SKILL.md の Step 0a を参照 |
| `[critical]` 要件が言語化できる | 「これが落ちたら全体失敗」の項目を 1〜3 個列挙できるか |

> [!warning] 「rubric が立てられない」と感じたら
> このスキルは適用対象外。本ガイドを進めずに対象スキル自体を見直すか、別の改善手段を検討する。

---

## 人間の作業 vs 自動の境界線

skill-evolve は「全自動」ではない。**判断責任を持つ作業は必ず人間が担う**設計になっている。線引きを明確に把握しておくと、不必要な手作業も、危険な自動化も避けられる。

### 一文サマリー

> 「**設計と判断は人間**、**実行と計測は自動**」

- **rubric を書く / 直感判定する / 編集を読んでレビューする / 棄却を恒久化する** ← これらは人間
- **scaffold を作る / 選手として走らせる / 診断する / 編集案を生成する / ゲートで篩う / validation する / Red flags を静的検査する / 昇格候補を抽出する** ← これらは自動(ループ本体 + CLI)

### マトリクス

| Phase / Step | 人間がやるべきこと | 自動でやるべきこと | 境界の理由 |
|---|---|---|---|
| **Phase A: セットアップ** | — | **`scripts/skill-evolve init` が全て実施** | 定型作業。判断が要らない |
| **Phase B-1: test_cases 作成** | **prompt 文 / rubric の起草** | 既存ノートからのケース抽出補助 | rubric 設計は本ループの「設計図」。LLM 起草は容易に流れる |
| **Phase B-2: 手動採点** | **「直感と一致するか」の判定** | μ_f の機械的スコア計算 | 直感の言語化 = 暗黙知の形式知化。LLM では代替不可 |
| **Phase B-3: rubric 修正** | **不一致原因の特定** | 修正案の下書き提示 | 「なぜ不一致か」は対象ドメインの知識が要る |
| **Phase B-4: コーチ動作確認** | **Red flags 検出** | 編集案の生成 | 「これは合理化された逃げ」かは経験ベース |
| **Phase B-5: コスト試算** | 予算判断 | 計算 | 投資判断は人間 |
| **Phase C-1: config 調整** | パラメータの初期値判断 | 後続イテレーションでの動的調整 | 初期値はドメイン依存 |
| **Phase C-2: 本ループ実行** | — | **全て自動**(選手 / リフレクタ / コーチ / ゲート / validation) | ここが skill-evolve の本体 |
| **Phase C-3: 実行中観察** | 介入シグナルの読み取り | メトリクスの可視化 | 「いつ止めるか」の判断 |
| **Phase C-4: 介入判断** | **本ループ停止判断** | ロールバック実行 | スキル設計疑念は人間判断 |
| **Phase D-1: changelog 読解** | **採用編集の妥当性レビュー** | `check` による静的 Red flags 検査 | 局所修正の質は人間が読む |
| **Phase D-2: 編集の revert** | 「これは肥大化バイアス」の検出 | revert 実行 | パターン認識 |
| **Phase D-3: permanent 昇格** | **昇格 / 不昇格の最終判断** | `promote` による候補抽出 + クラスタリング | 恒久ルール化は重い判断 |

### 自動化してはいけないライン

これ以上の自動化はやめておく。理由の全表は [references/red-flags.md](./references/red-flags.md) の「自動化してはいけないライン」を参照。要点だけ:

- rubric の自動修正 → 採点基準が緩む方向に流れる
- Red flags の自動却下 → そう見えて実は正しいケースを潰す
- permanent buffer への自動昇格 → 判断ミスが恒久ルール化される
- スコアだけで Phase D 完了 → frontmatter 改変・肥大化を見落とす

---

## Phase A: セットアップ(コマンド 2 つで完了)

### A-1. skill-evolve を 1 回だけインストール(マシンごと)

```bash
# 本リポジトリを clone した場所で
./scripts/skill-evolve install
```

`~/.claude/skills/skill-evolve` に symlink を張る。**全プロジェクトからこの 1 箇所を参照する**ため、プロジェクトごとの SKILL.md コピーは不要になり、`git pull` だけで全プロジェクトに更新が届く。symlink を避けたい環境は `install --copy`。

### A-2. 対象スキルごとに scaffold を生成(対象プロジェクトで)

```bash
cd /path/to/your/project
/path/to/skill-evolve/scripts/skill-evolve init <対象skill名>
```

これ 1 コマンドで以下が揃う(手作業ゼロ):

- `.claude/skill-evolve/config.yaml` — プロジェクト共通デフォルト(初回のみ)
- `.claude/skill-evolve/targets/<name>/` — `config.yaml` + `assets/`(baseline・changelog・permanent buffer・coach_meta_prompt 雛形)+ `tests/`(test_cases 雛形 + fixtures/)+ `runs/`
- `.gitignore` に `runs/` 除外ルールを追記(未追記の場合のみ)

> [!note] git 管理の方針
> `assets/` と `tests/` はコミット対象(履歴に残ることが「育つ知識ベース」の正体)。
> gitignore 対象は `runs/` 配下の per-run データだけ。init が設定するので手作業は不要。

---

## Phase B: pilot(Step -1) — 最初の 1 回は必ず通す

> **このフェーズを飛ばすと後段は全部無駄になる。** μ_f(採点関数)が壊れた状態で勾配を計算しても、誤った方向にスキルが歪んでいくだけ。

### B-0. pilot_mode を選ぶ

「触ってみるだけ」と「本格運用」では立ち上げ投資を変える。

| pilot_mode | test_cases | max_iter | n_minibatches | 立ち上げ目安 | 使いどころ |
|---|---|---|---|---|---|
| `minimal` | 6 (train 4 / val 2) | 2 | 2 | 1〜2 時間 | 効きそうか先に確認したい / お試し |
| `full` | 12 (train 8 / val 4) | 3 | 4 | 3〜5 時間 | 本格運用、継続改善 |

**推奨フロー**:

```
まず minimal で 1〜2 時間 → 手応えがあれば full に格上げ
                          → 手応えゼロなら手動チューニングに戻る or 別アプローチ
```

minimal でも **permanent buffer は通常通り更新する** ので、後で full に移行したときに学びが
引き継げる。「お試し、ただしお試しも長期成果に寄与させる」設計。
選んだモードは `targets/<name>/config.yaml` の `pilot_mode` に書く。

### B-1. test_cases を書き出す

`init` が生成した雛形 `.claude/skill-evolve/targets/<name>/tests/test_cases.md` を埋める
(形式の正本は [references/formats.md](./references/formats.md)、書き方の詳細は
[examples/pilot-template.md](./examples/pilot-template.md))。

書くときの実務目安:

| 項目 | 目安 |
|---|---|
| 1 ケースの prompt サイズ | 5〜30 行(長すぎると pilot で手が動かなくなる) |
| 1 ケースの rubric 項目数 | 4〜8 個 |
| `[critical]` の数 | 1〜3 個(全部 critical はダメ。優先度が消える) |
| 成功ケース : 失敗ケース | だいたい 6:4 〜 7:3 |
| 境界ケース(rubric が分かれる微妙な入力) | 必ず 1 件は入れる |

入力データが要るケースは `tests/fixtures/case-XX/` に 1 ケース 1 ディレクトリで置く。

### B-2. 手で対象スキルを実行して採点

```bash
# Claude Code で対象スキルを起動し、test_cases の各 prompt を順に投げる
# 出力を test_cases.md に「出力例」として貼り付けていく
```

### B-3. 人間直感との突合 — ここが本丸

採点結果を表にして、人間判断と並べる:

| case | μ_f 採点 | 人間判断 | 一致? | 不一致なら原因 |
|---|---|---|---|---|
| case-01 | ○ | ○ | ✅ | — |
| case-02 | × | × | ✅ | — |
| case-03 | ○ | × | ❌ | r4 が甘い → `[critical]` 化 |
| case-04 | × | ○ | ❌ | r2 が厳しすぎる → 「部分的」許容に修正 |

**不一致が出たら必ず rubric を直す**。対象スキルが悪いのではなく rubric が悪い。

> [!tip] 一致率の目安
> - 90% 以上: 本ループへ進んで OK
> - 70〜90%: rubric を 1〜2 回修正してから再突合
> - 70% 未満: rubric が根本的に間違っている。test_cases から見直す

### B-4. コーチを手動で 1〜2 イテレーション回す

```
Claude Code セッションで:
> /skill-evolve target=<対象skill名> を pilot モードで起動して、
  test_cases から train を 4 件選んで 1 イテレーションだけ回して、
  コーチの編集案を出力だけしてください(採用はしない)。
```

人間が編集案を読んで:

- [ ] 提案された編集が rubric の失敗ケースに対応している
- [ ] 過剰な抽象化や全書き換えではない
- [ ] Red flags(references/red-flags.md)に該当する提案が混ざっていない
- [ ] permanent buffer の `coach_instruction` 候補になりそうな「明らかに効かない」提案が混ざっていない

全て ✅ なら本ループ Go。1 つでも ❌ なら `assets/coach_meta_prompt.md` を直して再試行。

### B-5. コスト試算

```
1 イテレーション当たりの LLM 呼び出し見積もり:
  - 選手 subagent: n_minibatches 個 × (train ÷ n_minibatches) ケース
  - リフレクタ subagent: n_minibatches 個
  - コーチ subagent: 1 個
  - minibatch ゲート: 編集案数 × train
  - validation: 編集案数 × validation
合計: 概ね 30〜80 回 / イテレーション(設定による)

想定総コスト: 上記 × max_iterations × 平均トークン × 単価
```

予算オーバーなら `n_minibatches` や `max_iterations` を下げる。

### B-6. pilot 成果物を確定

```
.claude/skill-evolve/targets/<name>/assets/
├── feedback_spec.md         ← μ_f の最終仕様
├── coach_meta_prompt.md     ← コーチへの初期指示(ドメイン前提のみ)
└── pilot_report.md          ← 一致度 + コスト試算 + Go/No-Go 判定
```

---

## Phase C: 本ループの実行

### C-1. config を確認・調整

`init` が生成済みの `targets/<name>/config.yaml` を開き、pilot の結果を踏まえて調整する
(形式は [references/formats.md](./references/formats.md)):

```yaml
skill_path: .claude/skills/<name>/SKILL.md
pilot_mode: full             # minimal で立ち上げ、後で full に格上げが推奨
max_iterations: 3            # minimal なら 2
n_minibatches: 4             # minimal なら 2
shared_permanent_buffers: []
```

`edit_budget`(既定 4)と `acceptance_margin`(既定 5)は共通デフォルト
(`.claude/skill-evolve/config.yaml`)から継承。変えたいときだけ書く。

### C-2. Claude Code から起動

```
> /skill-evolve target=<対象skill名> で本ループを実行してください
```

またはヘッドレスで:

```bash
claude -p "/skill-evolve target=<対象skill名> で本ループを実行"
```

パラメータは config.yaml から解決されるため、呼び出し時に長い YAML を貼る必要はない。
一時的に上書きしたいときだけ `max_iterations=2` のように添える。

### C-3. 実行中に観察すべきもの

リアルタイムで以下を確認:

| シグナル | 良いサイン | 危ないサイン |
|---|---|---|
| 選手の不明瞭点・裁量補完 | 数が減っていく | 増えていく(スキルが余計に曖昧になっている) |
| tool_uses 偏り | ケース間で均等 | 1 ケースだけ突出(構造的欠陥仮説) |
| コーチの編集案の重複度 | 複数ミニバッチで一致 | 毎回バラバラ(診断が定まっていない) |
| minibatch ゲート通過率 | 50〜70% 程度 | 100%(ゲートが機能していない) or 0%(コーチが空振り) |
| validation スコア推移 | 単調増加 or 安定維持 | 振動 / 単調減少 |

### C-4. 介入が必要なシグナル

実行を止めて手動で介入すべきケース:

1. **validation スコアが baseline を下回った** → Step 8 のロールバックが発動しているはず。発動していなければバグ。手動で `assets/baseline.md` から戻す
2. **同じ編集案が 3 イテレーション連続で却下されている** → `scripts/skill-evolve promote <name>` で候補を確認し、permanent buffer に手動昇格
3. **選手レポートに「指示が矛盾している」が頻出** → 本ループを止めて Step 0a(description ↔ body 整合)を再点検

---

## Phase D: 結果の解釈と次アクション

### D-1. 静的チェック → changelog を読む

まず CLI で機械的に検査できるものを済ませる:

```bash
/path/to/skill-evolve/scripts/skill-evolve check <対象skill名>
```

`check` は「frontmatter 改変」「baseline 比 +50 行超の肥大化」「500 行超え」「保険的表現の混入」を検出する。**警告ゼロでも changelog は必ず読む**(スコア改善の裏の質的劣化は機械では見えない)。

```
.claude/skill-evolve/targets/<name>/assets/changelog.md
```

確認ポイント:

- [ ] baseline からの累積 train / validation スコア差分が正
- [ ] 採用編集 / 試行編集の比が 20〜40% 程度(高すぎ・低すぎは要因確認)
- [ ] ミニバッチ別の提案採用率に大きな偏りがない
- [ ] 主要却下パターン 3 つが理解できる失敗モードである

### D-2. 採用された編集を読む

特に確認すべき点:

- 編集が **局所修正** に留まっているか(構造を書き換える大変更は禁止)
- frontmatter に変更がないか(`check` が検出するが、目視でも確認)
- 過剰な抽象化や「念のため」追加が混ざっていないか(肥大化バイアス)

問題があれば該当編集を手で revert し、`assets/rejection-buffer-permanent.yaml` の `coach_instruction` に「以降この種の編集禁止」を明記。

### D-3. 棄却バッファの昇格

候補抽出は CLI がやる。**判断だけが人間の仕事**:

```bash
/path/to/skill-evolve/scripts/skill-evolve promote <対象skill名>
```

`promote` は全 run の rejection-buffer-run.yaml を横断して「類似編集案が 3 回以上却下されたパターン」と「structural テーマ」を列挙し、permanent buffer への追記スケルトンを出力する。人間はそれを読んで:

1. 本当に恒久ルール化してよいか判断(3 回却下でも偶然のことがある)
2. OK なら出力スケルトンを `assets/rejection-buffer-permanent.yaml` に貼って `coach_instruction` を仕上げる
3. 同ドメインの複数スキルに共通するパターンなら、`assets/` ではなく `.claude/skill-evolve/shared/<domain>.yaml` に書き、各 target の `config.yaml` の `shared_permanent_buffers` に登録する

> [!important] 昇格の最終判断は必ず人間
> 自動昇格ロジックを組み込むと判断ミスが恒久ルール化する。CLI は候補を出すだけ。

なお `coach_instruction` の単一情報源は permanent buffer であり、**coach_meta_prompt.md への転記は不要**(コーチ起動契約が毎回 buffer 全文を読む)。coach_meta_prompt.md を触るのは「ドメイン前提そのものが変わったとき」だけ。

### D-4. 次の運用サイクル

- **頭打ちまで回した** → 1〜3 ヶ月放置。test_cases に新ケースを追加してから再実行
- **採用編集ゼロで終了** → 構造設計に問題あり。手動チューニングに戻る
- **大幅改善** → 同じ対象スキルを別モデルで実行して転移性確認

複数対象を運用しているときの全体把握は:

```bash
/path/to/skill-evolve/scripts/skill-evolve status
```

target ごとの pilot 状態・run 数・最終実行日・permanent buffer / structural_defects 件数を一覧できる。「structural_defects が 3 件以上」の target が手動再編成の順番待ちリストになる。

---

## 手作業を減らす Tips

「人間がやるべき」と言っても、毎回ゼロから書くのは消耗する。**「人間が判断しやすい状態」まで自動で持っていく**のが王道。
(旧版にあった「Red flags 静的チェック」「共有バッファの symlink 配布」「メタプロンプト自動再生成」は、それぞれ `check` コマンド・`shared/` 機構・転記廃止により不要になった)

### Tip 1: test_cases を「過去ログ」から半自動生成

ゼロから test_cases を書こうとすると筆が止まる。代わりに既に手元にある資産を流用:

```bash
# 例: Slack の過去スレッドや git log のコミットメッセージから素材を抽出
# 対象スキルが「コードレビュー系」なら、過去の PR レビューコメントが宝の山

claude -p "以下の PR コメント群から、test_cases.md の case 雛形を 8 件生成して。
            各 case には prompt(対象ファイルパスを含む)と rubric を書く。
            rubric は実際にレビュアーが指摘した観点をベースに、[critical] を 1〜3 個含めること。
            <PR コメントを貼る>"
```

ポイント: **生成されたケースを「そのまま使わず、人間が 5 分眺めて 1〜2 個修正する」** のが最速。LLM が生成したものをゼロから書き直すより、80% できているものを直す方が遥かに速い。

### Tip 2: 「直感採点」を 2 軸スプレッドシート化

採点 vs 直感の突合は表で書くと面倒。代わりに **「OK っぽさ」を 1〜5 で先に書いて、後で μ_f と並べる**:

```markdown
| case | 第一印象 (1=明らかに失敗, 5=満点) | μ_f 採点 | 一致? |
|---|---|---|---|
| case-01 | 5 | ○ (0.95) | ✅ |
| case-02 | 2 | ○ (0.72) | ❌ ← μ_f が甘い |
```

第一印象を先に書いておくと、μ_f を見たあとの「後出しジャンケン」を防げる(これは自分の直感を歪める最大の罠)。

### Tip 3: 採点の "ブレ" を早期検出する自動チェック

同じ出力を 3 回採点させて、スコアがブレる項目を特定:

```bash
# pilot 段階で実施
for i in 1 2 3; do
  claude -p "feedback_spec に従って次の出力を採点して、JSON で結果を返して: <出力例>" \
    > pilot_scoring_$i.json
done

# diff を取って、ブレている rubric 項目を特定
jq -s '[.[].rubric_scores] | transpose | map({item: .[0].id, scores: map(.score)})' \
  pilot_scoring_*.json
```

ブレている rubric 項目は judgemental(主観的)なので、**判定基準を二者択一化** する。例えば「OK/部分的/×」の 3 段階を「○/×」に圧縮。

### Tip 4: 「並列実行 + 通知 + 別作業」で待ち時間を消す

本ループは 1〜2 時間かかる。これを観察し続けるのは時間の無駄:

```bash
# バックグラウンド起動 + 終了通知
claude -p "/skill-evolve target=<対象skill名>" > /tmp/skill-evolve-$$.log 2>&1 &
PID=$!

# 完了したら通知(macOS)
(wait $PID && osascript -e 'display notification "skill-evolve 完了" with title "Claude"') &

# 別作業に戻る
```

Claude Code から起動するなら `run_in_background: true` で同じことができる。**観察するな、通知を待て**。

### Tip 5: pilot を「過去の本ループログ」から複製

2 個目以降の対象スキルで pilot をゼロから書くのは消耗。**既に成功している pilot を雛形にコピーして diff 修正**:

```bash
# 既存 target の feedback_spec を雛形に
NEW=review-fooo
cp .claude/skill-evolve/targets/review-bar/assets/feedback_spec.md \
   .claude/skill-evolve/targets/$NEW/assets/feedback_spec.md

# 雛形 vs 新スキルの差分を AI に拾わせる
claude -p "次のスキル間の差分を踏まえて、feedback_spec.md を新スキル用に書き換えて。
            ただし [critical] の数と weight 構造は維持すること:
            旧: <.claude/skills/review-bar/SKILL.md>
            新: <.claude/skills/$NEW/SKILL.md>"
```

### Tip 6: ヘッドレス実行でナイトリー回す

頭打ち到達後の「3 ヶ月放置 → 再実行」を忘れがちなら cron で:

```bash
# 月次で全対象スキルに skill-evolve を回す
# crontab -e
0 3 1 * * cd /path/to/project && \
  for T in $(ls .claude/skill-evolve/targets/); do \
    claude -p "/skill-evolve target=$T で本ループを実行" \
      >> .claude/skill-evolve/monthly-$(date +\%Y-\%m).log 2>&1; \
  done
```

ただし **採用結果のレビュー(Phase D)は人間が朝イチで実施**。レビューなしの自動マージは厳禁。

### Tip 7: 「失敗例 vs 成功例」を 1 ファイルにまとめて素材化

複数回実行すると、changelog に「採用 / 却下 / ロールバック」が混在する。これを **クラスタリングして再利用素材化**:

```bash
claude -p "次の changelog.md と rejection-buffer-permanent.yaml を読んで、
            このスキルに固有の『効く編集の特徴』と『効かない編集の特徴』を
            それぞれ 3 パターンずつ抽出して。
            出力先: .claude/skill-evolve/targets/<name>/assets/patterns_summary.md" \
  < .claude/skill-evolve/targets/<name>/assets/changelog.md
```

これは次の対象スキルの初期メタプロンプト材料になる。**1 つのスキルでの学びを次に転用する** ための再資産化。

### 絶対に手作業を残すべきもの

- Tip 2(第一印象の事前記録) ← ここを LLM 化すると突合の意味が消える
- Phase D-3(permanent 昇格判定) ← ここの自動化が一番事故る

---

## 運用ノウハウ

### ノウハウ 1: test_cases は「過去の本物の失敗」を貯める

理想は「ユーザーから上がった実際の不具合報告」を 1 件 1 ケース化すること。合成データはどうしても rubric が甘くなりがちで、本番との乖離が出る。

### ノウハウ 2: edit_budget は安易に上げない

「もっと一気に直したい」と思っても、edit_budget=4 がアブレーションでの最適値。5 以上にするなら明確な根拠を pilot_report に記録。

### ノウハウ 3: permanent buffer は「効かないパターン辞典」として育てる

このバッファ自体が長期資産。3 ヶ月運用すると、対象ドメインに固有の「LLM が考えがちだが実際には効かない提案」が分類されてくる。これは別チーム / 別プロジェクトに移植する際の最初の入力になる。

### ノウハウ 4: モデル切替時は必ず再 pilot

sonnet → opus 等でモデルを切り替えると、同じスキルでも μ_f の挙動が微妙にズレる。Phase B を簡略版でいいので必ず通す。

### ノウハウ 5: 複数スキルへ展開するときは 1 つずつ

「20 個の対象スキル全てに一気に skill-evolve をかけたい」となりがちだが、まず 1 つで Phase B〜D を一通り通して感覚を掴む。permanent buffer のクラスタリング感覚は実際にやらないと身につかない。

---

## トラブルシューティング

### Q. minibatch ゲートで全提案が落ちる

**症状**: Step 4 で σ' ≤ σ が連発、Step 5 まで到達しない。

**典型原因と対処**:

| 原因 | 対処 |
|---|---|
| μ_f が変動的(同じ出力でも採点がブレる) | feedback_spec を見直し、判定基準を二者択一化 |
| ミニバッチサイズが小さすぎてノイズ支配 | `n_minibatches` を減らす(4→2)or train を増やす |
| コーチが train 過学習編集を出している | `assets/coach_meta_prompt.md` に「train 特定ケースを名指しした編集禁止」を追記 |

### Q. validation で baseline を下回り続ける

**症状**: Step 8 のロールバックが毎イテレーション発動。

**典型原因と対処**:

| 原因 | 対処 |
|---|---|
| validation ケースが train と質的に違う | データ分割を見直し、性質が近いペアにする |
| acceptance_margin が緩すぎてノイズ採用 | margin を 5→8 程度に上げる |
| スキル設計に構造的欠陥 | 本ループを止めて手動チューニングに戻る |

### Q. コーチが同じ提案を繰り返す

**症状**: 異なるイテレーションで同一 target / op の提案が再出現。

**典型原因と対処**:

- per-run buffer が run 開始時に新規作成されていない → Step 0b の run ディレクトリ作成が動いているか確認
- permanent buffer に昇格させていない → `promote` で候補を確認し、Phase D-3 の手動昇格を実施

### Q. 選手レポートの不明瞭点が増えていく

**症状**: イテレーションを重ねるごとに「指示が矛盾している」「どちらに従えばいいか不明」が増える。

**典型原因と対処**:

- 採用編集が **追加方向に偏っている**(肥大化バイアス) → coach_meta_prompt に「`add` と `delete` のバランスを取る」「冗長セクションは積極的に `delete`」を追記
- frontmatter description と body の乖離が広がっている → 本ループを止めて Step 0a を再実施

### Q. 全体的にコストが想定の 2〜3 倍になる

**典型原因と対処**:

- subagent のレポート構造が膨らんで context が肥大 → 「ツール戻り値要約」「推論メモ」を箇条書きに圧縮するよう subagent 起動契約を更新
- minibatch ゲートで通過案が多すぎる(篩い落としが効いていない) → σ' > σ の比較を「σ' >= σ + 1」程度に厳格化

---

## チェックリスト(印刷用)

### Phase A: セットアップ

- [ ] `scripts/skill-evolve install` を実施済み(マシンごとに 1 回)
- [ ] `scripts/skill-evolve init <対象skill名>` を実行した
- [ ] `.claude/skill-evolve/targets/<name>/` が生成されている

### Phase B: pilot

- [ ] test_cases を pilot_mode 相当の件数用意した(`[critical]` 1〜3 個含む)
- [ ] 境界ケースを 1 件以上含めた
- [ ] 人間直感との一致率が 90% 以上
- [ ] コーチ手動起動で編集案が妥当
- [ ] コスト試算が予算内
- [ ] feedback_spec.md / coach_meta_prompt.md / pilot_report.md を assets/ に確定

### Phase C: 本ループ

- [ ] `targets/<name>/config.yaml` を pilot 結果で調整した
- [ ] 実行中シグナル(不明瞭点 / tool_uses 偏り / ゲート通過率 / validation 推移)を観察
- [ ] 介入シグナルが出たら即停止

### Phase D: 結果解釈

- [ ] `scripts/skill-evolve check <name>` が警告ゼロ
- [ ] changelog.md を読んだ
- [ ] 採用編集が局所修正に留まっているか確認
- [ ] `scripts/skill-evolve promote <name>` の候補に昇格判定(人間判断)を実施
- [ ] 次サイクルの予定を立てた

---

## FAQ

### Q1. 対象スキルが対話型(プロンプトを段階的に投げる)の場合は?

選手 subagent の起動契約に「複数ターン会話」を含める形に拡張する。ただし pilot で再現性を確保するのが難しくなるため、可能なら「1 回の dispatch で完結する」形に対象スキル側を再設計する方が安全。

### Q2. test_cases に機密情報が含まれる場合は?

- `.gitignore` に `.claude/skill-evolve/targets/<name>/tests/` を追加(対象プロジェクト内に閉じる)
- もしくは fixtures をマスキング済みデータで作る
- `tests/` ディレクトリごと別の private リポジトリに切り出す運用も可

### Q3. 1 回の実行にどれくらい時間がかかる?

ざっくり、max_iterations=3 / n_minibatches=4 / train 8 ケース / validation 4 ケースで:

- 各 subagent 平均 30 秒〜2 分
- 1 イテレーション = 約 15〜40 分
- 全体 = 約 45 分〜2 時間

`run_in_background` で投げて別作業しながら待つのが現実的。

### Q4. 複数の対象スキルに対して並列実行できる?

技術的には可能だが、**推奨しない**。Phase D の人間判断(編集レビュー、昇格判定)が並列処理しきれない。1 つずつ Phase A→D を回す方が長期的には早い。

### Q5. permanent buffer が大きくなりすぎたら?

50 件を超えたあたりからコーチの context 消費が無視できなくなる。クラスタリングで代表案 1 件に統合する、もしくは「最後の評価から N 日以上経過していて再現していないパターンをアーカイブする」運用を入れる。

### Q6. 改善の頭打ちはどう判定する?

- 連続 2 イテレーションで採用ゼロ → Step 7 で自動停止
- これとは別に、月次で「baseline からの累積改善幅」をプロットして、傾きが寝てきたらインターバルを開ける(週次 → 月次 → 四半期)

### Q7. 別モデル(GPT, Gemini 等)で動かせる?

skill-evolve 本体は「subagent dispatch ができる + ファイル I/O ができる」エージェント環境であれば移植可能。ただし subagent 起動契約のプロンプト構造はモデル個性に依存するため、Phase B の pilot を必ず再実施する。

---

## 関連ドキュメント

- [README.md](./README.md) — 背景 / キーアイデア / 位置づけ
- [SKILL.md](./SKILL.md) — ワークフロー仕様の単一情報源
- [references/](./references/) — 起動契約 / データフォーマット / Red flags 全表
- [examples/pilot-template.md](./examples/pilot-template.md) — pilot 起動キットの汎用テンプレート
