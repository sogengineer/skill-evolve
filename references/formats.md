# データフォーマット正本

skill-evolve が読み書きする全ファイル・全データ構造のフォーマット定義。
起動契約(プロンプト)の正本は [contracts.md](./contracts.md)。

---

## config.yaml(プロジェクト共通デフォルト)

`.claude/skill-evolve/config.yaml`。`scripts/skill-evolve init` が初回に生成する。

```yaml
defaults:
  pilot_mode: minimal        # full | minimal
  max_iterations: 2          # full なら 3
  edit_budget: 4             # 学習率。アブレーションでの最適値
  acceptance_margin: 5       # validation 改善がこのポイント以上で採用
  n_minibatches: 2           # full なら 4
```

## config.yaml(target ごと)

`.claude/skill-evolve/targets/<name>/config.yaml`。共通デフォルトを上書きする。

```yaml
skill_path: .claude/skills/<name>/SKILL.md   # プロジェクトルート相対
pilot_mode: full
max_iterations: 3
n_minibatches: 4
# edit_budget / acceptance_margin は共通デフォルトを継承(書けば上書き)

shared_permanent_buffers: []   # .claude/skill-evolve/shared/ 配下のファイル名を列挙
# 例:
# shared_permanent_buffers:
#   - review-domain.yaml
```

---

## test_cases.md

`.claude/skill-evolve/targets/<name>/tests/test_cases.md`。

```markdown
# Test Cases for <target skill name>

## case-01 [train]
### prompt
<対象スキルを subagent に渡し、このプロンプトを実行させる。
 タスクの具体的な入力 + 期待される結果の概要。
 入力データが必要なら tests/fixtures/case-01/ のパスを明示>

### rubric
- [critical] <最低ライン要件>
- <通常要件>
- <通常要件>

## case-02 [validation]
...
```

- ケース数は `pilot_mode` に従う: `minimal` は **6 ケース**(train 4 / val 2)、
  `full` は **12 ケース**(train 8 / val 4)
- 各ケースの rubric に `[critical]` を最低 1 つ含めること。critical として扱う **要件の種類** は
  スキル全体で 1〜3 個に絞る(同じ critical 要件を複数ケースで再利用するのはよい。全部 critical はダメ)
- `n_minibatches=4` なら train を 4 分割するので train ≥ 8 が望ましい
- fixtures は `tests/fixtures/case-XX/` に 1 ケース 1 ディレクトリで置く

---

## 編集案(コーチの出力)

全フィールド必須。

```yaml
- op: add | delete | replace
  target: <既存スキル内のアンカー行 or セクション見出し>
  before: |    # op=delete, replace のみ
    <置換/削除対象の元テキスト>
  after: |     # op=add, replace のみ
    <追加/置換後のテキスト>
  theme_id: <リフレクタが付与した theme-XX>
  rationale: <この編集が Step 2 のどの不明瞭点/失敗をどう解決するか 1〜2 行>
  hits_failure: [<case-id>, ...]
  supporting_minibatches: [<minibatch-id>, ...]

  # 以下は本スキル必須の自己診断フィールド:

  rubric_mapping:                       # 軸名から推測した的外れ修正を防ぐ
    - rubric_item_id: <r1, r2, ...>
      judgement_text_quote: |
        <feedback_spec.md から該当判定文言を引用(文字列一致必須)>
      contribution: <この編集が判定文言を満たすメカニズム 1 行>

  waves_pattern: 保守 | 上振れ | ゼロ振れ    # 修正の波及パターン自己診断
  # 保守: 1 修正で複数軸狙ったが 1 軸しか動かないと予想
  # 上振れ: 構造的情報(コマンド+設定+期待出力 等)が複数軸に効くと予想
  # ゼロ振れ: 軸名から推測しただけで判定文言に届かない可能性

  delete_considered: |                  # add の場合は必須
    <対応する delete を検討した結果、なぜ delete を選ばなかったか 1 行>
    <delete 案の場合は「N/A」>

  bloat_check: |                        # 肥大化シグナルチェック
    <「念のため」「必ず X」「もし〜なら」等の表現に該当しないことの自己確認 1 行>
```

**`rubric_mapping` が空、または引用が `feedback_spec.md` の判定文言と文字列一致しない編集案は
提出禁止**。その編集は「軸名から推測しただけの届かない修正」である可能性が高い。

