# インバウンド初期範囲一覧 (たたき台)

- 種別: Screen Requirements (初期範囲一覧)
- 状態: Draft (未レビュー・未合意)
- 対象サービス: `inbound` (暫定識別子 = owner-decisions.md 確認事項 #8)
- 根拠タスク: [未検証] Notion タスク ID 1927 (3Q KPI G3-1・当初期日 2026-11-13 → 2026-12-25 へ再設定。カラースキーム 1629・フォントフェイス 1630 は 2027-02-26、親「インバウンド定義」1628 は 2027-03-31)。Repository 内では確認できない
- 影響度: 未判定 (Web部責任者の判定待ち = governance/review-approval-rules.md §8)
- ファイル名・配置: ファイル名は暫定 (命名規則の正本は未整備)。配置は U-1 で決定済み (§3)

---

## Executive Summary

- 問題: インバウンドの初期範囲 (最小部品・代表画面部分・受入条件) を、1つの一覧で確定・合意したものがない
- 決定: 未決。本書は合意のたたき台であり、何も確定しない
- 推奨案: 最小部品 = Button (主ボタン)・Input・LanguageSwitcher の3種、代表画面部分 = 検索フォーム。LanguageSwitcher の扱いは A案・B案から選ぶ (§1)
- 次のアクション: 影響度判定 → 内容レビュー → 合意と記録。環境・手順の確認は G3-5 で扱い、本書の対象外とする

---

## 1. 範囲一覧

結論 [推奨]: 部品は3種、代表画面部分は1か所とする。完了条件の上限 (3種・1か所) に収める。

- [未検証] 完了条件の上限 (3種・1か所) は Notion タスク 1927 の記載による。Repository 内では確認できない。上限が異なる場合は、本表と A案・B案の適合判定を見直す

| 区分 | 対象 | 選定理由 [推奨] | 根拠 [事実] |
| --- | --- | --- | --- |
| 最小部品 1 | Button (`Button.primary`) | 予約・検索の主導線になる | components.md Button (予約導線 CTA) |
| 最小部品 2 | Input (`Input.default`) | 検索の条件入力に使う | components.md Input (F-02) |
| 最小部品 3 | LanguageSwitcher | インバウンドだけにある部品で、4言語対応の核になる | components.md LanguageSwitcher (N-03・IB-i1) |
| 代表画面部分 | 検索フォーム (SearchForm) | 4言語のラベル長の差を確認できる | components.md SearchForm (F-01) |

- [前提] 検索フォームは、条件入力 (Input) と CTA (`Button.primary` 想定) で構成されると仮定する
- [事実] components.md SearchForm の構成は「pickup 地点・日時の条件入力群 + CTA」で、CTA のバリアントは書かれていない。フィールド構成の実査は未確定事項である
- [未検証] 日時の入力が `Input.default` で足りるか (日付選択等の別部品を要するか) は確認していない。別部品を要する場合、部品 2 の選定理由と 2-2 の確認場面を見直す
- [事実] 検索フォームを置く画面は components.md・design.md に記載がない。本書は画面を特定しない

### LanguageSwitcher の扱い (合意時に選ぶ)

[事実] LanguageSwitcher は Header 内に置く想定である (components.md LanguageSwitcher・Header)。検索フォームの外にあるため、部品 3 の受入条件を代表画面部分で確認できない。

| 案 | 内容 | 完了条件への適合 | 確認できる範囲 |
| --- | --- | --- | --- |
| A案 | 代表画面部分を「Header + 検索フォーム」に広げる | 「1か所」の解釈を広げる必要がある | 部品 1〜3 を同じ画面部分で確認できる |
| B案 | 部品 3 を検索フォーム内の部品に差し替える | 「1か所」のまま適合する | インバウンド固有の 4言語切替は初期範囲から外れる |

## 2. 受入条件

結論 [推奨]: 対象ごとに「対象言語・必要状態・レビュー者」を定める。必要状態は、必要な状態の種類と、値が確定済みかどうかを分けて書く。値が未確定の状態は判定保留とし、Design System 側の確定を待つ。

### 2-1. 部品の状態

状態の語彙は components.md 共通事項の固定リスト (hover / active / focus / disabled / loading / error / success) を使う。

| 対象 | 対象言語 | 必要状態 [推奨] | 値の確定状況 [事実] | 未確定分の依存先 | レビュー者 |
| --- | --- | --- | --- | --- | --- |
| Button | en / cn / kr / th | hover・focus・disabled | disabled は確定 (不透明度 0.5)。hover は暫定 (opacity 変化)。focus は未取得 | follow-up #4。関連トークン `color.focus.ring` は A-02 未監査 (design.md) | 影響度判定後に 2-4 のとおり (§10) |
| Input | en / cn / kr / th | focus・error・disabled | disabled は確定。focus・error は暫定値 (🚧)。必須・検証の表現は未取得 | focus: `color.form.focusBg` (follow-up #2)・`color.focus.ring` の A-02 監査 (design.md)。error: `color.form.errorBg` (follow-up #2)・`color.state.error` の精査 (components.md Input)。必須・検証: follow-up #2 | 影響度判定後に 2-4 のとおり (§10) |
| LanguageSwitcher | en / cn / kr / th | focus | focus は `{color.focus.ring}` と定義済み。その値は A-02 未監査 (🚧) | `color.focus.ring` の A-02 監査 (design.md)。hover・disabled 以外の状態は follow-up #4 (components.md 共通事項) | 影響度判定後に 2-4 のとおり (§10) |

- [事実] disabled の規則 (不透明度 0.5・色は変えない) は、components.md のすべての操作要素に適用される (components.md 共通事項。判断の正本は owner-decisions.md §45)
- [観察] LanguageSwitcher の「現在の言語を選べない」表示は「選べない値」の表現に近い。「選べない値」の表現は決定されていない (components.md 共通事項)。このため必要状態に含めていない

### 2-2. 画面部分 (検索フォーム) の確認場面

| 確認場面 [推奨] | 対象言語 | 値の確定状況 [事実] | レビュー者 |
| --- | --- | --- | --- |
| 未入力・入力中・入力エラー | en / cn / kr / th | フィールド構成は未実査 | 影響度判定後に 2-4 のとおり (§10) |

### 2-3. 共通の受入条件 [推奨]

- 4言語すべてで、折返しと可変高によって表示が崩れない (IB-i4)。判定に使う文言 (言語ごとの最長ラベル)・幅・合否の基準は未定であり、合意時に定める。定めるまでこの条件は判定保留とする
- 意味を色だけで伝えない。押せない理由は文字を併記し (components.md 共通事項)、エラーも文字を併記する (components.md Input Do・A-02)
- 新しく選ぶ色の組み合わせは governance/contrast-rules.md に従って判定する。同規約は Draft (内容レビュー待ち) である
- 表示は代表 viewport (390 / 768 / 1280 / 1440px) で確認する (design.md §4)

### 2-4. レビュー者・合意者

| 役割 | 主体 | 根拠 |
| --- | --- | --- |
| 内容レビュー | 影響度判定の後に確定する。高 = Web部責任者・チーフデザイナー、低 = Web部レビュー担当者 | review-approval-rules.md §10 |
| 合意者 (タスク担当) | 大金 (Notion タスク 1927 の担当者) | 2026-12-08 本人の指定。Repository 内の記録は本書が初出 |

## 3. 前提と未決事項

結論 [前提]: 次の前提の上でたたき台を作った。いずれかが変われば一覧を見直す。

- [事実] Service Design (上位レイヤー) は Not started である。本書は上流の方針を参照せずに作っている
- [事実] brand primary `#9E2334` は実装値として bound 済で、ブランド正値としての承認は未了である (owner-decisions.md §2 確認事項 #1)
- [未検証] インバウンドのカラースキーム再定義は Notion タスク 1629 で進行中であり、実色値は未確定とされている。色に依存する受入条件は、実色値の確定まで判定できない

| # | 未決事項 | 判断主体 |
| --- | --- | --- |
| U-2 | 影響度 (高・低) とレビュー経路 (§8・§10) | Web部責任者 |
| U-3 | LanguageSwitcher の扱い (§1 A案・B案) | 合意者・レビュー者 |
| U-4 | 合意の記録先。owner-decisions.md の承認ログ (review-approval-rules.md §16 が正本と定めるもの) に記録するか | Web部責任者 |

- [事実] U-1 (Service Design が未着手のまま、Screen Requirements に本書を置いてよいか) は決定済み: 置いてよい (Web部責任者・2026-12-09。記録 = governance/owner-decisions.md §52)
- [事実] U-1 の決定を受け、本書を追加する PR で、リポジトリ直下の README.md (§8 構築状態)・services/inbound/README.md・services/inbound/screen-requirements/README.md の現況記述を更新した

## 4. 対象外

- 環境・手順の確認と更新 (G3-5 で扱う)
- 実色値・トークン値・Component 定義の変更、状態の値の確定 (Design System レイヤーの改定経路で扱う)
- 実装コード

## 5. 合意記録

| 項目 | 内容 |
| --- | --- |
| 合意日 | 未 |
| 合意者 | 未 |
| 影響度と判定者 | 未 |
| 内容レビュー者 | 未 |
| 記録先 | 未 (U-4) |
| 合意後も残る未決事項 | 未 |

---

## 変更履歴

| 日付 | 変更内容 | 変更者 |
| --- | --- | --- |
| 2026-12-08 | たたき台を作成 (未レビュー・未合意) | Claude |
| 2026-12-08 | 独立監査の指摘を反映。根拠のない記述 (「唯一の部品」・TOP・フォーム構成) を削除または前提へ移した。レビュー者を §10 に合わせた。未決事項 U-1〜U-4・A案/B案・合意記録欄を追加し、状態の語彙を固定リストに揃えた | Claude |
| 2026-12-09 | PR #222 コードレビューの指摘に対応。U-4 の節番号が review-approval-rules.md の §16 であることを明記した。CTA の出典を SearchForm の構成欄に改め、日時入力の部品を未検証として追記した。focus・error の依存先を design.md・components.md に合わせて書き分けた (Button・LanguageSwitcher・Input の focus に `color.focus.ring` の A-02 監査、Input に `color.form.focusBg` / `errorBg` の follow-up #2 と `color.state.error` の精査)。Notion 由来の情報に [未検証] を付けた。2-1・2-2 の表にレビュー者の列を追加し、§2 結論と一致させた。共通の受入条件に判定基準が未定であることを明記した。U-1 (配置) を Web部責任者の決定「置いてよい」で更新して未決事項の表から外し、README 3 件 (直下・inbound・screen-requirements) の現況記述を合わせて更新した。U-1 の判断を owner-decisions.md §52 に記録した | Claude |