### op 別の rubric_mapping ルール

- `add` / `replace`: 「追加 / 置換テキストがどの判定文言を **満たすか**」を引用
- `delete`: 「削除対象が判定文言の充足を **妨げていた** 理由」を引用付きで明示
  (例: 削除対象が誤誘導するために、`r2` の判定文言「該当箇所が file:line で示されている」
  に反する出力を選手が出していた、等)

### waves_pattern ごとの扱い

- `保守` / `上振れ`: 通常通り提出
- **`ゼロ振れ` の自己診断は提出禁止**。判定文言に届かないと自分で診断した編集案は
  そもそも提出する意味がない(rationale の正しさと validation スコアは別物)。
  「念のため出しておく」は肥大化バイアスの典型シグナル。

---

## rejection-buffer-run.yaml(per-run)

`.claude/skill-evolve/targets/<name>/runs/<run-id>/rejection-buffer-run.yaml`。
run 開始時に空で作成し、Step 4 / Step 6 の却下ごとに追記する。

```yaml
iter: <N>
rejected:
  - op: add | delete | replace
    target: <アンカー>
    rationale: <コーチの言い分>
    supporting_minibatches: [<id>, ...]
    rejected_at: minibatch | validation
    scores:
      sigma: <X>
      sigma_prime: <Y>
      val_before: <A>
      val_after: <B>
      delta: <Z>
    failure_mode_hypothesis: <なぜ効かなかったかの推測 1〜2行>
```

---

## rejection-buffer-permanent.yaml(恒久)

`.claude/skill-evolve/targets/<name>/assets/rejection-buffer-permanent.yaml`(target 固有)
または `.claude/skill-evolve/shared/<domain>.yaml`(スキル横断)。**削除厳禁**。

**`coach_instruction` の単一情報源はこのファイル**。コーチ起動契約で毎回全文渡すため、
`coach_meta_prompt.md` への転記はしない(二重管理の禁止)。

```yaml
promoted_patterns:
  - id: perm-001
    promoted_at: <date>
    pattern_name: "<例: 全件強制読み>"
    representative_edit: |
      op: add
      target: <ワークフロー冒頭>
      after: <恒久的に効かないと判明したパターン>
    evidence_count: 3
    structural_reason: |
      <なぜ構造的にこのスキルでは効かないかの説明>
    coach_instruction: |
      コーチへの恒久指示: <禁止事項 + 代替方針>

structural_defects:                      # Step 9 即時昇格分岐で追記される
  - id: sd-001
    promoted_at: <date>
    theme_id: <リフレクタが付与した theme-XX>
    pattern_name: <theme の short description>
    affected_cases: [<case-id>, ...]
    structural_reason: |
      <なぜ局所修正(add/delete/replace)では対処できないかの説明>
    recommended_action: |
      手動チューニングで <スキル名> の <該当セクション> を構造再編成する。
      局所修正での自動改善は本テーマには適用しない。
    coach_instruction: |
      コーチへの恒久指示: theme_id <theme-XX> と同じ症状を扱う編集案は
      提案禁止(手動チューニング待ち)。
```

`structural_defects` が 3 件以上溜まったら本ループを継続するより、まず手動で構造再編成
する方が ROI が高い。

---

## structural_themes_for_promotion.yaml

`.claude/skill-evolve/targets/<name>/runs/<run-id>/iter-<N>/structural_themes_for_promotion.yaml`。
コーチが Step 3 で `structural` テーマを分離して記録し、Step 9 が読む。

```yaml
structural_themes:
  - theme_id: theme-XX
    description: <リフレクタの theme description>
    affected_cases: [<case-id>, ...]
    structural_reason: <リフレクタの structural_reason をそのまま>
    source_minibatches: [<minibatch-id>, ...]
```

---

## changelog.md

`.claude/skill-evolve/targets/<name>/assets/changelog.md`。全 run 累積(git 管理)。
Step 6 の採用ごとに追記する。

```markdown
## run 2026-07-04-1

### iter 1 — 採用
- op: replace / target: <アンカー> / theme: theme-02
- delta: +7 (val 78 → 85)
- rationale: <1 行>

### iter 2 — 採用ゼロ
- 試行 3 件、minibatch ゲート却下 2、validation 却下 1

### run サマリー
- baseline 比: train +9 / validation +7
- 採用 1 / 試行 5
```
