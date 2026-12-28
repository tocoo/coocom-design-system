# Component 仕様 — 国内宿泊予約 (travel)

- 種別: DS 成果物 (Component 仕様。R3-4)
- 状態: Draft (0.3.0-draft)
- 作成日: 2026-07-09
- Source of Truth: https://github.com/tocoo/coocom-design-system/blob/main/services/travel/design-system/components.md
- 参照トークン: `semantic.travel.json` のみ (primitive 直接参照は禁止 = 命名規則§1)

---

## 共通事項

- [事実] 状態の固定リスト: `hover / active / focus / disabled / loading / error / success` (命名規則§2)。追加は ADR 必須
- [事実] ボタン状態 (hover/active/focus) は宿泊で未取得 (follow-up #4 / TVL-0008)。**`disabled` は Task 009-79 で確定した** (下記)。全 Component の hover は「opacity 変化 (≈0.85)」を暫定参照とし `🚧 暫定` を付す。**`Button.secondary`・`Button.tertiary` の hover は対象外** — 専用の色を定めた (`Button` の「状態」・Task 009-88)。**リンクの hover も対象外** — リンクは `design.md` §2.2 が定める色変更 (`{color.text.linkHover}`) を用い、`opacity` を状態表現に使わない (確定値のため `🚧 暫定` を付さない)
- [事実] フォーカスは `outline` ベースで `{color.focus.ring}` を使用 (命名規則§8)
- [決定] **押せない状態 (`disabled`) は、要素全体の不透明度を `{disabled.opacity}` (0.5) にする** (Web部責任者判断 2026-09-19・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §45)。**色・面・枠のトークンは差し替えない** — 押せない状態専用の色を新設せず、既定状態の意匠をそのまま薄くする。カーソルは `not-allowed` とする。本規則は `Button` に限らず、本書のすべての操作要素の `disabled` に適用する
- [決定] **押せない理由は色・状態だけで伝えない。** 押せないことに理由がある場合 (未同意・未入力・在庫なし等) は、その理由を**文字で併記する** (`design.md` §2 / WCAG 2.2 AA)。不透明度の低下だけで理由を伝えたものとして扱わない
- [事実] 不透明度 0.5 を掛けると、主ボタン (面 `#2C50C8` + 白文字) の面は白地の上で `#96A8E4` 相当となり、白文字との実効コントラストは **2.33:1** (本 Repository で計算) である。[../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) の役割 1 (4.5:1)・役割 4 (3:1) のいずれの下限も下回る。WCAG 2.2 は**無効化された利用者インタフェース部品をコントラスト要件の対象外**とするため適合判定には影響しないが、**適合宣言は行わない** (同規約 §7)
- [決定] 本規則が対象とするのは**操作要素が押せない状態**である。カレンダーの過去日・満室セルのような「**選べない値**」の表現は本規則では決定しない (`color.text.placeholder` の位置づけ = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §37 N-4 と一体の論点として据え置く)
- [事実] 指で操作する要素の最小の高さは**単一の値では定めない**。**押した結果による 5 区分**に分け、区分ごとに `breakpoint.lg` (1024px) を境に 2 つの値を持つ。正は `design.md` §4.2 (Task 009-75)。**区分は Component の名前ではなく押した結果で決める** — 同じラジオでも、選んだ瞬間に確定して閉じる `OptionRow` は A、フォームの中で確定しない `StorePicker` は C である。本書の Component の割当は次のとおり

| 区分 | 1024px 未満 / 以上 | トークン | 該当する Component (本書) |
|---|---|---|---|
| **A 確定・遷移** | 48px / 40px | `{size.tapTarget.commit}` | `Button`・`SearchForm` の CTA・`Tabs`・`OptionRow`・`NavigationRow`・`Chip` (`use = applied` の解除)・`Header` のハンバーガー・`ErrorPage` の補助リンク |
| **B 開くだけ** | 48px / 32px | `{size.tapTarget.open}` | `Select`・`OverlayTrigger`・`StickyBar` の条件ボタン・`TableOfContents` の目次バー・`SummaryBar` |
| **C 戻せる切替** | 40px / 32px | `{size.tapTarget.toggle}` | `Checkbox` の行・`Chip` (`use = select`)・フォームの中のラジオの行・`QuantityStepper` の ± ボタン (本書の値 48px が下限を上回る) |
| **D 格子のセル** | 40px / 32px | `{size.tapTarget.cell}` | `DateRangeCalendar` / `AvailabilityCalendar` の日付セル (セル間に `{spacing.1}` 4px 以上の隙間) |
| **E 連続値の操作子** | 24px / 24px | `{size.tapTarget.thumb}` | `RangeSlider` のつまみ |

- [事実] **`Input` (テキスト入力欄) は上表の対象外**。押しても文字カーソルが入るだけで押し間違いによる損失が無く、高さは文字サイズと上下余白で決まる (`design.md` §4.2)
- [事実] 44px はどの区分でも用いない。44px 段 (`spacing` step 11) は追加していない
- [事実] **選択・適用・現在地といった状態を色だけで伝えない。** 形 (チェック印・点・下線・アイコン)・太さ・面のいずれかを併せ持つ。hover に用いる表現 (面 `{color.surface.subtle}`) を選択中の表現へ流用しない — 同じ表現を割り当てると両者が区別できなくなる (Task 009-69)
- [事実] テキスト色は `{color.text.strong}` / `{color.text.body}` / `{color.text.mutedStrong}` / `{color.text.muted}` の4段。判読性を必要とする補助情報 (補助価格・税/人数/泊数等の価格条件注記・割引前価格・購買判断や内容理解に必要な補足条件) は `{color.text.mutedStrong}` (#616161・白背景 ≈6.2:1) を使用する。`{color.text.muted}` (#9e9e9e・白背景 ≈2.7:1) は通常テキストに求められる 4.5:1 に達しないため、判読性を要する情報には用いない。適用規格・達成レベルの正式確定・適合判定・適合宣言は本書では行わない (design.md §2)
- [事実] 上記4段は**明色面 (`{color.surface.default}` / `subtle` / `muted`) 用**である。inverse 面 (`{color.surface.inverse}` #212121) 上のテキストは `{color.text.inverse}` (主要文字・≈16.10:1) と `{color.text.inverseMuted}` (補助情報・≈6.01:1) の2段を使用する。`{color.text.inverseMuted}` (#9e9e9e) を明色面へ使用しない (白背景 ≈2.7:1)。`{color.text.mutedStrong}` を inverse 面へ使用しない (#616161 は #212121 上 ≈2.60:1)
- [事実] 面 (背景) として色を使う場合の許可される文字色・文字サイズ条件は面ごとに異なる。組み合わせ一覧・campaign accent を面として使用できる条件 ((a) `24px` 以上 (ウェイトを問わない) または (b) `20px` 以上かつ bold)・(a) (b) を満たさない場合 ((i) `20px` 未満のすべて／(ii) `20px` 以上 `24px` 未満かつ通常ウェイト) の代替規則・ウェイトの境界 (bold = `700` 以上／通常ウェイト = `700` 未満)・scheme inverse 面 (main `#C8912C` / sub `#C8B12C`) の文字色は `design.md` §2.1 が正。**`{color.text.onAccent}` の存在を理由にコントラスト確認を省略しない**
- [事実] 背景文脈は**明示的な tone / variant として選択できる**ようにする。背景色を検知して自動反転する仕様・コンポーネント内部の固定色だけで複数背景へ対応する仕様は採らない。禁止: primitive の直接参照 / 利用側による任意 HEX 指定 / global token のローカル再束縛を正式仕様とすること
- [事実] 角丸の用途トークンは `{radius.action}` (pill・**押す要素**)・`{radius.card}` (カード外形)・`{radius.badge}` (非操作のバッジ/ラベル)・`{radius.overlay}` (オーバーレイ = Modal の form = sheet の上端2隅等・`design.md` §7.1)・`{radius.field}` (**値を受ける箱** = 入力・選択系 = 8px・`design.md` §5) の**5系統**。非操作の割引率ラベル・状態バッジへ `{radius.action}` を使用しない (操作要素との誤認防止)。**操作可能なバッジは badge ではなく action 系 Component として扱う**
- [事実] 割引率のコンテンツ表記規則 (`NN%OFF`・数字強調・桁・端数処理の未確定・上限/異常値・表示成立条件) は `design.md` §8.1 が正。Component 仕様では表記規則そのものを再定義しない
- [事実] 見出しは**文書レベル (h1〜h6) と Component の見出しで同一トークン群 `{font.heading.*}` を共用する**。割当 (**推奨値** = h1 2.5rem (1024px 以上)・2rem (1024px 未満) / h2 1.5rem / h3 1.25rem / h4〜h6 1rem (h2〜h6 は幅によらず 1 値)・ウェイト `{font.heading.weight}` 700・行間 `{font.heading.lineHeight}` 1.3。Task 009-87 で改定) は `design.md` §3.1 が正。推奨値と異なる段は、実寸が 4 の倍数である段であれば承認を要しない (§3.1)。文書レベルの見出しに `typography.size` の `sm` 14px・`lg` 18px を用いるには承認を要する (`sm` は下記 `label.*` の器トークンで用いる段であり本規則の対象外)。Component が文書レベルの既定から外れる値を必要とする場合は**当該 Component の項へ明示的に記載する** (暗黙の上書きを認めない)。明朝 `{font.display.family}` は Display/Hero/特集/詳細施設名で明示的に選択する書体であり見出しの既定ではない
- [事実] リンクは色 `{color.text.link}` (= 主色・TVL-0011) に加え、状態ごとの文字色 (hover = `{color.text.linkHover}` / active = `{color.text.linkActive}` / visited = 専用色を設けず `{color.text.link}` を維持 / focus = `{color.focus.ring}` の `outline`) を使用する。**文中リンクには下線を付し、hover で下線を外さない**。standalone なリンク (カード全体リンク・ナビゲーション項目・パンくず) への下線の既定は未判定であり、状態ごとの文字色は対象を限定せず適用される。**リンクの状態表現に `opacity` を用いない** — 上記の「全 Component の hover は opacity 変化 (≈0.85) を暫定参照」からリンクを除外している。正は `design.md` §2.2
- [事実] **未入力状態の案内文字** (`input` / `textarea` の `::placeholder`・Select の未選択値・その他の入力フィールドの未入力表示) の文字色は `{color.text.muted}` (#9E9E9E・白背景 **2.68:1**・**AA 未達を明示**) に統一する。**UI の種別で限定しない**。未入力であることを色だけで伝えず文言が担う。案内文字を必須項目・ラベル・エラーメッセージ・入力形式の説明の代替として用いない。正は `design.md` §2.3 (Task 009-71)
- [事実] variant 語彙は `primary / secondary / ghost / campaign / text` の5語で確定 (GOV-0002)。語彙外の新設は ADR 必須。**travel では `spot` (スポット用の塗りボタン) を加えた** (rental-car・inbound へは自動適用しない。ADR 正本は未作成のため、Web部責任者判断 2026-11-24 を根拠とする。正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §50・Task 009-86)。**`tertiary` (3 番目のボタン) も travel に限り加えた** (Web部責任者判断 2026-12-25・同 §53・Task 009-88)。**travel の Button は6語 (primary/secondary/tertiary/ghost/text/spot)**— campaign (accent 塗りボタン) は廃止 (TVL-0012)、accent を**面**として持つのはバッジ/割引ラベルに限る (Card badge)。**accent を文字色として明色面に置くことは禁じていない** ([design.md](design.md) §2.1 代替規則 3 の 2 通り = 役割 2 / 役割 3 に限る)
- [事実] 未着手 Component: Toast / Pagination (番号付き) / Badge (単体)。本仕様に含めない。**Stepper / Table / Accordion / Empty state は Task 009-81 で定義済みへ移した** (実装にあって定義の無かった部品 14 種を実装の値で定義・[../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §46。Pagination は前後送りだけを `Pager` として定義し、番号付きは未着手に残す)。**Select は Task 009-68・Tabs は Task 009-69 で定義済みへ移した**。Task 009-69 / 009-70 ではあわせて、実装に存在しながら未着手一覧に載っていなかった 10 件 (Checkbox / Radio・OptionRow・NavigationRow・Chip・OverlayTrigger・DateRangeCalendar・AvailabilityCalendar・RangeSlider・Skeleton・StickyBar) を新規に定義した。**Pagination / Badge (単体) / Stepper / Empty state は依頼元 (2026-08-03・依頼 D) の指摘で受理した** (Task 009-39・受理と分類のみ。仕様定義は別 Task)。Tabs / Select は従来から未着手として記載済み。各 Component の実体データ・実装実査の有無は Component ごとに異なる (Task 009-39 の時点では `Pagination` / `Stepper` / `Empty state` は全文検索 0 件・従来の未着手一覧にも不在だった / Badge は `Card.slot.badge` としてスロット規則が定義済みだが Card 外で使う単体 Component は未定義)
- [事実] **Badge (単体) Component の切り出し境界** (Task 009-39): 既に定義済みの `Card.slot.badge` (角丸 `{radius.badge}`・面と文字色の (a)(b) 分岐・割引ラベルの面色・Do / Don't = `design.md` §2.1 が正) と、単体 Component として追加で必要になる範囲 (Card 外での配置・サイズ段階・操作可能な場合の扱い) を分離する。**操作可能なバッジは badge ではなく action 系 Component として扱う**既存の境界 (共通事項) は再定義しない
- [事実] 依頼 D の新規 Component (Pagination / Badge (単体) / Stepper / Empty state) の**定義工程への着手は Web部責任者判断 2026-08-03 で可** (正本 = `governance/owner-decisions.md` §15)。ただし着手可は改訂着手の可否 (`governance/review-approval-rules.md` §9) であり、Component 仕様・variant 語彙 (GOV-0002)・状態固定リスト (命名規則§2) の新設ではない。依頼 D の新規 Component は Work Order 6 の 12 候補 (alignment 候補) とは別であり、同 Work Order 6 の「12 候補は現時点では開始できない」は不変

---

## Button

- ステータス: Draft
- 用途: 画面内の操作起点。予約導線の主 CTA・補助操作
- バリアント:
  - `Button.primary` — bg `{color.action.primary.bg}` (主色=ロイヤル) / 文字 `{color.action.primary.text}` / 角丸 `{radius.action}` (pill)
  - `Button.secondary` — 2 番目に押してほしい誘導 (例: 無料会員登録が `primary` のときの有料会員登録)。名称は GOV-0002 で正式確定。bg `{color.action.secondary.bg}` (白) / 枠 `{border.width.thick}` (2px) × `{color.action.secondary.border}` (主色 `#2C50C8`) / 文字 `{color.action.secondary.text}` (主色 `#2C50C8`・6.80:1)・太字 (700) / pill。正は [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §53 (Task 009-88)
  - `Button.tertiary` — 誘導ではない副の操作。「戻る」(前の画面へ戻る・別のページへ戻る。「トップページへ」のように「戻る」の語が無いものを含む)・条件の変更・同意書の表示など。その画面の主の操作は、「戻る」であっても `primary` を用いる。従前の `secondary` の見た目を一段下げたもの。bg `{color.action.tertiary.bg}` (白) / 枠 `{border.width.thin}` (1px) × `{color.action.tertiary.border}` (`#8E8E8E`) / 文字 `{color.action.tertiary.text}` (`#212121`・16.10:1)・通常の太さ (400) / pill。正は同 §53 (Task 009-88)
  - `Button.ghost` — 透明地 + `{color.text.strong}` 枠/文字。特集を見る等の低強調ナビ
  - `Button.text` — 透明地 + `{color.text.link}` (=主色・TVL-0011)。キャンセル・ログイン等の低強調テキスト操作
  - `Button.spot` — スポット用の塗りボタン。bg `{color.action.spot.bg}` (砂色 `#DCD3B2`) / 文字 `{color.action.spot.text}` (`#212121`・10.74:1) / pill。主色 (`primary`) より目立たせず、全体のトーンから外れることで目に留める入口に限る (下記 Do / Don't)。寸法 (高さ・角丸) は他のバリアントと同じ (Issue #217 の記載による)。文字サイズは `{typography.size.sm}` (ヘッダーの他のボタンと並ぶため・Owner 決定 2026-11-13・Issue #217 の記載による)。正は [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §50 (Task 009-86)
  - （campaign バリアントは廃止―TVL-0012。特集/セールの accent は Card のバッジ/割引ラベル等の「点」でのみ使用）
- サイズ: 最小の高さ `{size.tapTarget.commit}` (**区分 A 確定・遷移** = 48px / 1024px 以上 40px。押すと遷移・送信が走るため)
- 状態:
  - hover (`Button.secondary`): 面 `{color.action.secondary.hoverBg}` (`#E8EDFB`) / 枠 `{color.action.secondary.hoverBorder}` / 文字 `{color.action.secondary.hoverText}` (いずれも `#2340A6`・面上 7.62:1)。枠の太さと不透明度は変えない
  - hover (`Button.tertiary`): 面 `{color.action.tertiary.hoverBg}` (`#F5F5F5`) / 枠 `{color.action.tertiary.hoverBorder}` (`#212121`)。文字の色・枠の太さ・不透明度は変えない
  - hover (`secondary`・`tertiary` 以外): 🚧 暫定 opacity 変化 (navy 暗色未抽出)。`primary` は semantic に `{color.action.primary.hoverBg}` (`#2340A6`・bound) を持つが、本項へは未反映である (Task 009-88 では扱わない)。`Button.spot` も同じ暫定参照に従い、専用の hover 色を設けない (§50)。`Button.text` は文字色に `{color.text.link}` を用いるが、**その hover を `{color.text.linkHover}` と同一視しない** — `design.md` §2.2 はリンク要素の規則であり、ボタンの hover は共通事項の暫定参照に従う (hover 以外の状態一式は follow-up #4 で未取得)
  - disabled: 要素全体の不透明度を `{disabled.opacity}` (0.5) にする。面・文字・枠の色は変えない。カーソルは `not-allowed` (共通事項)。押せない理由は文字で併記する
  - active / loading: 🚧 未取得。focus は `{color.focus.ring}` outline を暫定適用
- Do / Don't:
  - Do: CTA の優先度は `primary` / `secondary` / `tertiary` / `ghost` / `text` の強弱階層で表現する。**ただし `tertiary` と `ghost` の間の順は未確定であり、この並びは両者の優劣を示さない** (下記の未確定事項)。**主 CTA の個数制約は設けない** (Web部責任者判断 2026-08-03・依頼 E-5。従来の「1 画面の主 CTA は `primary` 1 つに絞る」を撤回。正本 = `governance/owner-decisions.md` §16)。繰り返し要素 (検索結果カード等) 内で各項目が `primary` を持つことを妨げない
  - Don't: 「戻る」に `secondary` を用いない — `secondary` は誘導に限る。主の操作である「戻る」は `primary`、それ以外の「戻る」は `tertiary` を用いる (§53)
  - Do: 実装は Semantic のみ参照する
  - Do: `spot` は、全体のトーンから外れることで「邪魔をしないようにしつつ目に留める」スポット的な利用に限る。同じ画面に置く `spot` は 1 つの行き先への入口だけにする (同じ入口を置き場ごとに繰り返すことは妨げない・§50)
  - Don't: `spot` を CTA の強弱階層 (`primary` / `secondary` / `tertiary` / `ghost` / `text`) の代わりに使わない。行き先の異なる `spot` を同じ画面に並べない
  - Don't: 砂色 (`{color.action.spot.bg}`) を文字色・枠線に使わない (白地 1.50:1・[design.md](design.md) §2.1)
  - Don't: accent (`{color.accent.campaign}`) をボタン塗りに使わない (accent を**面**として持つのはバッジ/割引ラベル等に限る・TVL-0012)。**文字色としての使用の可否は [design.md](design.md) §2.1 代替規則 3 による** (役割 2 / 役割 3 に限り許可・AA 未達を明示)
  - Don't: `--primary:#007bff` (Bootstrap 残骸) を参照しない
- `secondary` の枠の色は、置く面によって変えない。面ごとの境界の値は次のとおり (本 Repository で WCAG 2.x 標準式により計算)
  - 白 `#FFFFFF` / `#F9F9F9` / `#F5F5F5` — 枠と背景の差が 6.80:1 / 6.46:1 / 6.24:1
  - 砂色 `#DCD3B2` — 枠と背景の差が 4.53:1
  - inverse 面 `#212121` — 枠と背景の差は 2.37:1 で 3:1 に届かないが、白い面と背景の差 (通常 16.10:1・hover 13.75:1) が境界を示す。この面では枠は境界を担わない
- `tertiary` の枠と背景の差は 白 3.28:1 / `#F9F9F9` 3.11:1 / `#F5F5F5` 3.01:1 / inverse 面 `#212121` 4.91:1 (hover は枠が面と同色になり、面の差 14.77:1 が境界を示す)。砂色 `#DCD3B2` では 2.18:1・主色の淡い面 `#E8EDFB` では 2.80:1 で 3:1 に届かないため、境界の示し方が決まるまでこの 2 面には置かない (同計算)
- [事実] 実装 (`tocoo/tocoo_travel` `origin/master` `91a5217f7`・`button_s_global.scss`) の `.ds-btn--secondary` は、枠が 1px × `{color.border.default}` (`#CCCCCC`・白面上 1.61:1)、文字が `#212121`・ウェイト 400 (共通の `.ds-btn` は 700)、hover が面だけ `{color.surface.subtle}` である。これは本節の `tertiary` のもとになった見た目である。本節の値への追随は実装 Repository 側の課題である
- 関連トークン: `color.action.*` / `{border.width.thick}` / `{border.width.thin}` / `radius.action` / `color.focus.ring` / `motion.transition.*` / `{disabled.opacity}`
- 未確定事項: `tertiary` と `ghost` の使い分けと強弱の順 (見た目は太字・枠 `#212121` の `ghost` のほうが強い) / `tertiary` を砂色・主色の淡い面に置く場合の境界の示し方 / 状態一式 (follow-up #4。`secondary`・`tertiary` の hover は §53 で確定)・サイズ段階 sm/md/lg の実測なし (暫定 md のみ)

## Input

- ステータス: Draft 🚧
- 用途: フォームの単一入力 (テキスト/日付/数値)
- バリアント: `Input.default` のみ (実体不足のため最小定義)
- 意匠: 面 `{color.surface.default}` + 枠線 `{border.width.thin}` × `{color.border.default}` + **角丸 `{radius.field}` (8px)**。pill (`{radius.action}`) は用いない (`design.md` §5・Task 009-76)
- サイズ: 高さ **48px**。これは**フォーム要素の見た目を揃えるための値であり、タップ領域の規則ではない** — `Input` は `design.md` §4.2 の 5 区分の対象外である (押しても文字カーソルが入るだけで押し間違いによる損失が無く、高さは文字サイズと上下余白で決まる)
- 構成: 入力値の文字色 `{color.text.body}` / 未入力時の案内文字の色 `{color.text.muted}` (#9E9E9E・白背景 2.68:1・**AA 未達を明示**。`design.md` §2.3 が正)
- 状態: error = 枠 `{color.state.error}` + 欄のエラー文 (`FormField` が正・Task 009-81) / focus = `{color.focus.ring}` outline 🚧 / **disabled = 不透明度 `{disabled.opacity}` (0.5)・色は変えない** (共通事項) / success 🚧 未取得
- Do / Don't:
  - Do: エラーはテキストメッセージ併記 (色のみで伝えない = WCAG 2.2 AA / R9)
  - Do: プレースホルダは入力の補助にとどめ、必須項目・ラベル・エラーメッセージ・入力形式の説明の代替にしない
  - Don't: 本 Component を pill (`{radius.action}`) にしない — pill は押す要素のシグネチャであり、文字カーソルが入るだけの箱に与えると押せる要素に見える (`design.md` §5)
  - Do: 欄の見出し・必須/任意の表記・欄のエラー文は `FormField` に従う (Task 009-81)
  - Don't: 未入力の案内文字へ `{color.text.mutedStrong}` (#616161) を使わない — 入力済みテキスト (#424242) との濃度差が小さく、未入力か入力済みかが読み取りにくくなる (`design.md` §2.3 の [根拠])
- 関連トークン: `{radius.field}` / `color.border.*` / `color.state.error` / `color.text.body` / `color.text.muted` / `color.focus.ring` / `{disabled.opacity}`
- 未確定事項: 検証の実体 (エラーを出す時機・success の表示) (follow-up #2)。見出し・必須/任意・欄のエラーの意匠は Task 009-81 で `FormField` に定義した

## Select

- ステータス: Draft
- 用途: **1 階層で選択肢が短い**一覧から 1 つ選ぶ入力 (子どもの年齢等)。**選ぶ操作の既定ではなく例外である** — 下記「選ぶ操作の既定」を参照
- バリアント: `Select.default` のみ
- 構成:
  - 器 — 最小の高さ `{size.tapTarget.open}` (**区分 B 開くだけ** = 48px / 1024px 以上 32px) / 枠線 `{border.width.thin}` × `{color.border.default}` / 面 `{color.surface.default}` / 角丸 `{radius.field}` (8px・`Input` と同一)
  - 余白 — 左右 `{select.paddingInline}` (12px)。右側は下記シェブロンの領域を加算する
  - 文字 — 書体 `{font.body.family}` / サイズ `{font.body.size}` (1rem・16px) / 選択済みの文字色 `{color.text.body}`
  - 未選択値 — `{color.text.muted}` (`#9E9E9E`・白背景 **2.68:1**・**AA 未達を明示**。`design.md` §2.3 が正。`input` / `textarea` の未入力と同一の扱いであり UI の種別で色を変えない)
  - シェブロン — ブラウザ標準の矢印を止め (`appearance: none`)、`{select.chevronSize}` の Font Awesome 6 グリフを右端に置く (`design.md` §6 のアイコン体系)
- 状態: focus = `{color.focus.ring}` outline / error = 枠 `{color.state.error}` + 欄のエラー文 (`FormField` が正・Task 009-81) / **disabled = 不透明度 `{disabled.opacity}` (0.5)・色は変えない** (共通事項) / success 🚧 未取得
- **選ぶ操作の既定** (Web部責任者判断 2026-09-16・Task 009-77・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §43):
  - **既定 = `OverlayTrigger` → `Modal` の `sheet` / `popover` (§7.1) → `OptionRow` / `NavigationRow` の行**。選択肢の一覧は DS が描く
  - **例外 = 本 Component (ネイティブの `<select>`)**。次を**すべて**満たす場合にのみ用いる — ①選択肢が 1 階層である ②件数が少ない ③選んだ値をその場に表示するだけで完結する ④選んだ後に他の入力と組み合わせない。実装で該当するのは子どもの年齢のみである
  - 件数のしきい値は定めない (未確定事項)。**判断に迷う場合は既定 (オーバーレイ) を採る**
  - [事実] 従前の本節は本 Component を既定とし、階層がある (地方 → 都道府県)・件数が多く絞り込みや検索を要する・選んだ後に他の入力と組み合わせる場合に `Modal` へ回す、という向きで書かれていた。実装と逆であったため Task 009-77 で既定と例外を入れ替えた
- Do / Don't:
  - Do: 角丸は `{radius.field}` (8px) を用いる。`Input` / `textarea` / `SearchForm` のフィールドと同一であり、**本 Component 限定の例外ではない** (`design.md` §5・Task 009-76)
  - Do: 未選択であることは選択肢の文言 (「選択してください」等) で伝える。色だけで伝えない
  - Do: 実装は Semantic のみ参照する
  - Don't: 上記 4 条件を満たさない選択に本 Component を用いない — 既定 (オーバーレイ) を採る
  - Don't: シェブロンを SVG 画像・データ URI で描かない (色の解決値が焼き込まれ、スキーム切替に追随しない)
  - Don't: 本 Component を pill (`{radius.action}`) にしない (ボタン・チップ型操作要素と見分けがつかなくなる)
  - Don't: 未選択であることを色だけで伝えない。文言 (「選択してください」等) を必ず併記する (`design.md` §2.3)
- 関連トークン: `{radius.field}` / `{size.tapTarget.open}` / `{select.paddingInline}` / `{select.chevronSize}` / `{color.border.default}` / `{border.width.thin}` / `{color.surface.default}` / `{color.text.body}` / `{color.text.muted}` / `{color.focus.ring}` / `{color.state.error}` / `{font.body.family}` / `{font.body.size}` / `{disabled.opacity}`
- [事実] 実装 (`tocoo/tocoo_travel` `origin/dev-ds` `142afb120`・2026-09-15) は 2 箇所に分かれ、角丸 (8px / 4px)・文字サイズ (14px / 16px)・シェブロン (自前 SVG / ブラウザ標準) が食い違っていた (`search_s_global.scss` L532・`ultra_market_s.scss` L1091。本 Repository で実測)。本節はこの割れを上記の値へ統一する。**実装側の是正の範囲・順序・期限は実装 Repository 側の課題**である
- [事実] 実装にはプルダウンを UI に用いず、値の運搬にのみ `<select>` を残してチップで選ばせている箇所がある (`inquiry_s.scss` L32・L401)。上記の使い分けに照らすとこれは Select ではなく選択用チップの範囲であり、本節の対象外とする
- [事実] 実装 (`tocoo/tocoo_travel` `origin/dev-ds` `eda3a549`) で DS 準拠の層に表れるネイティブの `<select>` は **4 箇所のみ**で、いずれも年齢である (`_search_module_tab_v2.ctp` L745 / L759・`MemberDetail/ultra_plan.ctp` L450 = `.ds-guest__age-select`、`ultra_tocoo_market.ctp` L408 = `.um-age__select`)。都道府県・エリア・空港・日付・人数はいずれも `.ds-ov__row` のボタンを並べたオーバーレイで選ばせている (`_search_module_tab_v2.ctp` L636-660・`_tour_search.ctp` L598-601)。本 Repository で実測
- [事実] 実装がネイティブを既定にしない理由は `_tour_search.ctp` L12 のコメントに書かれている — 「国内ツアーだけネイティブの `<select>` と Bootstrap 系の日付プラグインで組むと、同じ『検索する』操作の見えも操作感も画面ごとに割れる」。旧層の `_search_form.ejs` も `<select tabindex="-1">` を値の運搬だけに残し、UI は `.p-form-panel` の `<ul><li>` である
- 未確定事項: サイズ段階 (sm/md/lg) は実体がなく定義しない / 複数選択・検索付きの選択は対象外 (実体皆無) / Modal の表示形態へ切り替える件数のしきい値 / 検証の実体 (error を出す時機・success の表示) (follow-up #2)。error の意匠は `FormField` (Task 009-81)、disabled は共通事項 (Task 009-79) に定義した

## Checkbox / Radio

- ステータス: Draft
- 用途: 絞り込み条件・同意など、複数選択 (Checkbox) / 単一選択 (Radio) の入力
- バリアント: なし (`Checkbox` と `Radio` は同じ器を共有し、形状と選択時の表現のみ異なる)
- 構成:
  - ネイティブの `input` を**視覚的にのみ隠し** (フォーカスは受け取れる状態を保つ)、箱と印を自前で描く
  - 箱 — 一辺 `{control.size}` (16px) / 面 `{color.surface.default}` / 未選択の枠 `{control.borderWidth}` (2px) × `{color.border.strong}`
  - 角丸 — Checkbox = `{control.radius}` (4px) / Radio = 円
  - 選択時 — Checkbox = 面 `{color.brand.primary}` + 枠 `{color.brand.primary}` + `{color.text.inverse}` のチェック印 (`{control.glyphSize}` の FA6 グリフ) / Radio = 面は `{color.surface.default}` のまま中心に直径 `{control.dotSize}` (8px) の `{color.brand.primary}` の点
  - ラベル — 文字 `{color.text.body}` / 箱との間隔 `{control.gap}` (12px)
  - 行の高さ — **押した結果で区分が決まる** (`design.md` §4.2)。チェックボックス、およびフォームの中で押しても確定しないラジオは `{size.tapTarget.toggle}` (**区分 C 戻せる切替** = 40px / 1024px 以上 32px。箱 16px + 上下 `{row.paddingBlock}` 12px でちょうど埋まる)。オーバーレイの中で**選んだ瞬間に確定して閉じる**ラジオは `OptionRow` であり `{size.tapTarget.commit}` (**区分 A** = 48px / 1024px 以上 40px) を用いる
- 状態: focus = `{color.focus.ring}` の outline (`{control.borderWidth}`・オフセット 4px) / **disabled = 不透明度 `{disabled.opacity}` (0.5)・色は変えない** (共通事項) / error 🚧 未取得
- Do / Don't:
  - Do: `input` は `opacity: 0` 等で**視覚的にのみ隠す**。`display: none` / `visibility: hidden` を用いない (キーボードで操作できなくなる)
  - Do: 箱とラベルは同一の `label` 要素に収め、ラベル文字を押しても切り替わるようにする
  - Do: 選択状態を**色だけで伝えない** — Checkbox はチェック印、Radio は中心の点という形の差を併せ持つ
  - Don't: チェック印を SVG 画像・データ URI で描かない (アイコンは FA6 に統一 = `design.md` §6。色の解決値が焼き込まれスキーム切替に追随しない)
  - Don't: `{radius.badge}` を流用しない (同トークンは非操作のバッジ/ラベル専用で入力要素を対象外と定めている)
- 関連トークン: `{control.size}` / `{control.radius}` / `{control.borderWidth}` / `{control.glyphSize}` / `{control.dotSize}` / `{control.gap}` / `{size.tapTarget.toggle}` / `{size.tapTarget.commit}` / `{color.surface.default}` / `{color.border.strong}` / `{color.brand.primary}` / `{color.text.inverse}` / `{color.text.body}` / `{color.focus.ring}` / `{disabled.opacity}`
- [事実] 実装 (`tocoo/tocoo_travel` `origin/dev-ds`) は DS 準拠のファイルの中で 3 箇所に分かれ、絞り込みパネル (`filter_s_global.scss` L58-127) のみが上記の作り、お問い合わせ (`inquiry_s.scss` L707) とソリューション (`solution_s.scss` L510) はネイティブ部品を 24px で置くだけで**選択時の色もフォーカス枠も持たない** (本 Repository で実測)。本節は前者へ統一する (Web部責任者判断 2026-09-15・正本 = `governance/owner-decisions.md` §34 K-6)。実装側の是正の範囲・順序・期限は実装 Repository 側の課題である
- 未確定事項: error・不定 (indeterminate) 状態の実体 / サイズ段階 (実体皆無)

## OptionRow

- ステータス: Draft
- 用途: オーバーレイ (Modal の `sheet` / `drawer` / `popover`) の中に並ぶ、**選択肢から 1 つ選ぶ**行 (並び替えの選択等)
- バリアント: なし
- 構成:
  - 器 — 最小の高さ `{size.tapTarget.commit}` (**区分 A 確定・遷移** = 48px / 1024px 以上 40px。選んだ瞬間に確定してオーバーレイが閉じるため) / 上下 `{row.paddingBlock}` (12px)・左右 `{row.paddingInline}` (16px) / 面と枠は持たない (`transparent`)
  - 文字 — `{row.fontSize}` (14px) / `{color.text.strong}` / 行内の間隔 `{row.gap}` (12px)
  - 選択中 — 文字を `{font.heading.weight}` (700) にし、色を `{color.text.link}` にしたうえで、**行末にチェックのアイコン** (FA6) を置く
  - 区切り — 行を隙間なく並べる場合は `{border.width.thin}` × `{color.border.subtle}` の下線を用いる
- 状態: hover = 面 `{color.surface.subtle}` / focus = `{color.focus.ring}` outline / **disabled = 不透明度 `{disabled.opacity}` (0.5)・色は変えない** (共通事項)
- Do / Don't:
  - Do: 選択中であることを**色だけで伝えない** — 太さ・チェックアイコンを併せ持つ
  - Do: 選択したら確定し、オーバーレイを閉じる
  - Don't: 選択中の表現に面 (背景) を用いない — 面は hover に割り当てており、同じ面を使うと hover と選択中が見分けられなくなる
  - Don't: 階層をたどる行 (`NavigationRow`) と混在させない
- 関連トークン: `{size.tapTarget.commit}` / `{row.paddingBlock}` / `{row.paddingInline}` / `{row.gap}` / `{row.fontSize}` / `{color.text.strong}` / `{color.text.link}` / `{font.heading.weight}` / `{color.surface.subtle}` / `{color.border.subtle}` / `{border.width.thin}` / `{color.focus.ring}` / `{disabled.opacity}`
- [事実] 実装は 2 箇所 (`search_result_s.scss` L616-638 の並び替え・`chokuzen_s.scss` L1213-1237) にあり、**値は 1 つも違わない複写**である (本 Repository で実測)。左右余白のみ目的地の行 (12px) と食い違っていたため 16px へ統一した
- 未確定事項: 複数選択を伴う行の扱い (実体皆無)

## NavigationRow

- ステータス: Draft
- 用途: オーバーレイの中に並ぶ、**次の階層へ進む**行 (目的地 = 地方 → 都道府県 → エリア等)
- バリアント: なし
- 構成:
  - 器・文字 — `OptionRow` と同じ器 (`{size.tapTarget.commit}` = **区分 A 確定・遷移** / `{row.paddingBlock}` / `{row.paddingInline}` / `{row.gap}` / `{row.fontSize}` / `{color.text.strong}`) を用いる
  - 行末 — 次の階層があることを示す右向きシェブロン (FA6)。必要に応じてその手前に件数を `{row.countFontSize}` (12px) / `{color.text.body}` で置く
  - 現在たどっている経路 — 面 `{color.surface.subtle}` に加えて文字を `{font.heading.weight}` (700) にする
- 状態: hover = 面 `{color.surface.subtle}` / focus = `{color.focus.ring}` outline
- Do / Don't:
  - Do: 現在の経路は**面と太さの両方**で示す。面だけでは hover と同じ見た目になり区別できない (Web部責任者判断 2026-09-15・`governance/owner-decisions.md` §35)
  - Do: 押した結果が「選択の確定」ではなく「次の階層の表示」であることを、行末のシェブロンで示す
  - Don't: 選択の確定に用いない (確定は `OptionRow` の役割)
  - Don't: シェブロンに `{color.text.muted}` を用いない — 白面上 2.68:1 で非テキスト UI 要素に求められる 3:1 に達しない
- 関連トークン: `OptionRow` と同じ器トークン一式 / `{row.countFontSize}` / `{color.surface.subtle}` / `{font.heading.weight}` / `{color.text.body}` / `{color.text.mutedStrong}`
- [事実] 実装 (`search_s_global.scss` L336-364) は `:hover` と `.is-active` の双方へ `color.surface.subtle` を指定しており、**マウスを乗せている行と現在たどっている行が画面上で区別できない**状態にあった (本 Repository で実測)。本節は現在の経路に太さを加えることでこれを解消する。**新しい色は追加していない**
- [事実] 同実装のシェブロンは `color.text.muted` (`#9E9E9E`・白面 2.68:1) を用いている (`search_s_global.scss` L364)。本節は `{color.text.mutedStrong}` (`#616161`・白面 6.19:1) を正とする。実装側の是正は実装 Repository 側の課題である
- 未確定事項: 階層の深さの上限 / 戻る操作の表現 (ヘッダー側の責務との切り分け)

## Chip

- ステータス: Draft
- 用途: pill 形状の小さな操作要素。**選択させる** (種別の選択等) / **適用中の絞り込みを示し押すと解除する** の 2 用途
- **用途軸 (use)**: `select` (選択用) / `applied` (適用中の絞り込み) の 2 値。**variant 語彙 (GOV-0002) とは別軸**であり語彙への追加ではない (`PriceTag` の `tone`・`Modal` の `form` と同じ扱い)
- 構成 (共通): 角丸 `{chip.radius}` (pill) / 左右 `{chip.paddingInline}` (16px) / 文言とアイコンの間隔 `{chip.gap}` (8px)
- 構成 (use ごと):

| | `use = select` | `use = applied` |
|---|---|---|
| 面 | `{color.surface.default}` | `{color.scheme.main.tint}` |
| 枠 | `{chip.borderWidth}` (1px) × `{color.border.default}` | なし |
| 文字 | `{chip.fontSize.select}` (14px) / `{color.text.body}` | `{chip.fontSize.applied}` (12px) / `{color.text.strong}` |
| 上下余白 | `{chip.paddingBlock.select}` (8px) | `{chip.paddingBlock.applied}` (4px) |
| 選択中 | 枠 `{color.brand.primary}` + 面 `{color.scheme.main.tint}` + `{font.heading.weight}` (700) + `{color.text.strong}` | — (適用中であること自体が面で示される) |
| 押したとき | 選択が切り替わる (もう一度押せば戻る) | その絞り込みが解除され、一覧の再取得が走る (行末に解除のアイコン) |
| 最小の高さ | `{size.tapTarget.toggle}` (**区分 C 戻せる切替** = 40px / 1024px 以上 32px) | `{size.tapTarget.commit}` (**区分 A 確定・遷移** = 48px / 1024px 以上 40px) |

- 状態: focus = `{color.focus.ring}` outline / hover 🚧 暫定 (共通事項の opacity 変化) / **disabled = 不透明度 `{disabled.opacity}` (0.5)・色は変えない** (共通事項)
- Do / Don't:
  - Do: `use` は明示的に選択する。文脈から自動で切り替えない
  - Do: `use = select` の選択中は、枠・面・太さの 3 つで示す (色だけで伝えない)
  - Do: `use = applied` には解除のアイコンを置き、押すと何が起きるかを形で示す
  - Don't: 非操作のラベル・バッジに用いない — それらは `Card.slot.badge` / `{radius.badge}` の範囲であり、pill 形状は操作要素のシグネチャである
  - Don't: `use = applied` に枠線を足さない (面で足りており、解除操作の並びが過密になる)
- 関連トークン: `{size.tapTarget.toggle}` / `{size.tapTarget.commit}` / `{chip.radius}` / `{chip.paddingInline}` / `{chip.gap}` / `{chip.borderWidth}` / `{chip.paddingBlock.*}` / `{chip.fontSize.*}` / `{color.surface.default}` / `{color.scheme.main.tint}` / `{color.border.default}` / `{color.brand.primary}` / `{color.text.body}` / `{color.text.strong}` / `{color.text.mutedStrong}` / `{font.heading.weight}` / `{color.focus.ring}` / `{disabled.opacity}`
- [事実] 実装は `use = select` が 1 箇所 (`inquiry_s.scss` L426-444)、`use = applied` が 2 箇所 (`search_result_s.scss` L296-312・`chokuzen_s.scss` L373-390) にあり、後者 2 つは**値が 1 つも違わない複写**である (本 Repository で実測)。`use = applied` の最小の高さは実装では 44px であり、`design.md` §4.2 の**区分 A** (1024px 未満 48px / 以上 40px) に合わせて変更する
- 未確定事項: hover の実体 (follow-up #4) / 1 行に収まらない場合の折り返しと省略

## Tabs

- ステータス: Draft
- 用途: 同じ場所に複数の内容を切り替えて表示する (検索モジュールの検索種別等)
- バリアント: なし
- 構成:
  - タブ — 最小の高さ `{size.tapTarget.commit}` (**区分 A 確定・遷移** = 48px / 1024px 以上 40px。押すと経路が切り替わり再取得が走るため) / 上下 `{tab.paddingBlock}` (12px)・左右 `{tab.paddingInline}` (8px) / 面と枠は持たない
  - 文字 — `{tab.fontSize}` (14px) / `{font.heading.weight}` (700)
  - 非選択 — `{color.text.mutedStrong}` / 下線なし
  - 選択中 — `{color.text.link}` + 下 `{tab.indicatorWidth}` (2px) × `{color.brand.primary}` の線
- 状態: focus = `{color.focus.ring}` outline / hover 🚧 暫定 / **disabled = 不透明度 `{disabled.opacity}` (0.5)・色は変えない** (共通事項)
- Do / Don't:
  - Do: 選択中は**色と下線の両方**で示す (色だけで伝えない)
  - Do: 切り替えても同じ場所に表示する。別画面へ遷移する導線には用いない (それはナビゲーション項目の役割)
  - Don't: タブの本数を横スクロール前提で増やさない (実体が無く、省略・スクロールの規則を定めていない)
- 関連トークン: `{size.tapTarget.commit}` / `{tab.paddingBlock}` / `{tab.paddingInline}` / `{tab.fontSize}` / `{tab.indicatorWidth}` / `{font.heading.weight}` / `{color.text.mutedStrong}` / `{color.text.link}` / `{color.brand.primary}` / `{color.focus.ring}` / `{disabled.opacity}`
- [事実] Task 009-69 (2026-09-15) の実測では、実装は 1 箇所 (`search_s_global.scss` L52-69) のみで割れていなかった (本 Repository で実測)。非選択の文字色は同実装が `color.text.muted-strong` を用いており本節と一致する
- [事実] 2026-09-29 の再実測 (`origin/master` `6f87701ad`・Task 009-81) で、`role="tablist"` を持つ実装を**ほかに 2 箇所**確認した — 有効期限の選択 (`auth_s_global.scss` L1577-1605・`.ga-auth__expiry-tab`・最小の高さ 40px・下線 2px × `action.primary.bg`・選択中 `text.link` + 700) と、ウルトラトクー市の食事条件 (`ultra_plan_s.scss` L420-452・`.up-meal`・最小の高さ 48px・角丸 8px・枠 1px・選択中は主色の塗り + 白文字)。後者は下線ではなく塗りで選択中を示し、本節と見た目が異なる。本節の値は変えていない
- 未確定事項: a11y (`role="tablist"` / `aria-selected` / 矢印キー操作) は `alignment-blocking-facts-resolution-plan.md` §8K の下流課題 / 本数が多い場合の省略・スクロール / タブ内容 (pane) の切替の遷移

## OverlayTrigger

- ステータス: Draft
- 用途: 絞り込み・並び替え・検索条件のオーバーレイを開く起点。**現在の値を表示したまま押せる**ボタン
- バリアント: なし (`Button` の variant とは別の Component。枠線を持ち、アイコン + ラベル + 現在値 + 件数バッジを抱える形が異なる)
- 構成:
  - 器 — 最小の高さ `{size.tapTarget.open}` (**区分 B 開くだけ** = 48px / 1024px 以上 32px) / 角丸 `{trigger.radius}` (pill) / 上下 `{trigger.paddingBlock}` (8px)・左右 `{trigger.paddingInline}` (16px) / 面 `{color.surface.default}` / 枠 `{trigger.borderWidth}` (1px) × `{color.border.default}`
  - 中身 — アイコン (`{color.text.mutedStrong}`) + ラベル (`{color.text.mutedStrong}`) + 現在値 (`{trigger.fontSize}` 14px / `{font.heading.weight}` 700 / `{color.text.strong}`)。間隔は `{trigger.gap}` (8px)
  - 件数バッジ — 適用中の絞り込みの件数を示す。最小幅 `{trigger.badgeMinWidth}` (20px) / 面 `{color.brand.primary}` / 文字 `{color.text.inverse}`
  - 現在値が長い場合は末尾を省略する (`text-overflow`)。狭い幅では表示幅に上限を置く
- 状態: focus = `{color.focus.ring}` outline / hover 🚧 暫定 / **disabled = 不透明度 `{disabled.opacity}` (0.5)・色は変えない** (共通事項)
- Do / Don't:
  - Do: 押すと開くことを、開いた先 (`Modal` の `sheet` / `drawer` / `popover`) と対応づける
  - Do: 現在の値をボタン上に出す。何が適用されているかをボタンを押さずに読めるようにする
  - Don't: `Button` の variant (`primary` / `secondary` / `tertiary` / `ghost` / `text`) で代用しない — それらは現在値・件数バッジを抱える形を持たない
  - Don't: 件数を色だけで示さない (数字を表示する)
- 関連トークン: `{size.tapTarget.open}` / `{trigger.radius}` / `{trigger.paddingBlock}` / `{trigger.paddingInline}` / `{trigger.gap}` / `{trigger.borderWidth}` / `{trigger.fontSize}` / `{trigger.badgeMinWidth}` / `{color.surface.default}` / `{color.border.default}` / `{color.text.strong}` / `{color.text.mutedStrong}` / `{color.brand.primary}` / `{color.text.inverse}` / `{font.heading.weight}` / `{color.focus.ring}` / `{disabled.opacity}`
- [事実] 実装は 2 箇所 (`search_result_s.scss` L212-227・`chokuzen_s.scss` L304-323) にあり、**値は 1 つも違わない複写**である (本 Repository で実測)。最小の高さは実装では 44px (`calc(spacing.4 * 2.75)`) であり、`design.md` §4.2 の**区分 B** (1024px 未満 48px / 以上 32px) に合わせて変更する。追従帯の中の条件ボタン (`search_result_s.scss` L783) も同じ 44px を用いており同様に区分 B とする。絞り込み解除リンク (同 L314) は押すと条件が外れて再取得が走るため**区分 A** (48px / 40px) とする
- 未確定事項: hover の実体 (follow-up #4) / 起点が 3 つ以上並ぶ場合の優先順位

## DateRangeCalendar

- ステータス: Draft
- 用途: 宿泊日など**日付の範囲 (開始日〜終了日)** を選ぶカレンダー
- バリアント: なし
- 構成:
  - 器 — 内側余白 `{calendar.padding}` (16px)。1024px 未満は 1 か月、1024px 以上は 2 か月を `{calendar.monthGap}` (24px) の間隔で並べる
  - 月送り — 一辺 `{calendar.navSize}` (48px) の円形ボタン (枠 `{calendar.navBorderWidth}` × `{color.border.default}` / 文字色 `{color.text.link}`)。表示中の期間は `{font.heading.family}` / `{font.body.size}` / `{font.heading.weight}`
  - 曜日見出し — 高さ `{calendar.weekdayHeight}` (32px) / `{calendar.weekdayFontSize}` (12px) / `{color.text.mutedStrong}`。日曜は `{color.state.error}`、土曜は `{color.text.link}`
  - 日付セル — 最小の高さ `{size.tapTarget.cell}` (**区分 D 格子のセル** = 40px / 1024px 以上 32px) / セル間に `{spacing.1}` (4px) 以上の隙間 / `{calendar.dateFontSize}` (14px) / `{color.text.strong}` / 数字は等幅 (`tabular-nums`)
  - 範囲の表現 — 両端 = 面 `{color.brand.primary}` + `{color.text.inverse}` + `{font.heading.weight}` + 角丸 `{calendar.selectedRadius}` (16px) / 期間中 = 面 `{color.surface.subtle}`
- 状態: 選択不可 (過去日) 🚧 暫定 — `{color.text.mutedStrong}` + 不透明度 0.45。**DS に選択不可の文字色トークンが無い**ため暫定表現である (未確定事項) / focus = `{color.focus.ring}` outline
- Do / Don't:
  - Do: 曜日の色分け (日曜・土曜) は補助にとどめる。曜日は列の位置でも判別できる
  - Do: 範囲の両端と期間中を**面の濃さで区別**し、両端は太さも併せ持つ
  - Don't: 選択不可を不透明度だけで表現したまま確定しない (未確定事項として追跡する)
  - Don't: 空室・料金を載せない — それは `AvailabilityCalendar` の役割
- 関連トークン: `{calendar.padding}` / `{calendar.navSize}` / `{calendar.navBorderWidth}` / `{calendar.monthGap}` / `{calendar.weekdayHeight}` / `{calendar.weekdayFontSize}` / `{calendar.dateFontSize}` / `{calendar.selectedRadius}` / `{size.tapTarget.cell}` / `{color.brand.primary}` / `{color.text.inverse}` / `{color.surface.subtle}` / `{color.text.strong}` / `{color.text.mutedStrong}` / `{color.text.link}` / `{color.state.error}` / `{font.heading.family}` / `{font.heading.weight}` / `{color.focus.ring}`
- [事実] 実装は 1 箇所 (`search_s_global.scss` L382-461) のみで割れていない (本 Repository で実測)。同実装のコメントは「DS に disabled 用 text トークン無し。muted+opacity で暫定表現」と記しており、本節はこれを未確定事項として引き継ぐ
- 未確定事項: **選択不可 (過去日・満室) の文字色トークン** — 不透明度 0.45 を掛けた実効コントラストは本 Repository で検証しておらず、AA 適合を主張しない / 月送りの上限・下限 / 1 泊も選べない期間の表現

## AvailabilityCalendar

- ステータス: Draft
- 用途: 日付ごとの**空室状況と料金**を一覧するカレンダー (プラン空室カレンダー)
- バリアント: なし
- 構成:
  - セル — 最小の高さ **96px** (料金と在庫を積むため。`design.md` §4.2 の**区分 D 格子のセル** の下限 `{size.tapTarget.cell}` 40px を上回る) / 角丸 `{availability.cellRadius}` (8px) / 上下 `{availability.cellPaddingBlock}` (8px)・左右は 640px 以上で `{availability.cellPaddingInline}` (4px)、640px 未満は実装が 2px を用いる (段が無く未確定事項) / 枠線は用いず**面で状態を分ける**
  - 面 — 空室あり・残りわずか = `{color.scheme.main.tint}` / 問い合わせ = `{color.surface.muted}` / 空室なし = `{color.surface.subtle}`
  - 選択中の日 — 面は変えず、内側に `{availability.selectedBorderWidth}` (2px) × `{color.brand.primary}` の枠を重ねる
  - 文字 — 日付は `{font.price.family}`、料金・在庫は 10px (`{typography.size.xs}` から 2px 小さい派生値)。残りわずかは `{color.label.stock}`、問い合わせは `{color.text.mutedStrong}`、空室なしは `{color.text.placeholder}`
- 状態: 空室なしは押せない (`cursor: default`) / focus = `{color.focus.ring}` outline 🚧
- Do / Don't:
  - Do: 空室状況は**面と文言の両方**で示す。面の色だけで在庫状態を伝えない
  - Do: 選択中の日は枠で示す。面を変えると在庫状態の表示と衝突する
  - Don't: 日付の範囲選択に用いない — それは `DateRangeCalendar` の役割
- 関連トークン: `{availability.cellRadius}` / `{availability.cellPaddingBlock}` / `{availability.cellPaddingInline}` / `{availability.selectedBorderWidth}` / `{color.scheme.main.tint}` / `{color.surface.muted}` / `{color.surface.subtle}` / `{color.brand.primary}` / `{font.price.family}` / `{color.label.stock}` / `{color.text.mutedStrong}` / `{color.text.placeholder}`
- [事実] Task 009-70 (2026-09-15) の実測では、実装は 1 箇所 (`ultra_plan_calendar_s.scss` L100-183) のみで割れていなかった (下の行の再実測で 2 箇所目を確認した)
- [事実] 2026-09-29 の再実測 (`tocoo/tocoo_travel` `origin/master` `6f87701ad`・Task 009-80) で、**2 箇所目**を確認した — 施設詳細の料金カレンダー (`plan_calendar_s.scss` L86-115・`.pc__cell`)。同実装はセルの最小高さ 68px (`calc(spacing.16 + spacing.1)`)・角丸 `radius.sm` (4px)・選択中を面 `{color.scheme.main.tint}` + 内側 2px の主色枠・満室と期間外を `color.text.placeholder` で示し、本節 (最小高さ 96px・角丸 `{availability.cellRadius}` 8px・選択中は面を変えず枠のみ) と食い違う。本節の値は変えていない
- [事実] セルの最小の高さ 96px は実装では `calc(spacing.16 + spacing.8)` (64px + 32px) で組まれている。`spacing` に 96px の段が無いため**単一のトークンでは表せない**。本節は実装値をそのまま正とし、**新しい段は追加しない** (トークン化の要否は未確定事項)
- [事実] 料金・在庫の 10px は `calc(typography.size.xs - 0.125rem)` で組まれており、`typography.size` の 9 段に存在しない値である。**本書はこれを正としない** — 段の新設の要否を未確定事項として起票する
- 未確定事項: セル高 96px のトークン化 / **料金・在庫の 10px** (スケール外の値・段の新設の要否) / 横スクロール時の月またぎ / focus の実体

## RangeSlider

- ステータス: Draft
- 用途: 価格など**数値の範囲**を 2 つのつまみで絞り込む
- バリアント: なし
- 構成:
  - 軌道 — 高さ `{rangeSlider.trackHeight}` (4px) / 角丸 `{rangeSlider.trackRadius}` (pill) / 面 `{color.surface.muted}`
  - 選択範囲 — 面 `{color.brand.primary}`
  - つまみ — 直径 `{rangeSlider.thumbSize}` (16px) / 円 / 面 `{color.surface.default}` / 内側に `{rangeSlider.thumbBorderWidth}` (2px) × `{color.brand.primary}` の枠 + `{shadow.md}` 🚧
  - 当たり判定 — つまみを掴める領域の高さ `{rangeSlider.hitHeight}` (24px)
  - 現在値 — 軌道の下に下限・上限を両端揃えで表示する
- 状態: focus = `{color.focus.ring}` outline / **disabled = 不透明度 `{disabled.opacity}` (0.5)・色は変えない** (共通事項)
- Do / Don't:
  - Do: 現在の下限・上限を**数値で併記**する。つまみの位置だけで値を伝えない
  - Do: ネイティブの `input[type="range"]` を土台に用い、キーボードで操作できる状態を保つ
  - Don't: `{size.tapTarget.commit}` / `{size.tapTarget.open}` (48px) を軌道上のつまみへ適用しない — これらは独立した操作要素の最小の高さであり、つまみは**区分 E 連続値の操作子** (`{size.tapTarget.thumb}` = 24px・幅による差を設けない) で扱う
- 関連トークン: `{rangeSlider.trackHeight}` / `{rangeSlider.trackRadius}` / `{rangeSlider.thumbSize}` / `{rangeSlider.thumbBorderWidth}` / `{rangeSlider.hitHeight}` / `{color.surface.muted}` / `{color.surface.default}` / `{color.brand.primary}` / `{shadow.md}` 🚧 / `{color.focus.ring}` / `{disabled.opacity}`
- [事実] 実装は 1 箇所 (`search_result_s.scss` L645-700) のみで割れていない (本 Repository で実測)
- 未確定事項: 影 `{shadow.md}` は placeholder (follow-up #13) / 下限と上限が交差したときの挙動 / 刻み幅

## Skeleton

- ステータス: Draft
- 用途: 読み込み中に、**これから出る内容の場所**を面で示す骨組み
- バリアント: なし
- 構成:
  - 器 — 置き換える対象と同じ外形を用いる。カードを置き換える場合は角丸 `{radius.card}` 🚧
  - 面 — `{color.surface.muted}`
  - 線 — 角丸 `{skeleton.radius}` (4px)。高さは `{skeleton.lineHeight.sm}` (16px・本文相当) / `.md` (24px・見出し相当) / `.lg` (32px・価格相当) / `.xl` (40px・ボタン相当) の 4 段
  - 余白 — 内側 `{skeleton.padding}` (16px) / 線どうしの間隔 `{skeleton.gap}` (12px)
- 状態: なし (読み込み完了で実内容に置き換わる)
- Do / Don't:
  - Do: 置き換える対象と**同じ外形・同じ配置**にする。差があると読み込み完了時に内容が飛ぶ。**例外: ページ遷移中 (`LoadingState` の `navigation`) は、行き先の形が遷移元で分からないため、次の遷移中の汎用形を用いる** — 写真 (幅 96px・縦横 4:3・角丸 `{skeleton.radius}`・面 `{color.surface.muted}`) と線 3 本 (見出し相当 `{skeleton.lineHeight.md}` 幅 7 割 / 本文相当 `{skeleton.lineHeight.sm}` 幅 4.5 割・6 割) を横に並べたカード (内側 `{skeleton.padding}`・線の間隔 `{skeleton.gap}`・枠 `{skeleton.cardBorderWidth}` × `{color.border.subtle}`・角丸 `{radius.card}` 🚧・面 `{color.surface.default}`) を 3 つ縦に積む (カード間 `{skeleton.gap}`・器の上下 `{skeleton.containerPaddingBlock}`)。どのページでも同じ形で、ページごとに作り分けない。写真と線の列の間隔は `{skeleton.gap}`、器の左右は中央寄せの器 (`design.md` §4.1) に従う。**この例外は、用途「これから出る内容の場所を面で示す」・構成「器 — 置き換える対象と同じ外形を用いる」・Don't「実際には出ない要素の骨組みを置かない」にも同じく及ぶ** (汎用形は行き先の内容の場所を示さず、行き先に無い要素の骨組みを含みうる)
  - Do: 読み込み中であることを支援技術へ伝える手段 (`aria-busy` 等) を併せて用いる
  - Don't: 点滅・明滅で読み込み中を表現しない (`prefers-reduced-motion` への配慮が別途必要になる)
  - Don't: 実際には出ない要素の骨組みを置かない
- 関連トークン: `{skeleton.radius}` / `{skeleton.padding}` / `{skeleton.gap}` / `{skeleton.lineHeight.sm}` / `.md` / `.lg` / `.xl` / `{color.surface.muted}` / `{radius.card}` 🚧 / (遷移中の汎用形) `{skeleton.containerPaddingBlock}` / `{skeleton.cardBorderWidth}` / `{color.surface.default}` / `{color.border.subtle}`
- [事実] Task 009-70 (2026-09-15) の実測では、実装は 1 箇所 (`ultra_market_s.scss` L806-860) のみで割れていなかった (下の行の再実測で 2 箇所目を確認した)。ただし同実装はカード外形に `radius.lg` (16px) を用いており、**カード外形の用途トークン `{radius.card}` (暫定 md = 8px) と食い違う**。本節は `{radius.card}` を正とする — 骨組みは置き換える対象と同じ外形であるべきであり、対象であるカードの角丸は `{radius.card}` が定めるためである。**`{radius.card}` 自体が `placeholder` (実px 未取得) である点は本 Task で解消しない**
- [事実] 2026-09-29 の再実測 (`tocoo/tocoo_travel` `origin/master` `6f87701ad`・Task 009-80) で、**2 箇所目**を確認した — 検索結果の読み込み中 (`search_result_s.scss` L418-489・`.sr-sk`)。同実装は外形の角丸 `radius.lg` (16px)・内側 16px・線の角丸 `radius.sm` (4px)・線の高さ 20px / 12px / 44px・線どうしの間隔 12px で、**明滅のアニメーション** (`sr-sk-pulse` 1400ms・不透明度 0.5 ⇄ 1。`prefers-reduced-motion: reduce` では止める) を持つ。線の高さ (20px / 12px / 44px) と明滅は本節 (16 / 24 / 32 / 40px の 4 段・Don't「点滅・明滅で表現しない」) と食い違う。本節の値は変えていない。1 箇所目の行番号は同日時点で `ultra_market_s.scss` L892- へ移っている
- [事実] 遷移中の汎用形は実装 `tocoo/tocoo_travel` `origin/master` `7dfc1a867` の `webroot/member/scss/loading_s_global.scss` (`.ds-loading__*`・2026-10-20) による (Task 009-84・Web部責任者判断 2026-11-11・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §48 X-4)。実装のカード外形の角丸は `radius.md` (8px) 直参照で、`{radius.card}` (暫定 md = 8px) と値は同じ。写真の幅 96px は spacing に段が無く (段は追加しない)、`LoadingState` `blocking` の印の器 96px と同じくトークン化していない。器の上下余白と枠の太さは判断レビューの指摘を受けて `{skeleton.containerPaddingBlock}` / `{skeleton.cardBorderWidth}` とした (§48 X-8 ④)
- 未確定事項: `{radius.card}` の実px (follow-up・`design.md` §5) / 骨組みを出す件数 (遷移中の汎用形は 3 で確定)・最小表示時間 / 読み込み中の支援技術への伝え方

## StickyBar

- ステータス: Draft
- 用途: 一覧をスクロールした際に画面上端へ貼り付き、**現在の検索条件と主要な操作**を出し続ける帯
- バリアント: なし
- 構成:
  - 器 — 上下 `{stickyBar.paddingBlock}` (4px) / 左右 `{stickyBar.paddingInline}` (16px) / 要素の間隔 `{stickyBar.gap}` (12px) / 面 `{color.surface.default}` / `{shadow.sm}` 🚧
  - z 軸 — `{elevation.sticky}`
  - 上端の位置 — サイト共通の固定告知の下に置く (実測値を実装が渡す)
  - 中身 — 条件ボタン (最小の高さ `{size.tapTarget.open}` = **区分 B 開くだけ** / 角丸 `{trigger.radius}` / 面 `{color.surface.subtle}`) に、主となる条件を `{stickyBar.mainFontSize}` (14px) / `{font.heading.weight}` / `{color.text.strong}` で、補助を `{stickyBar.subFontSize}` (12px) / `{color.text.mutedStrong}` で 2 行に積む。結果ヘッダーが画面外へ出たら絞り込みと並び替えの起点もこの帯へ合流させる
- 状態: 表示 / 非表示 (スクロール位置による)。focus = `{color.focus.ring}` outline
- Do / Don't:
  - Do: 画面の占有を 1 本に抑える。帯を複数積まない
  - Do: 帯の中の操作要素も、それぞれの区分の最小の高さ (共通事項の表) を満たす
  - Don't: 帯に入れる情報を増やして高さを可変にしない (内容が跳ねる)
- 関連トークン: `{stickyBar.paddingBlock}` / `{stickyBar.paddingInline}` / `{stickyBar.gap}` / `{stickyBar.mainFontSize}` / `{stickyBar.subFontSize}` / `{size.tapTarget.open}` / `{elevation.sticky}` / `{color.surface.default}` / `{color.surface.subtle}` / `{shadow.sm}` 🚧 / `{trigger.radius}` / `{color.text.strong}` / `{color.text.mutedStrong}` / `{font.heading.weight}` / `{color.focus.ring}`
- [事実] 実装は 2 箇所 (`search_result_s.scss` L761-826・`chokuzen_s.scss` L1245 以降) にあり、**値は 1 つも違わない複写**である (本 Repository で実測)
- 未確定事項: 影 `{shadow.sm}` は placeholder (follow-up #13) / 出現・退出の遷移 (`{motion.transition.*}` 🚧) / 固定告知との重なりの規則

## SearchForm

- ステータス: Draft
- 用途: 宿泊検索の起点フォーム (`_search_form.ejs` を正とする)
- バリアント: `SearchForm.default` (TOP/一覧共用)
- 構成: Input 群 + 主 CTA (`Button.primary`)。フィールド構成の確定は実装実査が必要 🚧
- 意匠: **フィールドと、フォーム内の選択トリガー (目的地・日程・人数等) の角丸は `{radius.field}` (8px)** — `Input` / `Select` と同一である (`design.md` §5・Task 009-76)。主 CTA のみ `{radius.action}` (pill)
- Do / Don't:
  - Do: 検索実行 CTA は `Button.primary` を使用
  - Don't: フィールド・選択トリガーを pill (`{radius.action}`) にしない — pill は押す要素のシグネチャであり、CTA と見分けがつかなくなる
  - Don't: フォーム構造を新規に再発明しない
- 未確定事項: フィールド構成・レイアウト実測 (要実査)

## Card (ResultCard)

- ステータス: Draft
- 用途: 検索結果の宿泊施設カード (8スロット構造)
- スロット (責務名 = 命名規則§2。8スロットへの対応付けは実査で確定 🚧):
  `Card.slot.media` / `title` / `meta` / `rating` / `price` / `badge` / `description` / `actions`
- バリアント: `Card.search` (検索結果) / `Card.plan` ❓ (実体は要実査)
- Do / Don't:
  - Do: 評価は `Card.slot.rating` に ReviewStars を配置 (宿泊固有)
  - Do: 価格は `Card.slot.price` に PriceTag を配置
  - Do: バッジは `Card.slot.badge` に集約
  - Don't: スロットを位置名 (top-left 等) で命名しない
- `Card.slot.media` の**画像なし**の表示 (Task 009-81): 画像が無い・読み込めない場合は、面 `{color.surface.muted}` の上に「画像なし」の図 (`img_noimage.svg`) を縦横比を保って収め (`object-fit: contain`)、周りに 16px の余白を取る。代替テキストは空 (`alt=""`) とする — 施設名は `Card.slot.title` が担うため。[事実] 実装 `chokuzen_s.scss` L513-516 (今日割・明日割・2026-09-01) の値による。検索結果のカード (`hotel_list_s_global.scss` L549-552・余白 32px・2026-08-21) とウルトラトクー市のカード (`ultra_market_s.scss` `.um-card__noimg`・2026-08-27) は最終更新が前であり採っていない ([../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §46)
- `Card.slot.badge` (割引率ラベル・状態バッジ・カテゴリラベル等の非操作ラベル) の規則:
  - 角丸: `{label.radius}` (= `{radius.badge}` = 4px・確定 bound・Owner 2026-08-07)。`{radius.action}` (pill) を使用しない — 操作要素との誤認防止
  - 器 (寸法・共通・2 サイズ。ラベル・タグ定義シート 器・器トークン `label.*` が正):
    - 高さ `{label.height.sm}` (20px) / `{label.height.md}` (24px)、左右余白 `{label.paddingInline.sm}` (8px) / `{label.paddingInline.md}` (12px)、行高 `{label.lineHeight}` (1・上下中央・上下余白は指定しない)
    - 文字サイズ `{label.fontSize.sm}` (12px) / `{label.fontSize.md}` (14px)。ウェイトは面のあるラベル `{label.weight.emphasis}` (700) / 中立タグ (D) `{label.weight.neutral}` (400)
    - **A 割引率の数字強調**: 数字は `{label.numberSize.sm}` (14px) / `{label.numberSize.md}` (16px) = `%OFF` (文字サイズ) より 1 段上 (`design.md` §8.1「数字の強調」が正)
  - ラベル種別と用途色 (面色の成立条件は上記分岐・`design.md` §2.1 / §8.2 / §8.3 が正):
    - **A 割引率** = `{color.label.discount}` (逆色面 #C8912C + 白文字・A 割引率ラベルに限る白文字の例外)
    - **B 会員種別** = `{color.membership.paid}` (有料・accent 淡色面 + 濃色文字・🚧 仮色) / `{color.membership.free}` (無料・主色 tint + ink・既定では非表示 = 誘導の印)
    - **D 施設属性** = `{color.tag.neutral}` (中立面 #F5F5F5 + `{color.text.body}`・400・色を持たせず区分は順序で読ませる)
    - **E1 残室僅少** = `{color.label.stock}` (= `{color.state.error}` の文字・面なし・価格直上・白背景のみ・写真上に出さない)
    - **C カテゴリ・特集** = `{color.label.category}` (企画名・タイムセール等、商品の所属を示す非操作ラベル)。面 `{color.label.category.surface}` (白 #FFFFFF) + 文字 `{color.label.category.text}` (#212121・≈16.10:1) + アイコン `{color.label.category.icon}` (campaign accent #E4572E)。**accent は面ではなくアイコン (点) として持つ** — accent を面として持つのは B 会員種別 (`{color.membership.paid}` = accent 淡色段) のみとする用途分離による (Task 009-60・Web部責任者判断 2026-09-05・`governance/owner-decisions.md` §27)。面を accent で塗らない。器は sm (12px)・ウェイトは `{label.weight.emphasis}` (700)。**白面は下記 (a) (b) の分岐に依存せず成立する**ため、12px でも (i) (ii) の代替 2 択を要しない。**白系の面 (`{color.surface.default}` `#FFFFFF` / `{color.surface.subtle}` `#F9F9F9`) の上に置く場合は、枠線 `{color.label.category.border}` (= `{color.border.default}` `#CCCCCC`) を `{border.width.thin}` (1px) で引く** — 面のみでは境界が生じないため (白 × 白 1.00:1・白 × `surface.subtle` 1.05:1)。写真の上・有色面の上では**枠線を引かず**面のみで分離する (影・スクリムは用いない)。枠線は白面上 ≈1.61:1 で**非テキスト UI 要素の 3:1 に達しない**ことを明示する (分離の補助であり識別は文字 ≈16.10:1 が担う。`design.md` §2.1 が正・Task 009-60R・`governance/owner-decisions.md` §27-3 ⓕ)。**アイコンの字形とサイズは未規定** (下記 未確定事項)
    - **F 予約条件** は面を持たないテキスト行 (バッジの器に乗せない・`design.md` §8.2)。**G 写真枚数** は pill (`{color.surface.inverse}` + 白文字・`{radius.action}`) で本 badge の器の対象外 (既存トークンで成立・追加なし)
    - **ポイント利用** (A〜G の外・travel のみ・Task 009-81) = `{color.label.point}` (面 `{color.scheme.main.tint}` #E8EDFB + 文字 `{color.scheme.main.ink}` #14224A・13.21:1)。器は sm。文言は「卸値よりさらにポイント利用で」で固定し、A 割引率と入れ替えて出す。[事実] 実装 `label_s_global.scss` L76-84 (`.gl-label--point`・4 箇所) の値による。**面と文字は B 無料会員 (`{color.membership.free}`) と同じ組み合わせであり、色では両者を区別できない** (文言で区別する)
  - 面と文字色は文字サイズ・ウェイトで分岐する (境界の定義は `design.md` §2.1 が正)
    - **(a) `24px` 以上 (ウェイトを問わない)、または (b) `20px` 以上かつ bold (`700` 以上)**: 面 `{color.accent.campaign}` (#E4572E) + 文字 `{color.text.onAccent}` (≈3.68:1・大きなテキスト基準 3:1 のみ達成)
    - **上記以外** (= (i) `20px` 未満のすべて／(ii) `20px` 以上 `24px` 未満かつ通常ウェイト (`700` 未満)): 面 `{color.accent.campaign}` を使用しない。代替は **2 択**とする (Task 009-49・`design.md` §2.1 が正):
      - ① **[既定] neutral dark 面** — 面 `{color.surface.inverse}` (#212121) + 文字 `{color.text.inverse}` (≈16.10:1)。既存トークンの範囲で通常テキスト 4.5:1 を満たす面
      - ② **accent 淡色面 (b2)** — 面 `{color.accent.campaignTint}` (#F9CDBC) + 文字 `{color.accent.campaignInk}` (#8A2E11・濃色文字)。小サイズ (12px) ラベル向け。**accent 濃色段が 🚧 仮色のため、淡色面 + 濃色文字の 4.5:1 成立は実色値確定後に検証**する (それまでは ① を用いる)
      - accent を**文字色**として明色面に置く方法はこの場合の代替にならない (明色面上 3.38〜3.68:1・淡色面上 ≈2.5:1 で通常テキスト 4.5:1 未達。`design.md` §2.1 が正)
  - 割引ラベルの面色 (c1・Web部責任者判断 2026-08-03。`design.md` §2.1 が正):
    - **scheme 逆色面**: 面 `{color.scheme.main.inverse}` (#C8912C・副色文脈は `{color.scheme.sub.inverse}` #C8B12C) + 文字 `{color.text.strong}` に固定する (main 5.78:1 / sub 7.50:1) を原則とする。評価色 `{color.icon.rating}` トークンを面へ流用しない (逆色の値は評価と割引ラベルの 2 用途で共有するが用途は分離する)
    - **[例外] 非操作の点的ラベルに限る白文字** (Task 009-48・A 割引率ラベル = `{color.label.discount}`): 逆色面 (`{color.scheme.*.inverse}`) + 白文字 (`{color.text.inverse}`) を、**A 割引率ラベルに限り例外として許容する** (逆色面 2.78:1 / 2.15:1 = **AA 未達を明示**・サイズ/ウェイト不問)。白文字が通常テキスト 4.5:1 を満たす面は `{color.surface.inverse}` の 1 面のみ。**campaign accent 面 + 白文字は本例外に含めない** — 下記 (i) (ii) の白文字禁止と代替 2 択は例外なく維持する。A 割引率ラベル以外の非操作ラベル (B 会員種別・C カテゴリ・特集・D 施設属性・E 在庫/販売状態) と操作可能なバッジ (action 系) はいずれも対象外。原則 (白文字禁止) は維持し例外を A 割引率 + 逆色面に限る (Task 009-60 で当初の「非操作の点的ラベル + campaign accent/逆色面」から縮小・`design.md` §2.1「A 割引率ラベルに限る白文字の例外」が正)
    - **小サイズ (例 12px) の accent 淡色面 (b2)** (Task 009-49): accent 淡色面 (面 `{color.accent.campaignTint}` #F9CDBC + 濃色文字 `{color.accent.campaignInk}` #8A2E11) を semantic に**追加済み** ((i)(ii) 代替の 2 択目)。ただし accent **濃色段が 🚧 仮色**のため、淡色面 + 濃色文字の 4.5:1 成立は実色値確定後に検証する。それまで 12px は既定 (① neutral dark 面) を用いる (正本 = `governance/owner-decisions.md` §13・§24・`design.md` §2.1)
  - Do: 割引率の表記は `design.md` §8.1 に従う (`NN%OFF`・数字は `%OFF` より 1 段上のサイズ段で強調)。表示成立条件を満たさない場合はラベル自体を表示しない
  - Do: 状態・カテゴリを色のみで伝えずテキストを併記する (R9)
  - Don't: campaign accent 面上に (a) (b) を満たさない白文字 ((i) `20px` 未満のすべて／(ii) `20px` 以上 `24px` 未満かつ通常ウェイト) を置く
  - Don't: 縁取り・影でコントラスト不足を解決したものとして扱う
  - Don't: 評価色 (`{color.icon.rating}` = スキーム逆色) を割引ラベル・販促面へ流用する (用途境界は `design.md` §2.1)
  - Don't: バッジを操作可能にする場合に badge のまま扱う — action 系 Component として扱い `{radius.action}` を使用する
- 関連トークン: `radius.card` 🚧 / `radius.badge` (bound 4px) / `label.*` (器 = height / paddingInline / lineHeight / fontSize / numberSize / weight / radius) / `color.label.discount` / `color.label.category` / `color.label.stock` / `color.membership.paid` 🚧 / `color.membership.free` / `color.tag.neutral` / `color.accent.campaignTint` 🚧 / `color.accent.campaignInk` 🚧 / `color.surface.default` / `color.surface.subtle` / `color.surface.inverse` / `color.border.subtle` / `color.border.default` / `border.width.thin` / `color.accent.campaign` / `color.text.onAccent` / `color.text.inverse` / `color.scheme.main.inverse` / `color.scheme.sub.inverse` / `color.text.strong` / shadow 🚧
- 未確定事項: 実px (角丸/影/余白)・8スロット対応付け (Card 実装着手時)。画像欠落時の表示は Task 009-81 で定義した / バッジの角丸 (`radius.badge` = 4px・**bound 確定** ✅・Task 009-56)・器の実px (高さ/余白/文字/数字サイズは `label.*` で確定・Task 009-48。accent 濃色段/coral は 🚧 仮色) / 割引率の算出式・端数処理・上限値は上流未決 (`design.md` §8.1) / **1 施設に複数の料金選択肢を並べる横並び構成 (食事条件別の選択肢リスト等) が 8 スロット構造 (単一の `Card.slot.price` を前提) で表現できるか** ❓ (依頼元 2026-08-03・依頼 D-8。Task 009-39 で受理。既存の実px・8スロット対応付けの実査待ちとは別論点) / 会員種別 (無料/有料) の用途色 = **実定義済み** ✅ (`{color.membership.paid}` 🚧 仮色 / `{color.membership.free}`・Task 009-52・`governance/owner-decisions.md` §24)。会員限定ラベルとカテゴリラベルの区別は面色使い分け (§19) に沿い、C カテゴリ・特集の用途色 = **実定義済み** ✅ (`{color.label.category}` = 白面 + `{color.text.strong}` + accent アイコン・accent の帰属は「面 = B 会員種別 / 点 (アイコン) = C 特集」で確定・Task 009-60・`governance/owner-decisions.md` §27)。**白系の面の上に置く場合の分離手段** = **確定** ✅ (`{color.label.category.border}` = `{color.border.default}` `#CCCCCC` の 1px 枠線・白系の面の上に置く場合のみ・Task 009-60R・`governance/owner-decisions.md` §27-3 ⓕ)。**残る未定義事項** ❓: C ラベルの**アイコンの字形とサイズ** (**字形**は `design.md` §6 がアイコン体系を Font Awesome 6 と定めるのみで、個々のラベルへの割当規則が本書・`design.md` のいずれにも無い。**サイズ**は `iconSize.sm〜xl` の最小段が 16px で、器 sm = 高さ 20px・文字 12px に当てる値が本書・`design.md` のいずれにも無い。`design.md` 未確定事項の一覧) / バッジ/ラベルの白文字非準拠 = **実規則化済み** ✅ (**A 割引率ラベル + scheme 逆色面 に限る**白文字例外・サイズ/ウェイト不問・AA 未達明示・Task 009-48・`design.md` §2.1「A 割引率ラベルに限る白文字の例外」・`governance/owner-decisions.md` §24)。**2026-09-05 に適用範囲を縮小** — Task 009-60 で C カテゴリ・特集ラベルを白面へ確定したことに伴い、当初の「非操作の点的ラベル + campaign accent/scheme 逆色面」から用途を **A 割引率ラベルに**、面を **scheme 逆色に**限る形へ改め、campaign accent 面 + 白文字を例外から外した (`governance/owner-decisions.md` §27) / 割引率の表記の基本形 = **実改訂済み** ✅ (§8.1 で `-NN%` → `NN%OFF`・数字強調・Task 009-51・`governance/owner-decisions.md` §24)。本 Card の §8.1 参照 (Do・共通事項の割引率表記行) を `NN%OFF` へ整合済み

## PriceTag

- ステータス: Draft
- 用途: 価格表示 (数字 Bold 700 + tabular-nums + 円 + 補助テキスト)
- 構成:
  - 数字: `{font.price.family}` / `{font.price.weight}` (700・tabular-nums) / `{font.price.numberSize}` (1.25rem) / 文字色は tone 別 (下表)
  - 「円」: `{font.body.family}` / weight 600 相当 🚧 (スケール外実測。正規化 ❓)
  - 補助価格・価格条件注記 (税・人数・泊数等)・割引前価格: `{font.price.captionSize}` (0.75rem) / 文字色は tone 別 (下表)
- tone (背景文脈): `default` (明色面) / `inverse` (inverse 面)。**背景文脈は明示的に選択する**。`tone` は variant 語彙 (GOV-0002) とは別軸であり、variant 語彙への追加ではない。実装 API 名 (prop 名) は未確定 ❓ (下表の対応関係が正)

| 要素 | `tone="default"` (明色面) | `tone="inverse"` (inverse 面) |
| --- | --- | --- |
| 主要価格 (数字・「円」) | `{color.text.strong}` (#212121・白背景 ≈16.10:1) | `{color.text.inverse}` (#ffffff・#212121 上 ≈16.10:1) |
| 補助価格・価格条件注記・割引前価格 | `{color.text.mutedStrong}` (#616161・白背景 ≈6.19:1) | `{color.text.inverseMuted}` (#9e9e9e・#212121 上 ≈6.01:1) |
| その他の本文 | 用途に応じた default 面用 semantic (`{color.text.body}` 等) | 用途に応じた inverse 面用 semantic (`{color.text.inverse}` / `{color.text.inverseMuted}`) |

- 対応する面: `default` = `{color.surface.default}` / `subtle` / `muted`、`inverse` = `{color.surface.inverse}`
- Do / Don't:
  - Do: 税・条件の補助テキストを必ず併記できる構造にする
  - Do: 明色面では補助価格・価格条件注記・割引前価格の文字色に `{color.text.mutedStrong}` (#616161・白背景 ≈6.2:1) を使用する
  - Do: inverse 面では tone を `inverse` に切り替え、主要価格 `{color.text.inverse}` / 補助価格・価格条件注記・割引前価格 `{color.text.inverseMuted}` を使用する
  - Don't: 数字と単位を1つのテキストで固定しない (スロット分離)
  - Don't: 購買判断や内容理解に必要な補足条件へ `{color.text.muted}` (#9e9e9e・白背景 ≈2.7:1) を使用しない
  - Don't: inverse 面へ `{color.text.mutedStrong}` を使用しない (#616161 は #212121 上 ≈2.60:1)
  - Don't: 明色面へ `{color.text.inverseMuted}` を使用しない (#9e9e9e は白背景 ≈2.7:1)
  - Don't: primitive を直接参照する / 利用側で任意 HEX を指定する / global token のローカル再束縛を正式仕様として扱う
  - Don't: 背景色を検知して自動反転する仕様にする / コンポーネント内部の固定色だけで複数背景へ対応する
- 関連トークン: `font.price.*` / `color.text.strong` / `color.text.mutedStrong` / `color.text.inverse` / `color.text.inverseMuted` / `color.surface.default` / `color.surface.inverse`
- 未確定事項: 「円」weight 600 の正規化 ❓ / tone の実装 API 名 (prop 名) ❓ / `{color.surface.inverse}` 以外の暗色面での tone 適用可否 ❓ (検証済みは #212121 上のみ)

## ReviewStars

- ステータス: Draft 🚧
- 用途: 星評価表示 (宿泊固有。表示のみ)
- 構成: 星アイコン×5 + 数値スコア。アイコンは **Font Awesome 6 の star** (TVL-0006)
- Do / Don't:
  - Do: 数値スコアを併記 (色・形のみで伝えない = R9)
  - Don't: 他サービスへ流用しない
- 関連トークン: `{icon.reviewSize}` (bound) / `{color.icon.rating}` (bound・各スキームの逆色 #C8912C/#C8B12C = TVL-0011)
- 未確定事項: 星の実寸 (要実査。検討トリガー: ReviewStars 実装着手時)

## Header

- ステータス: Draft
- 用途: 全ページ共通ヘッダー。構成: ロゴ / ナビゲーション / 会員導線。実測: bg 白・高さ約 41px
- 状態: sticky 時は `{elevation.sticky}`
- Do / Don't:
  - Do: bg は `{color.surface.default}`
  - Don't: 新規デザインでヘッダーを複数系統作らない
- 未確定事項: 内部ナビ構成の実査

## Footer

- ステータス: Draft
- 用途: 全ページ共通フッター
- Do / Don't:
  - Do: 新系 (`lp/_footer`) を正とし、新規制作はこれに揃える 🚧 暫定
  - Don't: 旧系フッターを新規ページへ複製しない
- 未確定事項: 旧系の廃止時期

## Breadcrumb

- ステータス: Draft
- 用途: 階層ナビゲーション
- 構成: リンク (`{color.text.link}` = 主色・TVL-0011) + 区切り + 現在地 (`{color.text.mutedStrong}` #616161・白背景 6.19:1)
- Do: 現在地はリンク化しない
- Don't: 現在地へ `{color.text.muted}` (#9e9e9e・白背景 2.68:1) を使わない (通常テキストの 4.5:1 に達しない。正は `design.md` §2.1 の検証表・§2 の [事実])
- リンク部分の状態ごとの文字色は `design.md` §2.2 に従う (hover = `{color.text.linkHover}` / active = `{color.text.linkActive}` / visited = `{color.text.link}` を維持 / focus = `{color.focus.ring}` の `outline`)
- 未確定事項: パンくずのリンクへ下線の既定を及ぼすかは未判定 (`design.md` §2.2 が定めた**下線**の既定は文中リンクを対象とし、パンくずは領域とレイアウトでリンクが成立する standalone 側にあたる)

## Modal / Overlay

- ステータス: Draft
- 用途: 重ね合わせ UI
- 実装基盤: **最終的に drawer へ全面統一**。新規は drawer で実装。centered dialog は deprecated (移行期間中は併存)。現在の方針根拠は `governance/owner-decisions.md` §11 (2026-07-27, Web部責任者の現在判断・**travel 限定**)。`TVL-0007` は ADR 正本が Repository 内に不在で historical provenance 未確認のため、現存する正本・現在の仕様根拠として扱わない
- 表示形態 (form): `drawer` (既定) / `sheet` / `popover` の 3 値 (`design.md` §7.1 が正)。実装基盤は drawer 単一を維持し **第3の Modal 実装基盤を導入しない** (`popover` は overlay の z 軸・backdrop・dismiss を共有する同一基盤上の表示形態であり第3の実装基盤に当たらない = `governance/owner-decisions.md` §17)。form は variant 語彙 (GOV-0002) とは**別軸** (PriceTag の `tone` と同じ扱い)。配置 = `sheet` は画面下端貼付き・全幅・上端2隅角丸 (`{radius.overlay}`) / `popover` は基準要素を起点に下方余地なしなら上反転・基準要素が必要 / `drawer` は既存記述を変更しない。切替 = `{breakpoint.lg}` (1024px) 未満は `sheet`・以上は `popover` (drawer は既定で切替の対象外)。backdrop (`{color.overlay.backdrop}` 🚧) は 3 形態すべてで使用。実装 API 名 (prop 名) は未確定 ❓
- 移行ロードマップ: **未決**。移行対象・順序・期限・完了条件・具体的なロードマップはいずれも決定されていない。決定する場合は外部実装 Repository の実査が先行する (`governance/owner-decisions.md` §11)
- 状態: open/close 遷移は `{motion.transition.*}` 🚧
- Do / Don't:
  - Do: z 軸は `{elevation.overlay}` / `{elevation.modal}` を使用
  - Do: 表示形態 (form) は明示的に選択する。背景・文脈を検知して自動で形態を切り替えない
  - Don't: 第3のモーダル基盤を導入しない
- 関連トークン: `{elevation.overlay}` / `{elevation.modal}` / `{radius.overlay}` 🚧 / `{color.overlay.backdrop}` 🚧 / `{motion.transition.*}` 🚧 / `{shadow.*}` 🚧
- 未確定事項: 既存 centered dialog の移行対象・順序・期限・完了条件は**未決**。`TVL-0007` で管理されているとは認定しない (ADR 正本が Repository 内に不在・historical provenance 未確認)。詳細は `governance/owner-decisions.md` §11 / form = sheet の最大高・popover の幅段階 (依頼元固有値・未実査)・form の a11y (role / aria-modal / フォーカストラップ / スクロールロック等 = §8K 下流課題)はいずれも未確定 (**最小タップ領域は Task 009-68 で 48px に確定し、Task 009-75 で押した結果による 5 区分 × 幅 2 列へ改めた** = `design.md` §4.2。44px 段の spacing トークンは引き続き追加しない)

---

## Stepper

- ステータス: Draft
- 用途: 複数画面にまたがる手続き (予約入力 → 確認 → 完了・会員登録等) の**いまの段・済んだ段・全体の段数**を示す
- バリアント: なし
- 構成:
  - 帯 — 面 `{color.surface.default}` / 上 `{stepper.barPaddingTop}` (24px)・下 `{stepper.barPaddingBottom}` (16px)
  - 段の並び — 段を等幅の列に並べる (3 段なら 3 列) / 最大幅 640px で中央に置く / 左右 `{stepper.listPaddingInline}` (16px)
  - 段 — 番号の円の下に段名を置き、中央揃え。間隔 `{stepper.gap}` (8px) / 文字 `{stepper.fontSize}` (14px) / 行間 1.5 / `{color.text.mutedStrong}`
  - 番号の円 — 直径 `{stepper.numberSize}` (32px) / 角丸 `{radius.action}` (円) / 面 `{color.surface.muted}` / 数字 `{stepper.fontSize}` (14px) + 700 + 数字の幅を揃える + `{color.text.mutedStrong}` (面の上 5.68:1)
  - 段をつなぐ線 — 2 段目以降の段の前に、前の段の円の中心から自分の円の中心まで引く。太さ `{stepper.connectorWidth}` (2px) / 色 `{color.surface.subtle}`。円の中心の高さに置く
- 状態:
  - 現在の段 — 段名 700 + `{color.brand.primary}` (白背景 6.80:1) / 番号の円の面 `{color.brand.primary}` + 数字 `{color.text.inverse}` / 前の段からの線を `{color.brand.primary}` にする
  - 済んだ段 — 段名 700 + `{color.brand.primary}` / 番号の円の面 `{color.scheme.main.tint}` + 数字 `{color.brand.primary}` (5.81:1) / 前の段からの線を `{color.brand.primary}` にする
  - まだの段 — 既定の値のまま
- Do / Don't:
  - Do: 現在の段に `aria-current="step"` を付ける
  - Do: 段の並びはリストで組む。順序を持つため `ol` を用いる
  - Don't: 現在の段と済んだ段を色だけで区別しない (番号の円の面と数字の色の組み合わせを変える)
- 関連トークン: `{stepper.barPaddingTop}` / `{stepper.barPaddingBottom}` / `{stepper.listPaddingInline}` / `{stepper.gap}` / `{stepper.fontSize}` / `{stepper.numberSize}` / `{stepper.connectorWidth}` / `{radius.action}` / `{color.surface.default}` / `{color.surface.muted}` / `{color.surface.subtle}` / `{color.brand.primary}` / `{color.scheme.main.tint}` / `{color.text.mutedStrong}` / `{color.text.inverse}`
- [事実] 本節の値は実装 (`tocoo/tocoo_travel` `origin/master` `6f87701ad`) の `yarn_project/src/assets_s/css/reserve.scss` L500-580 (`.p-stepbar`・予約入力と予約確認・2026-09-24) と `src/Template/Member/MemberReserve/index.ctp` / `conf.ctp` による (Task 009-81)。会員登録などの共通部品 (`webroot/member/scss/auth_s_global.scss` L726-766 `.ga-stepbar`・2026-09-23 17:35) とパスワード再設定の帯 (同 L153-167・2026-09-23 16:46) は最終更新が前であり採っていない ([../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §46)
- [事実] 実装の値のうち既存の段に無いものを、最寄りの段へ丸めた (§46 V-5) — 番号の円の直径 28px → 32px (`spacing.6` 24px と `spacing.8` 32px の中間のため大きい側)、行間 1.4 → 1.5 (`tight` 1.3 と `normal` 1.5 の中間のため `normal`)。つなぎ線の位置 (実装は 13px = 28px の円の中心) は「円の中心の高さ」とした。太さ 2px は `border.width.thick` と一致する
- [事実] 実装は段の並びを `ul` で組んでいる。本節の Do は順序を持つ `ol` を定める
- [事実] つなぎ線の既定の色 `{color.surface.subtle}` は白背景 1.05:1 である。段の状態は番号の円と段名が担い、線は装飾として扱う ([../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) §4 役割 5)
- 未確定事項: 段数が 4 以上の場合の並び / 段名が長い場合の折り返し

## QuantityStepper

- ステータス: Draft
- 用途: 人数・個数のような**小さな整数を 1 ずつ増減する**
- バリアント: なし
- 構成:
  - 減らすボタン / 値 / 増やすボタンを横に並べる。間隔 `{quantityStepper.gap}` (12px)
  - ボタン — 幅と高さ `{quantityStepper.buttonSize}` (48px) / 枠 `{border.width.thin}` × `{color.text.mutedStrong}` (白地 6.19:1) / 角丸 `{radius.action}` (pill = 円) / 面 `{color.surface.default}` / アイコン (`fa-minus` / `fa-plus`) `{quantityStepper.iconSize}` (16px) × `{color.text.link}`
  - 値 — `{font.price.family}` / `{font.price.weight}` (700) / 数字の幅を揃える (`tabular-nums`) / `{quantityStepper.valueFontSize}` (18px) / `{color.text.strong}` / 最小幅 `{quantityStepper.valueMinWidth}` (32px) / 中央揃え
- 状態:
  - **下限・上限に達した側のボタン = `disabled`**。不透明度 `{disabled.opacity}` (0.5)・色は変えない・カーソル `not-allowed` (共通事項)
  - focus = `{color.focus.ring}` outline / hover 🚧 暫定
- Do / Don't:
  - Do: ボタンのアクセシブルネームに対象と操作を含める (例: 「大人を 1 名減らす」)。アイコンは `aria-hidden` とする
  - Do: 値の変化を支援技術へ伝える (値の要素に `aria-live="polite"` 等)
  - Don't: 押せない側を色の変更だけで示さない
- 関連トークン: `{quantityStepper.gap}` / `{quantityStepper.buttonSize}` / `{quantityStepper.iconSize}` / `{quantityStepper.valueMinWidth}` / `{quantityStepper.valueFontSize}` / `{radius.action}` / `{color.text.mutedStrong}` / `{color.surface.default}` / `{color.text.link}` / `{color.text.strong}` / `{font.price.family}` / `{font.price.weight}` / `{disabled.opacity}` / `{color.focus.ring}`
- [事実] 本節の値は実装の `ultra_market_s.scss` L1120-1155 (`.um-stepper`・2026-08-27) による。検索フォームの人数選択 (`search_s_global.scss` L506-529・`.ds-guest__step`・値の文字 16px・押せない側の意匠なし) は最終更新が前であり採っていない (§46)
- [事実] 実装は押せない側を文字色 `{color.text.muted}` + カーソル `default` で示しているが、本節は共通事項の `disabled` の規則 (不透明度 0.5・色を変えない) を採る。実装の値が既存の規則に反する箇所は既存の規則を優先する (§46)
- [事実] 実装はボタンの枠に `{color.border.default}` (#CCCCCC・白地 1.61:1) を用いている。[../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) の役割 4 (3:1) に届かないため、本節は枠を `{color.text.mutedStrong}` (#616161・白地 6.19:1) とした (Web部責任者判断 2026-09-29・[../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §46 V-6)。枠の色トークン (`color.border.*`) には 3:1 を満たす段が無いため、文字色のトークンを線に用いる
- [事実] 実装はボタンの寸法に `{size.tapTarget.*}` ではなく 48px を直接用いている。48px は区分 C (`{size.tapTarget.toggle}` = 40px / 1024px 以上 32px) の最小を満たす
- 未確定事項: 値を直接入力できるようにするか / 長押しで連続増減するか

## Pager

- ステータス: Draft
- 用途: **期間・範囲を前後へ送る** (空室カレンダーの「前の 35 日」「次の 35 日」等)。番号付きのページ送りは本節の対象外 (未着手)
- バリアント: なし
- 構成:
  - 帯 — 面 `{color.surface.subtle}` / 角丸 `{pager.radius}` (8px) / 内側 `{pager.padding}` (8px) / 要素の間隔 `{pager.gap}` (4px)。前へ・期間表示・次へを両端揃えで並べる
  - 送りボタン — 最小の高さ `{pager.buttonHeight}` (48px) / 左右 `{pager.buttonPaddingInline}` (12px) / 角丸 `{radius.action}` (pill) / 枠と面は持たない / 文字 `{pager.buttonFontSize}` (14px) + 700 + `{color.text.link}` / アイコンと文字の間隔 `{pager.buttonGap}` (8px)。640px 未満は文字を隠しアイコンだけにする
  - 期間表示 — `{font.price.family}` / 数字の幅を揃える / `{pager.rangeFontSize}` (12px) + 700 / `{color.text.strong}` / 中央揃え
- 状態: **送れない側 = `disabled`** (不透明度 `{disabled.opacity}`・色は変えない・共通事項) / focus = `{color.focus.ring}` outline / hover 🚧 暫定
- Do / Don't:
  - Do: 640px 未満で文字を隠す場合も、ボタンのアクセシブルネーム (「前の 35 日」等) を残す (`aria-label` または視覚的に隠した文字)
  - Do: 帯を `nav` で組み、何を送るかをラベルで示す
  - Don't: 送れない側を色の変更だけで示さない
- 関連トークン: `{pager.padding}` / `{pager.gap}` / `{pager.radius}` / `{pager.buttonHeight}` / `{pager.buttonPaddingInline}` / `{pager.buttonGap}` / `{pager.buttonFontSize}` / `{pager.rangeFontSize}` / `{color.surface.subtle}` / `{color.text.link}` / `{color.text.strong}` / `{radius.action}` / `{font.price.family}` / `{disabled.opacity}`
- [事実] 本節の値は実装の `ultra_plan_calendar_s.scss` L28-76 (`.upc-pager`) による。施設詳細の料金カレンダーの前後送り (`plan_calendar_s.scss` `.pc__nav`・2026-08-21) は最終更新が前である。「前後の記事」への導線 (`aboutus_s.scss` `.ab-pager`・09-07) は `Button` (`secondary`) で組んだ記事間の移動であり、期間を送る本節とは役割が異なると判断して比較から外した。番号付きのページ送りはマイページ (`my_page_s_global.scss` `.mypage-pager`) にしか実装が無く、マイページの実装は採用の対象から除いたため、本節では定義していない (§46)
- [事実] 実装は送れない側を文字色 `color.text.placeholder` + カーソル `default` で示し、640px 未満ではアクセシブルネームが無い。本節は共通事項の `disabled` の規則と上の Do を採る
- 未確定事項: 番号付きのページ送り (Pagination) の定義 / 送りボタンの区分 (実装は 48px 固定。押すと再取得が走るため区分 A = 48px / 1024px 以上 40px に当たるかは未判定)

## Accordion

- ステータス: Draft
- 用途: 長い詳細情報 (施設の設備・アクセス・注意事項等) を**見出しだけ並べ、必要なものを開いて読む**
- バリアント: なし
- 構成:
  - 群 — 項目を縦に並べる。間隔 `{accordion.gap}` (12px)
  - 項目 — 面 `{color.surface.subtle}` / 角丸 `{radius.card}` 🚧 / 枠は持たない
  - 見出し行 (押す要素) — 幅いっぱい / 最小の高さ `{accordion.headMinHeight}` (64px) / 上下 `{accordion.headPaddingBlock}` (16px)・左右 `{accordion.headPaddingInline}` (20px) / 見出しと開閉アイコンの間隔 `{accordion.headGap}` (12px)
    - 見出し — `{accordion.titleFontSize}` (16px) + 700 + `{color.text.strong}`
    - 補足 (任意) — `{accordion.subFontSize}` (12px) + `{color.text.mutedStrong}`。見出しの下に置く
    - 開閉アイコン — `fa-chevron-down` × `{color.text.mutedStrong}`。開いている間は 180° 回す
  - 中身 — 面 `{color.surface.subtle}` / 内側 `{accordion.bodyPadding}` (20px) / 要素の間隔 `{accordion.bodyGap}` (16px)
- 状態:
  - 開閉 — 中身の高さとアイコンの回転を `{motion.transition.duration}` 🚧 + `{motion.transition.easing}` 🚧 で動かす。`prefers-reduced-motion: reduce` では動かさない
  - focus = `{color.focus.ring}` outline / hover 🚧 暫定
- 振る舞い: **同時に開くのは 1 項目**とし、1 つ開くと他は閉じる。既定では先頭の 1 項目を開く。ページ内リンクで項目へ飛んだときはその項目を開く
- Do / Don't:
  - Do: 見出し行を `button` とし `aria-expanded` で開閉を伝える。`aria-controls` で中身と結ぶ
  - Do: 見出し行を見出し要素 (`h2` / `h3` 等) で包み、文書の見出し構造に載せる
  - Don't: 開閉を色だけで示さない (アイコンの向きを併せて変える)
- 関連トークン: `{accordion.gap}` / `{accordion.headMinHeight}` / `{accordion.headPaddingBlock}` / `{accordion.headPaddingInline}` / `{accordion.headGap}` / `{accordion.titleFontSize}` / `{accordion.subFontSize}` / `{accordion.bodyPadding}` / `{accordion.bodyGap}` / `{color.surface.subtle}` / `{color.text.strong}` / `{color.text.mutedStrong}` / `{radius.card}` 🚧 / `{motion.transition.duration}` 🚧 / `{motion.transition.easing}` 🚧 / `{color.focus.ring}`
- [事実] 本節の値は実装の `hotel_detail_sections_s.scss` L20-114 (`.hd-acc`・施設詳細・2026-09-29 の `#7276` で開閉の動きを追加) と `hotel_detail_sections.js` L76-148 による。FAQ (`faq_s.scss` `.question` / `.answer`) は開閉しない Q&A であり本節の実装には当たらない
- [事実] 実装の見出し行には `aria-controls` と見出し要素が無い。本節の Do はこれを定める
- 未確定事項: 同時に複数開く用途の要否 / 見出し行の最小の高さ 64px と区分 (`design.md` §4.2) の関係

## Table

- ステータス: Draft
- 用途: 規約・特定商取引法の表記・条件一覧のような、**項目名と内容の対**を表で示す
- バリアント: なし
- 構成:
  - 表 — 幅いっぱい / 罫をつぶす (`border-collapse: collapse`) / 文字 `{table.fontSize}` (14px) / 行間 `{font.body.lineHeight}` (1.8) / `{color.text.body}`
  - セル (見出し・内容とも) — 上下 `{table.cellPaddingBlock}` (12px)・左右 `{table.cellPaddingInline}` (16px) / 左上揃え / 下端 `{border.width.thin}` × `{color.border.subtle}` (**横罫のみ**。縦罫は引かない)
  - 見出しのセル — 幅 30% / 面 `{color.surface.subtle}` / `{color.text.strong}` + 700
  - **640px 未満** — 1 行を 1 枚のカードにする。行ごとに枠 `{border.width.thin}` × `{color.border.subtle}` + 角丸 `{radius.card}` 🚧、行どうしの間隔 `{table.stackGap}` (16px)。セルは縦に積み、下端の罫の代わりに内容のセルの上端へ罫を引く
- 状態: なし
- Do / Don't:
  - Do: 見出しのセルを `th` とし、`scope` (`row` / `col`) を付ける
  - Do: 表の内容を示す見出し (`caption` または直前の見出し) を置く
  - Don't: 表をレイアウトの手段にしない
- 関連トークン: `{table.fontSize}` / `{table.cellPaddingBlock}` / `{table.cellPaddingInline}` / `{table.stackGap}` / `{font.body.lineHeight}` / `{color.text.body}` / `{color.text.strong}` / `{color.surface.subtle}` / `{color.border.subtle}` / `{radius.card}` 🚧
- [事実] 本節の値は実装の `note_s.scss` L395-454 (`.nt-table`・利用規約・特定商取引法の表記・2026-09-24) による。ツアーのクーポン条件 (`tour_s.scss` L349-374・`.tr-terms`・格子の罫・見出し幅 10em・左右 12px) は最終更新が前であり採っていない (§46)
- [事実] 見出しのセルの幅 30% は割合であり、トークン化していない (幅ごとに変わる値をトークン化しない方針と同じ扱い)
- [事実] `.nt-table` の実装は `th` に `scope` を持たない。本節の Do はこれを定める
- 未確定事項: 列が 3 つ以上の表 (比較表) の扱い / 横にはみ出す表のスクロール

## FormField

- ステータス: Draft
- 用途: フォームの欄の**見出し・必須/任意の表記・欄のエラー文**。欄そのもの (入力欄・選択) は `Input` / `Select` が正
- バリアント: なし
- 構成:
  - 見出しの行 — 見出しと必須・任意の表記を横に並べ、文字の基準線で揃える。間隔 `{field.labelGap}` (8px)
    - 見出し — `{field.labelFontSize}` (14px) + 700 + 行間 `{font.body.lineHeight}` (1.8) + `{color.text.strong}`
    - 必須の表記 (「必須」) — `{field.markFontSize}` (12px) + 700 + `{color.state.error}` (白背景 4.77:1)
    - 任意の表記 (「任意」) — `{field.markFontSize}` (12px) + 700 + `{color.scheme.main.ink}` (白背景 15.47:1)
  - 欄のエラー文 — 欄の下に置く。欄との間隔 `{field.errorMarginTop}` (4px) / `{field.errorFontSize}` (14px) + 400 + 行間 `{font.body.lineHeight}` (1.8) + `{color.state.error}`
- 状態:
  - 欄のエラー — 欄の枠を `{color.state.error}` にし、欄のエラー文を出す。欄には `aria-invalid="true"` を付ける
- Do / Don't:
  - Do: 必須・任意は**文字で書く** (記号 `*` や色だけで示さない)
  - Do: 欄のエラー文を `aria-describedby` で欄と結ぶ
  - Do: エラーは枠の色と文の両方で示す (色だけで伝えない)
  - Don't: 必須の表記に `{color.accent.campaign}` を使わない (白背景 3.68:1 で役割 1 の下限 4.5:1 に届かない・[../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) §4)
- 関連トークン: `{field.labelFontSize}` / `{field.labelGap}` / `{field.markFontSize}` / `{field.errorFontSize}` / `{field.errorMarginTop}` / `{font.body.lineHeight}` / `{color.text.strong}` / `{color.state.error}` / `{color.scheme.main.ink}`
- [事実] 本節の値は実装の `yarn_project/src/assets_s/css/reserve.scss` による (予約入力・2026-09-24) — 見出し L246-300 (`.reserve-tbl th`)、必須・任意 L401-422 (`.input-required` / `.input-optional`)、欄のエラー L187-189 と L231-241 (`.error` / `#entryform label.error`)。認証画面 (`webroot/member/scss/auth_s_global.scss`・2026-09-23〜09-24 09:18)・問い合わせ・レンタカー会社加盟の資料請求は最終更新が前であり、マイページ (`.mypage-field__*`) は採用の対象から除いた ([../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §46)
- [事実] 実装は、必須の表記に `{color.accent.campaign}` (#E4572E・白背景 3.68:1) を用いている (予約入力・認証・問い合わせ・資料請求のいずれも同じ)。本節はコントラスト規約の役割 1 (4.5:1) を優先し `{color.state.error}` を採る (§46 V-4)
- [事実] 実装 (予約入力) の欄のエラー文はアイコンを持たない
- 未確定事項: 欄のエラー文を出す時機 (入力中・離脱時・送信時) / 成功状態の表示

## Alert

- ステータス: Draft
- 用途: 画面の上部で、**入力の誤り**や**まだ完了していないこと**を告げる帯
- 種別 (`kind`): `error` (入力の誤り・送信の失敗) / `info` (未完了の告知等)。variant 語彙 (GOV-0002) への追加ではない別軸である
- 構成:
  - 器 — 面 `{color.surface.default}` / 枠 `{border.width.thin}` × `{color.border.subtle}` / 角丸 `{radius.card}` 🚧 / 影は 🚧 未定義 (実装は `shadow.sm` を参照) / 内側 `{alert.padding}` (24px)。768px 以上は左右を `{alert.paddingInlineWide}` (40px) にする
  - 上端の色帯 — 高さ `{alert.barHeight}` (4px)。`error` = `{color.state.error}` / `info` = `{color.brand.primary}`
  - `error` の中身 — 見出し (700 + `{color.state.error}`・白背景 4.77:1) と、直すべき項目の一覧 (字下げ `{alert.listIndent}` 20px・項目の間隔 `{alert.listGap}` 4px・`{alert.bodyFontSize}` 14px + `{color.text.body}`)。見出しと一覧の間隔 `{alert.gap}` (12px)
  - `info` の中身 — 見出し (先頭にアイコン × `{color.brand.primary}`・700 + `{color.text.strong}`) と本文 (`{alert.bodyFontSize}` 14px + `{color.text.body}`)。間隔 `{alert.infoGap}` (8px)
- 状態: なし
- Do / Don't:
  - Do: `error` は `role="alert"`、`info` は `role="status"` とする
  - Do: 種別を上端の色帯だけで伝えない (見出しの文で伝える)。アイコンは `aria-hidden` とする
  - Do: 直すべき欄が複数ある場合は、一覧の項目を欄へのリンクにする
- 関連トークン: `{alert.barHeight}` / `{alert.padding}` / `{alert.paddingInlineWide}` / `{alert.gap}` / `{alert.infoGap}` / `{alert.listIndent}` / `{alert.listGap}` / `{alert.bodyFontSize}` / `{color.surface.default}` / `{color.border.subtle}` / `{color.state.error}` / `{color.brand.primary}` / `{color.text.strong}` / `{color.text.body}` / `{radius.card}` 🚧
- [事実] `error` の値は実装の `yarn_project/src/assets_s/css/reserve.scss` L450-489 (`.error-messages`・予約入力・2026-09-24・`MemberReserve/index.ctp` L81 の `role="alert"`)、`info` の値は `reserve_confirm.scss` L75-117 (`.rc-notice`・予約確認・2026-09-24・`conf.ctp` L42 の `role="status"`) による。認証画面 (`auth_s_global.scss` `.ga-auth__alert`・赤枠と薄灰の面・2026-09-23)・ログイン (`login.scss` `.ga-login__alert`・2026-09-23)・お知らせ (`.nw-notice`・09-18)・問い合わせ (`.iq-alert`)・資料請求 (`.frc-alert`)・法人向け (`.sl-alert`)・施設詳細 (`.hd-notice`) は最終更新が前であり、マイページ (`.mypage-error-summary`) は採用の対象から除いた ([../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §46)
- [事実] 実装 (予約入力) の `error` の一覧の項目はリンクではない。本節の Do はこれを定める
- 未確定事項: 影 (🚧 未定義・follow-up #13) / 成功を示す種別

## EmptyState

- ステータス: Draft
- 用途: 一覧の結果が **0 件**のとき、または**取得に失敗した**ときに、一覧の場所に理由と次の操作を示す
- 種別 (`kind`): `default` (0 件) / `error` (取得の失敗)。variant 語彙 (GOV-0002) への追加ではない別軸である
- 構成:
  - 器 — 面 `{color.surface.default}` / 角丸 `{emptyState.radius}` (16px) / 上下 `{emptyState.paddingBlock}` (64px)・左右 `{emptyState.paddingInline}` (24px) / 中央揃え / 要素の間隔 `{emptyState.gap}` (12px)
  - アイコン — `{emptyState.iconSize}` (32px)。`default` = `{color.text.muted}` / `error` = `{color.state.error}`。装飾として扱い `aria-hidden` とする
  - 見出し — `{emptyState.titleFontSize}` (18px) + 700 + `{color.text.strong}`
  - 補足 — `{emptyState.bodyFontSize}` (14px) + 行間 1.5 + `{color.text.body}`
  - 次の操作 (任意) — `Button` が正 (条件の変更・再試行等)
- 状態: なし
- Do / Don't:
  - Do: 見出しで状況 (0 件・失敗) を、補足で次にできることを書く
  - Do: 結果の差し替えを支援技術へ伝える (件数や状況の文を `aria-live` 領域に置く)
  - Don't: アイコンだけで状況を伝えない
- 関連トークン: `{emptyState.radius}` / `{emptyState.paddingBlock}` / `{emptyState.paddingInline}` / `{emptyState.gap}` / `{emptyState.iconSize}` / `{emptyState.titleFontSize}` / `{emptyState.bodyFontSize}` / `{color.surface.default}` / `{color.text.muted}` / `{color.state.error}` / `{color.text.strong}` / `{color.text.body}`
- [事実] 本節の値は実装の `ultra_market_s.scss` L947-1000 (`.um-panel`・2026-08-27) による。検索結果 (`search_result_s.scss` `.sr-empty`・要素の間隔 16px・アイコン `{color.text.mutedStrong}`) と施設詳細 (`detail_s.scss` `.hd-plan-empty`・面 `{color.surface.subtle}`) は最終更新が前であり、マイページ (`.mypage-empty`・面の無い 1 文) は採用の対象から除いた (§46)
- [事実] アイコンの `{color.text.muted}` (白背景 2.68:1) は、同じ情報を見出しの文が担う装飾として扱う ([../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) §4 役割 5)。アイコンだけが状況を伝える場合はこの扱いに当たらない
- [事実] 器の角丸 16px はカード外形の `{radius.card}` (8px) と異なる。本節は実装の値を器トークン `{emptyState.radius}` として持つ
- 未確定事項: 一覧の中 (カードの並び) と画面全体とで器を分けるか

## LoadingState

- ステータス: Draft
- 用途: 一覧を読み込んでいる間、**読み込み中であることを文で告げ**、骨組み (`Skeleton`) で結果の場所を示す (`inline`)。送信処理が画面を離れずに応答を待つ間 (入力チェック・二重送信防止の送信処理が自ら出す覆い) は画面全体を覆い、操作を止める (`blocking`)。ブラウザが同じタブで自サイトの次のページへ移る間 (リンクと、送信処理を持たない通常のフォーム送信) は、画面全体を覆い、中身を骨組みに差し替え、上端のバーで待ちが続いていることを示す (`navigation`)
- 種別 (`kind`): `inline` / `blocking` / `navigation`。variant 語彙 (GOV-0002) への追加ではない別軸である
- 構成 (`inline`):
  - 告知文 — `{loading.fontSize}` (14px) + `{color.text.body}` / 骨組みとの間隔 `{loading.marginBlockEnd}` (16px)
  - アイコン — `fa-circle-notch` × `{color.brand.primary}`。告知文の前に置く / 文との間隔 `{loading.iconGap}` (8px) / **回転させない**
  - 骨組み — `Skeleton` が正
- 構成 (`blocking`):
  - 覆い — 画面全体 / 重なり `{elevation.modal}` / 面 `{color.overlay.backdrop}` 🚧
  - 印の器 — 一辺 96px の正方形 / 面 `{color.surface.default}` / 角丸 `{radius.overlay}` 🚧 / 中央に置く
  - 印 — 幅 `{loading.barWidth}` (4px)・高さ `{loading.barHeight}` (32px) の棒 5 本 × `{color.brand.primary}` / 棒どうしの間隔 `{loading.barWidth}` (4px) / 棒を順に縦へ伸縮させる (周期 900ms 🚧)。`prefers-reduced-motion: reduce` では止める
- 構成 (`navigation`) — 次の 3 つ (覆い・骨組み・上端のバー) を**同時に**出す:
  - 覆い — 画面全体 / 重なり `{elevation.modal}` / 面 `{color.loading.backdrop}` (黒 55%)。印の器は持たず、暗幕の上に次の印と告知文を縦に積んで中央に置く (印と告知文の間隔 `{loading.coverGap}` 12px)
    - 印 — ロゴガイドラインに正規の種類として追加する**ローディング用ロゴ** (白抜き・パーツが順に点く) / 高さ `{loading.logoHeight}` (20px)。ガイドラインへの追加は別課題であり追加待ち (追加までは下の [事実] の実装の値が根拠)。覆いの器にロゴが無いとき (ロゴの SVG を読み込めなかった場合など) は `blocking` と同じ棒 5 本を `{color.text.inverse}` で出す
    - 告知文 — 「読み込んでいます…」/ `{loading.coverFontSize}` (16px) + 400 + 行間 `{font.body.lineHeight}` (1.8) + `{color.text.inverse}` / 中央揃え / 左右の余白 `{loading.coverPaddingInline}` (16px)。出してから 10 秒たっても次のページが来なければ、2 行目に「時間がかかっています。もう少しお待ちください。」を足す (見た目は 1 行目と同じ・文の切れ目で折り返す)
  - 骨組み — ヘッダーとフッターの間の中身を畳み、`inline` の告知文と `Skeleton` の**遷移中の汎用形** (`Skeleton` 節) を差し込む
  - 上端のバー — 画面上端に貼り付く / 太さ `{loading.progressHeight}` (4px) × `{color.brand.primary}` / 重なり `{elevation.toast}` (覆いより手前) / 左から伸ばす。実際の進み具合は取れないため**時間で伸ばす目安**であり進捗ではない (すぐに 3 割・10 秒で 9 割 🚧)。`prefers-reduced-motion: reduce` では 3 割で止める。暗幕越しの白い画面に対する主色の比は 1.43:1 で、`design.md` §2.1「遷移中の上端のバーに限る主色の例外」(AA 未達を明示) による
- `navigation` を出す操作: 同じタブで自サイト (同じオリジン = スキーム・ホスト・ポートが同じ) の次のページへ移るリンクと、送信処理を持たない通常のフォーム送信。**出さない操作**: 新しいタブ・別ウィンドウで開くもの (`target`・修飾キー付き・中ボタン) / ページ内の移動 (`#`) / http(s) 以外 (`tel:` `mailto:` `javascript:` 等) / `download` 属性のリンク / 外部サイト (別オリジン) / 入力チェック等で既定動作を止めたもの / iframe の中 (覆いが iframe の中だけに出るため) / 個別に外したリンク・フォーム (`download` 属性の無い PDF のリンクのように、ページが切り替わらないものはこの方法で外す)
- 状態: なし (`inline` は読み込みが終わると結果・`EmptyState` に置き換わる。`blocking` は送信の完了・失敗で外す。`navigation` は次のページが届く (ページを離れる) か、移動の取りやめ (Navigation API の `navigateerror`) で外す。「戻る」で bfcache から戻ったときも外す。閉じる操作は置かない)
- Do / Don't:
  - Do: 告知文を**常設の** `aria-live="polite"` 領域に出し入れする (領域ごと挿入すると読み上げられない)
  - Do: 骨組みの領域に `aria-busy="true"` を付ける
  - Do: `navigation` の動き (覆いの中のロゴの点灯・棒の伸縮と、上端のバーの伸び) は `prefers-reduced-motion: reduce` で止める
  - Don't: `inline` で回転・点滅を用いない (`Skeleton` の Don't と同じ)
  - Don't: `blocking` を一覧の読み込みやページの移動に用いない (送信処理が自ら出す覆いに限る)
  - Don't: `navigation` を送信処理の応答待ちに用いない (それは `blocking`)。**送信処理が自ら `blocking` を出す送信 (既定動作を止めて自分で送る送信) には `navigation` を出さず、両方を同時に出さない**。`navigation` の覆いに `{color.overlay.backdrop}` 🚧 (黒 45%) を用いない (白の告知文が 4.5:1 に届かない)
- 関連トークン: `{loading.fontSize}` / `{loading.iconGap}` / `{loading.marginBlockEnd}` / `{loading.barWidth}` / `{loading.barHeight}` / `{loading.coverFontSize}` / `{loading.coverGap}` / `{loading.coverPaddingInline}` / `{loading.logoHeight}` / `{loading.progressHeight}` / `{elevation.modal}` / `{elevation.toast}` / `{color.overlay.backdrop}` 🚧 / `{color.loading.backdrop}` / `{radius.overlay}` 🚧 / `{color.surface.default}` / `{color.text.body}` / `{color.text.inverse}` / `{color.brand.primary}` / `{font.body.lineHeight}`
- [事実] 本節の値は実装の `ultra_market_s.scss` L871-889 と `ultra_tocoo_market.ctp` L175-210 (2026-08-27) による。検索結果 (`search_result_s.scss` L391-489・`.sr-loading`・回転するスピナー 700ms と明滅する骨組み) は最終更新が前であり採っていない (§46)
- [事実] `blocking` の値は実装の `yarn_project/src/assets_s/css/reserve.scss` L2145-2186 (`.c-loading`・2026-09-24) と `Element/Member_s/footer.ctp` L114 による。`inline` とは役割 (送信中に操作を止める) が異なるため、別の種別とした。印の器の一辺 96px は spacing の倍数 (64px × 1.5) であり、トークン化していない
- [事実] `navigation` の値は実装 `tocoo/tocoo_travel` `origin/master` `7dfc1a867` ([PR #7405](https://github.com/tocoo/tocoo_travel/pull/7405)・2026-10-20 merge・Owner 判断 2026-10-19) の `webroot/member/scss/loading_s_global.scss` / `webroot/member/js/loading_s_global.js` / `src/Template/Element/Member_s/loading_cover.ctp` による (Task 009-84・Web部責任者判断 2026-11-11・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §48)。実装は送信中の覆い (`blocking`・`validate.js` 等が出す) と遷移中の覆い (`navigation`) を同じ器 `.c-loading` で持ち、遷移中だけ別の見た目にしている。実装の印は基本ロゴ (`logo_no-frame.svg`) を `{color.text.inverse}` で塗り、各パーツを不透明度 0.4 → 1 で「文字 → O の輪 → !」の順 (周期 1.5 秒・0.25 秒ずらし 🚧) に点けている。この使い方はロゴガイドライン (Claude Design「ToCoo ロゴガイドライン」v0.1 Draft・2026-07-27) の「暗色背景で基本ロゴ不可」「指定色以外への変更・透明度低下」に当たる (順に点く動きは不透明度 0.4 の「薄い表示」を含むため後者に当たる。動きそのものについてガイドラインは記述を持たない) ため、例外ではなく**ローディング用ロゴを正規の種類としてガイドラインへ追加する**方向とし (§48 X-6)、追加は別課題 (§48 X-7)。暗幕の濃さの根拠: 白い画面の上で白文字と 4.76:1 (`{color.overlay.backdrop}` 45% では 3.35:1。本 Repository で計算・[../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) §4 の役割 1)。実装の暗幕トークン名 `--loading-backdrop` は本書の `{color.loading.backdrop}` と、上端のバーの z 軸 (実装は primitive `elevation.z.toast` 直参照) は `{elevation.toast}` と食い違う (是正は実装 Repository 側の課題)。JS から `location` を書き換えて移る画面向けに、実装は同じ表示を出し入れする関数 (`window.TocooLoading.show()` / `hide()`) を公開している (2026-10-20 時点で呼び出し元は無い)。実装上の制約 2 点: Navigation API の無いブラウザ (Safari 26.1 以前等) では移動の取りやめで覆いが残り、再読み込みか「戻る」でしか抜けられない (実装のコメントによる)。覆いの重なり `{elevation.modal}` は `Modal` と同じ段であり、同じ z-index では文書の後ろにある要素が手前に出るため、実装は `navigation` を出すときに覆いの器を文書 (`body`) の末尾へ移している (器そのものはフッターの直後に置かれ、`blocking` は移さない)。実装の分岐で本節に書いていないもの: 骨組みはヘッダーとフッターを持つ会員ページの骨格 (`body > .wrapper` 直下) でだけ差し込み、それ以外の画面では覆いと上端のバーの 2 つになる / 骨組みを差し込むとき先頭へスクロールする / `method="dialog"` の送信と、伝播を止められた操作では出さない。覆いを出している間のフォーカスとキーボード操作 (背後を `inert` にするか等) は実装・本節とも定めていない (未確定事項)
- 未確定事項: `blocking` の支援技術への告げ方 (実装は告知文を持たない) / 骨組みを出さない小さな領域 (オーバーレイの中の再取得等) の告げ方 / `inline` と `blocking` の読み込みが長いときの表示 (`navigation` は 10 秒・2 行目で確定した・§48 X-5) / ローディング用ロゴのロゴガイドラインへの追加 (別課題・§48 X-7。追加までは上の [事実] の実装の値が印の根拠) / 上端のバーの伸び方 (時間の目安であり進捗の実値ではない) / `navigation` の覆いを出している間のフォーカスとキーボード操作

## TableOfContents

- ステータス: Draft
- 用途: 長いページ (FAQ 等) の**節の一覧と現在地**を示し、節へ移動させる
- バリアント: なし
- 構成:
  - 目次 (768px 以上) — 本文の横の列に置き、画面上端から 16px の位置で追従させる。列の幅は 768px 以上 240px / 1024px 以上 280px
    - 器 — 面 `{color.surface.default}` / 枠 `{border.width.thin}` × `{color.border.subtle}` / 角丸 `{toc.panelRadius}` (16px) / 内側 `{toc.panelPadding}` (20px) / 影は 🚧 未定義 (実装は `shadow.md` を参照)
    - 見出し — `{font.heading.family}` / `{toc.titleFontSize}` (16px) + 700 + 行間 `{font.heading.lineHeight}` (1.3) + `{color.text.strong}` / 一覧との間隔 `{toc.titleGap}` (12px)
    - 一覧 — 器の中で一覧だけをスクロールさせる。項目の上端に `{border.width.thin}` × `{color.border.subtle}` (最後の項目は下端にも)
    - 項目 — 番号 (「1.」・`{color.text.mutedStrong}`・数字の幅を揃える) + 節名。上下と左 `{toc.linkPadding}` (12px)・番号と節名の間隔 `{toc.linkPadding}` (12px) / `{toc.linkFontSize}` (14px) + 行間 1.8 + `{color.text.body}`
  - 目次バー (768px 未満) — 画面下端に追従する押す要素。目次を `Modal` (form = sheet) で開く
    - 最小の高さ `{size.tapTarget.open}` / 上下 `{toc.barPaddingBlock}` (12px)・左右 `{toc.barPaddingInline}` (16px)・下端は `safe-area` の余白を足す / 面 `{color.surface.default}` / 上端 `{border.width.thin}` × `{color.border.subtle}` / 影は 🚧 未定義 (実装は `shadow.md` を参照) / 重なり `{elevation.sticky}`
    - 文字 `{toc.barFontSize}` (18px) + 700 + `{color.text.strong}`。アイコンは右端に置く
- 状態:
  - 現在地 — 項目の面 `{color.surface.subtle}` + 左端に `{toc.currentIndicatorWidth}` (2px) × `{color.brand.primary}` の線 / 節名 700 + `{color.text.strong}` / 番号 `{color.brand.primary}`
  - hover — 節名 `{color.text.linkHover}` (リンクの規則・共通事項)
- Do / Don't:
  - Do: 現在地の項目に `aria-current="location"` を付ける
  - Do: 目次を `nav` で組み、アクセシブルネーム (「目次」) を付ける
  - Do: 目次バーは `aria-haspopup="dialog"`・`aria-expanded`・`aria-controls` で開く先を示す
  - Don't: 現在地を色だけで示さない (面・線・太さを併せる)
- 関連トークン: `{toc.panelPadding}` / `{toc.panelRadius}` / `{toc.titleFontSize}` / `{toc.titleGap}` / `{toc.linkFontSize}` / `{toc.linkPadding}` / `{toc.currentIndicatorWidth}` / `{toc.barPaddingBlock}` / `{toc.barPaddingInline}` / `{toc.barFontSize}` / `{size.tapTarget.open}` / `{elevation.sticky}` / `{color.surface.default}` / `{color.surface.subtle}` / `{color.border.subtle}` / `{color.brand.primary}` / `{color.text.strong}` / `{color.text.body}` / `{color.text.mutedStrong}` / `{color.text.linkHover}` / `{font.heading.family}` / `{font.heading.lineHeight}`
- [事実] 本節の値は実装の `faq_s.scss` L252-490 と `filter_s_global.scss` L16-25 (目次の器 `.gf-panel`) による (FAQ 11 画面・実装は 1 系統)。列の幅 240px / 280px は幅ごとの値であり、トークン化していない
- [事実] 実装の目次バーの最小の高さは 48px を直接参照している。本節は区分 B (`{size.tapTarget.open}` = 48px / 1024px 以上 32px) を当てる。目次バーは 768px 未満にしか出ないため、実際の値は 48px で変わらない
- [事実] 実装が開くシートの最大の高さは 85% であり、`Modal` の sheet の最大高 (`90vh`・`design.md` §7.1) と異なる。本節はシートの意匠を `Modal` に委ねる
- 未確定事項: 影 (🚧 未定義・follow-up #13)

## ErrorPage

- ステータス: Draft
- 用途: 404・500 等で**ページを表示できない**ことを告げ、戻り先を示す共通のエラー画面
- 種別 (`kind`): アイコンの色 `error` / `muted`。variant 語彙 (GOV-0002) への追加ではない別軸である
- 構成:
  - 地 — 面 `{color.surface.subtle}` / 最小の高さ 512px / 上 `{errorPage.pagePaddingTop}` (40px)・下 `{errorPage.pagePaddingBottom}` (64px) / 中央寄せの器 (幅 sm = 975px・`design.md` §4。左右余白は同 §4.1)
  - カード — 面 `{color.surface.default}` / 角丸 `{errorPage.cardRadius}` (16px) / 上下 `{errorPage.cardPaddingBlock}` (64px)・左右 `{errorPage.cardPaddingInline}` (24px) / 中央揃え / 要素の間隔 `{errorPage.cardGap}` (16px)
  - アイコン — `{errorPage.iconSize}` (32px)。`error` = `{color.state.error}` / `muted` = `{color.text.mutedStrong}`
  - 見出し (`h1`) — `{font.heading.family}` / 1024px 未満 32px・1024px 以上 `{font.heading.h1Size}` (40px) / 700 / 行間 1.3 / `{color.text.strong}`
  - 本文 — `{font.body.size}` (16px) + 行間 1.8 + `{color.text.body}` / 最大幅 448px / 段落の間隔は本文の 1 行ぶん
  - 操作 — `Button` (`primary`。副の操作は `tertiary`。実装の副の操作はいずれも「〜へ戻る」である)。副の操作があるときは縦に積み、幅いっぱい (最大 20rem) とする
  - 補助リンク — 最小の高さ `{size.tapTarget.commit}` (**区分 A** 48px / 1024px 以上 40px。実装は幅を問わず 48px の固定) / 14px / `{color.text.link}` + 下線
  - エラーコード — `{errorPage.codeFontSize}` (12px) + `{color.text.mutedStrong}`
- 状態: なし
- Do / Don't:
  - Do: カードに `role="alert"` を付ける。アイコンは `aria-hidden` とする
  - Do: 見出しで状況を、本文で利用者にできることを書く
  - Don't: エラーコードだけで状況を伝えない
- 関連トークン: `{errorPage.pagePaddingTop}` / `{errorPage.pagePaddingBottom}` / `{errorPage.cardRadius}` / `{errorPage.cardPaddingBlock}` / `{errorPage.cardPaddingInline}` / `{errorPage.cardGap}` / `{errorPage.iconSize}` / `{errorPage.codeFontSize}` / `{size.tapTarget.commit}` / `{font.heading.h1Size}` / `{color.surface.subtle}` / `{color.surface.default}` / `{color.state.error}` / `{color.text.mutedStrong}` / `{color.text.strong}` / `{color.text.body}` / `{color.text.link}`
- [事実] 本節の値は実装の `err_s_global.scss` L25-247 と `Element/Member_s/_error_card.ctp` による (実装は 1 系統)。国内レンタカーの共通エラー画面は同じ実装を移植している (実装側の Owner 決定 OD-32 による。本 Repository に同決定の記録は無い)
- [事実] 実装の `secondary` ボタンは枠 `{color.border.default}` (#CCCCCC・白面上 1.61:1) を持ち、[../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) の役割 4 (3:1) に届かない。本書では副の操作の「戻る」に `Button.tertiary` (枠 `#8E8E8E`・白面上 3.28:1) を用いる (Task 009-88)。本節は操作の意匠を `Button` に委ねる
- 未確定事項: 最小の高さ 512px・本文の最大幅 448px・副の操作の最大幅 20rem の扱い (実装は spacing の倍数・rem で書いており、トークン化していない)

## SummaryBar

- ステータス: Draft
- 用途: 予約入力で、画面下端に**施設名・条件・支払予定額**を出し続け、押すと予約内容のシートを開く帯 (予約内容バー)
- バリアント: なし
- 構成:
  - 器 — 画面下端に固定 / 重なり `{elevation.sticky}` / 最小の高さ `{size.tapTarget.open}` (**区分 B 開くだけ**。実装は最小の高さを指定せず、内容の高さで下限を上回る) / 上下 `{summaryBar.paddingBlock}` (12px。下端は `safe-area` の余白を足す)・左右 `{summaryBar.paddingInline}` (16px) / 要素の間隔 `{summaryBar.gap}` (12px) / 面 `{color.surface.default}` / 上端 `{border.width.thin}` × `{color.border.subtle}` / 影は 🚧 未定義 (実装は `shadow.md` を参照)
  - 施設名 — `{summaryBar.titleFontSize}` (16px) + 700 + 行間 `{font.heading.lineHeight}` (1.3) + `{color.text.strong}` / 長い語は途中で折り返す
  - 条件 (日付・泊数・室数・人数) — `{summaryBar.subFontSize}` (14px) + `{color.text.mutedStrong}` / 施設名との間隔 `{summaryBar.innerGap}` (4px)
  - 料金 — 右寄せ。見出し (「支払予定額」) `{summaryBar.priceLabelFontSize}` (12px) + `{color.text.mutedStrong}` / 数字 `{summaryBar.priceFontSize}` (18px) + 700 + `{color.text.body}` / 単位 (円) `{summaryBar.priceUnitFontSize}` (12px) + 400
  - 開く印 — 一辺 `{summaryBar.chevronSize}` (12px) の上向きの印 × `{color.text.mutedStrong}`。装飾として `aria-hidden`
  - バーと本文が重ならないよう、本文の下端にバーの高さぶんの余白を足す
- 状態: 開いている / 閉じている (シート)。focus = `{color.focus.ring}` outline / hover 🚧 暫定
- Do / Don't:
  - Do: バー全体を 1 つの `button` とし、`aria-expanded` と `aria-controls` (開くシート) を付ける
  - Don't: 本文の下端の余白を固定値にしない (バーの高さは内容で変わる)
- 関連トークン: `{size.tapTarget.open}` / `{summaryBar.paddingBlock}` / `{summaryBar.paddingInline}` / `{summaryBar.gap}` / `{summaryBar.innerGap}` / `{summaryBar.titleFontSize}` / `{summaryBar.subFontSize}` / `{summaryBar.priceLabelFontSize}` / `{summaryBar.priceFontSize}` / `{summaryBar.priceUnitFontSize}` / `{summaryBar.chevronSize}` / `{elevation.sticky}` / `{color.surface.default}` / `{color.border.subtle}` / `{color.text.strong}` / `{color.text.body}` / `{color.text.mutedStrong}` / `{font.heading.lineHeight}` / `{color.focus.ring}`
- [事実] 本節の値は実装の `yarn_project/src/assets_s/css/reserve.scss` L663-730 (`.sumbar`・2026-09-24) と `MemberReserve/index.ctp` L262-272 による (実装は 1 系統)
- [事実] 実装の値のうち既存の段に無いものを、最寄りの段へ丸めた (§46 V-5) — 上下余白 10px → 12px (8px と 12px の中間のため大きい側)、施設名と条件の間隔 2px → 4px (0 と 4px の中間のため大きい側)、開く印 10px → 12px (8px と 12px の中間のため大きい側)、料金の見出し 11px → 12px (文字の最小の段が 12px)、単位のウェイト 500 → 400 (400 との差 100・700 との差 200)
- [事実] 画面上端に貼り付く `StickyBar` とは別の部品である (位置・中身・押した結果が異なる)
- 未確定事項: 出す幅の条件 (実装の CSS では確かめられなかった) / 影の実値

## DescriptionList

- ステータス: Draft
- 用途: 予約確認のような画面で、**項目名と値の対**を並べる
- バリアント: なし
- 構成:
  - 組どうしの間隔 `{descriptionList.itemGap}` (16px)
  - 640px 未満 — 項目名の下に値を置く。間隔 `{descriptionList.rowGap}` (4px)
  - 640px 以上 — 項目名の列 (9em) と値の列を横に並べる。横の間隔 `{descriptionList.columnGap}` (24px)
  - 項目名 — `{descriptionList.termFontSize}` (14px) + 400 + 行間 1.8 + `{color.text.mutedStrong}`
  - 値 — `{font.body.size}` (16px) + 行間 1.8 + `{color.text.strong}` / 長い語は途中で折り返す
- 状態: なし
- Do / Don't:
  - Do: `dl` / `dt` / `dd` で組む
  - Don't: 表 (`Table`) の見た目で組まない。罫と面を持たない
- 関連トークン: `{descriptionList.itemGap}` / `{descriptionList.rowGap}` / `{descriptionList.columnGap}` / `{descriptionList.termFontSize}` / `{font.body.size}` / `{color.text.mutedStrong}` / `{color.text.strong}`
- [事実] 本節の値は実装の `yarn_project/src/assets_s/css/reserve_confirm.scss` L155-195 (予約確認・2026-09-24) による。項目名の列の幅 9em は文字数に基づく値であり、トークン化していない
- [事実] 宿泊施設の方へ (加盟案内) のページの定義リスト (`note_s.scss` L319-332・`.nt-dl`・`MemberNote/forfacility.ctp`・2026-09-24 22:52) は更新が新しいが、文書の本文を面の器 (`.nt-box`) に入れて示すものであり、フォームの確認に用いる本節とは役割が異なると判断して比較から外した。認証 (`.ga-auth__summary-*`・09-23)・問い合わせ (`.iq-summary`)・資料請求 (`.frc-summary`)・法人向け (`.sl-summary`) は最終更新が前である ([../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §46)
- [事実] 実装は `table` 要素を組み替えてこの見た目にしている。本節の Do は `dl` を定める

## CompletionPanel

- ステータス: Draft
- 用途: 予約・問い合わせ・加盟申請の**完了**を告げ、次の手順と戻り先を示す (問い合わせ・加盟申請への適用は `design.md` §4.4・Web部責任者 2026-11-12・[../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §49 Y-6。認証の完了画面は本部品ではない)
- バリアント: なし
- 構成:
  - 器 — 面 `{color.surface.default}` / 角丸 `{radius.card}` 🚧 / 最大幅 640px で中央に置く / 上下 `{completion.paddingBlock}` (64px)・左右 `{completion.paddingInline}` (24px)。768px 未満は上下 40px・左右 16px / 中央揃え / 要素の間隔 `{completion.gap}` (20px)
  - 完了の印 — 直径 `{completion.markSize}` (64px) の円 / 面 `{color.scheme.main.tint}` / チェックのアイコン `{completion.markIconSize}` (24px) × `{color.action.primary.bg}` / 装飾として `aria-hidden`
  - 小見出し — 12px + 700 + `{color.text.mutedStrong}` (字間 0.08em)
  - 見出し (`h1`) — `{font.heading.family}` / 1024px 未満 32px・1024px 以上 `{font.heading.h1Size}` (40px) / 700 / 行間 1.3 / `{color.text.strong}`
  - 本文 — 16px + 行間 1.8 + `{color.text.body}`
  - 次の手順 — 番号付きの一覧。最大幅 448px・左寄せ / 手順どうしの間隔 `{completion.stepGap}` (16px) / 番号と本文の間隔 `{completion.stepInnerGap}` (12px)
    - 番号 — 直径 `{completion.stepNumberSize}` (24px) の円 / 面 `{color.action.primary.bg}` + 数字 `{color.action.primary.text}` / `{completion.stepNumberFontSize}` (14px) + 700
    - 手順名 — 16px + 700 + `{color.text.strong}` / 説明 — 14px + `{color.text.mutedStrong}`
  - 操作 — `Button` (主の操作は `primary`。副の操作は誘導なら `secondary`、「戻る」など誘導でなければ `tertiary`)。最大幅 448px / 間隔 12px / 640px 未満は縦に積み、640px 以上は横に並べて主の操作を右に置く
- 状態: なし
- Do / Don't:
  - Do: 完了したことを見出しの文で伝える。印だけで伝えない
  - Do: 手順は `ol` で組む
- 関連トークン: `{completion.paddingBlock}` / `{completion.paddingInline}` / `{completion.gap}` / `{completion.markSize}` / `{completion.markIconSize}` / `{completion.stepGap}` / `{completion.stepInnerGap}` / `{completion.stepNumberSize}` / `{completion.stepNumberFontSize}` / `{color.surface.default}` / `{color.scheme.main.tint}` / `{color.action.primary.bg}` / `{color.action.primary.text}` / `{color.text.*}` / `{font.heading.*}` / `{radius.card}` 🚧
- [事実] 本節の値は実装の `yarn_project/src/assets_s/css/booking_complete.scss` L13-190 と `MemberReserve/done.ctp` による (予約完了・2026-09-18)。認証系の完了カード (`auth_s_global.scss` `.ga-auth__card--done`・2026-09-23 / `--flow-done`・2026-09-23 / `.ga-auth__done-notes`・2026-09-24) は更新が新しいが、完了の印も次の手順の一覧も持たない文とボタンだけのカードであり、本節 (完了の印・次の手順・戻り先) とは部品の役割が異なると判断して比較から外した。問い合わせ (`.iq-done`・完了の印あり・2026-09-14)・資料請求 (`.frc-done`・09-15)・法人向け (`.sl-done`・09-11) は最終更新が前である。写真付きの登録完了 (`.ga-auth--photo-done`・09-24) と会員登録の完了 (`register.scss` `.ga-auth--register-done`・09-23) も、完了の印と手順の一覧を持たないため同じ理由で比較から外した
- [事実] 器の最大幅 640px・手順と操作の最大幅 448px は spacing の倍数であり、トークン化していない
- [事実] 実装の `secondary` ボタンは枠 `{color.border.default}` (白面上 1.61:1) を持つ。本節は操作の意匠を `Button` に委ね、枠は `Button` の各バリアントの定義に従う (`ErrorPage` と同じ扱い)
- 未確定事項: 手順が 3 以上の場合の並び

## 変更履歴

| 日付 | 変更内容 | 変更者 |
| --- | --- | --- |
| 2026-07-09 | 0.3.0-draft: 独立DS再構築。GOV-0002 (variant 語彙)・TVL-0006 (FA6)・TVL-0007 (drawer統一)・TVL-0001〜0003 (rem/4px/テキスト2段) を反映 | Claude Design (Builder) |
| 2026-07-28 | Task 009-28R: Modal / Overlay 節の `TVL-0007` への参照・委任表現を補正 (3 箇所)。①実装基盤 = 「drawer に全面統一 (TVL-0007)」を「最終的に drawer へ全面統一」へ改め、現在の方針根拠が `governance/owner-decisions.md` §11 (2026-07-27, Web部責任者の現在判断・**travel 限定**) であることと、`TVL-0007` は ADR 正本が Repository 内に不在で historical provenance 未確認のため現存する正本・現在の仕様根拠として扱わないことを明記。あわせて「移行期間限定」を「移行期間中は併存」へ改め、現在判断の内容と一致させた。②「移行ロードマップは TVL-0007 参照」という**存在しない委任先にロードマップが存在すると読める表現を削除**し、移行対象・順序・期限・完了条件・具体的ロードマップがいずれも未決であること、決定する場合は外部実装 Repository の実査が先行することへ補正。③未確定事項 = 「既存 centered dialog の移行対象・順序 (TVL-0007 で管理)」を、移行対象・順序・期限・完了条件が未決であり `TVL-0007` で管理されているとは認定しない旨へ補正。**現行仕様そのものは不変** (最終的な drawer への統一・新規は drawer で実装・centered dialog の deprecated・移行期間中の併存・第3の Modal 実装基盤を導入しないはいずれも維持)。判断日 (2026-07-27) と本反映日 (2026-07-28) は別の事象として区別している。本工程の影響度 = **高** (判定者 = Web部責任者、判定日 = 2026-07-28、本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。Modal / Overlay 節の 用途・ステータス・状態 (`{motion.transition.*}` 🚧)・Do (`{elevation.overlay}` / `{elevation.modal}`)・Don't (第3のモーダル基盤を導入しない)、他 Component の仕様、token の値・参照・`$status`・`$description`・`$note`、version・正式 Status、Modal の具体的なライブラリ・モジュール・DOM 構造、open／close・focus・scroll lock・backdrop・dismiss 等の具体挙動、rental-car / inbound の成果物は不変。3DS 横断 Q9 の未決状態・`TVL-0007` の historical provenance 未確認・`alignment-blocking-facts-resolution-plan.md` §8L の R-D 分類は変更していない。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-07-29 | Task 009-33: 共通事項にテキスト色 4 段 (`{color.text.strong}` / `{color.text.body}` / `{color.text.mutedStrong}` / `{color.text.muted}`) の使用ルールを [事実] として 1 行追加した。判読性を必要とする補助情報 (補助価格・税/人数/泊数等の価格条件注記・割引前価格・購買判断や内容理解に必要な補足条件) は `{color.text.mutedStrong}` (#616161・白背景 ≈6.2:1) を使用し、`{color.text.muted}` (#9e9e9e・白背景 ≈2.7:1) は通常テキストに求められる 4.5:1 に達しないため判読性を要する情報には用いない。適用規格・達成レベルの正式確定・適合判定・適合宣言は本書では行わない。PriceTag の構成行を「補助価格・価格条件注記 (税・人数・泊数等)・割引前価格」へ改め文字色を `{color.text.mutedStrong}` へ変更し、Do 1 行・Don't 1 行・関連トークン行を追加した。**不変**: Button / Input / SearchForm / Card / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、PriceTag の用途・ステータス・数字と「円」の構成・「円」weight 600 の未確定事項、Breadcrumb 現在地の `{color.text.muted}`、トークンの値・参照先・`$status`、primitive の色値、version 表記、UI 構造・Component API・DOM 構造、rental-car / inbound の成果物。影響度は**未取得** (判定主体 = Web部責任者の都度判断 = [../../../governance/review-approval-rules.md](../../../governance/review-approval-rules.md) §8)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-07-29 | Task 009-34: **共通事項に 5 行追加**した。①テキスト 4 段は明色面用であり inverse 面は `{color.text.inverse}` (主要文字) / `{color.text.inverseMuted}` (補助情報) の 2 段を使うこと (`{color.text.inverseMuted}` を明色面へ・`{color.text.mutedStrong}` を inverse 面へ使用しない) ②面と文字色の組み合わせ条件 (campaign accent を面として使用できるのは (a) 24px 以上または (b) 20px 以上かつ bold・ウェイトの境界は bold = 700 以上／通常ウェイト = 700 未満・scheme inverse 面は main `#C8912C` / sub `#C8B12C` を個別に扱う) は `design.md` §2.1 が正であり `{color.text.onAccent}` の存在を理由にコントラスト確認を省略しないこと ③背景文脈は明示的な tone / variant として選択し、背景色検知による自動反転・内部固定色のみでの複数背景対応・primitive 直接参照・任意 HEX 指定・global token のローカル再束縛を採らないこと ④角丸の用途トークン 3 系統 (`{radius.action}` / `{radius.card}` / `{radius.badge}`) と非操作ラベルへ pill を使わないこと・操作可能なバッジは action 系として扱うこと ⑤割引率の表記規則は `design.md` §8.1 が正であること。**Card (ResultCard)** に `Card.slot.badge` の規則を追加した — 角丸 `{radius.badge}` 🚧、面と文字色の文字サイズ・ウェイト分岐 ((a) 24px 以上 (ウェイトを問わない) または (b) 20px 以上かつ bold = `{color.accent.campaign}` 面 + `{color.text.onAccent}`／それ以外 = (i) 20px 未満のすべてと (ii) 20px 以上 24px 未満かつ通常ウェイトを含み、campaign accent を面として使わず既定は `{color.surface.inverse}` 面 + `{color.text.inverse}`)、Do 2 行 (割引率表記は `design.md` §8.1 に従い表示成立条件を満たさない場合はラベル自体を表示しない・色のみで伝えない)、Don't 4 行 ((a) (b) を満たさない文字への白文字・縁取り/影による代替・評価色の販促流用・操作可能なバッジを badge のまま扱うこと)。関連トークン行・未確定事項行も更新した。**PriceTag に tone (背景文脈) を追加**した — `default` (明色面) / `inverse` (inverse 面) の 2 値、要素 3 種 (主要価格・補助価格/価格条件注記/割引前価格・その他の本文) × tone 2 値の対応表、対応する面の対応関係、Do 1 行 (inverse 面での tone 切替)、Don't 4 行 (inverse 面へ `{color.text.mutedStrong}`・明色面へ `{color.text.inverseMuted}`・primitive 直接参照/任意 HEX/ローカル再束縛・背景色検知による自動反転と内部固定色のみでの対応)、関連トークン行、未確定事項 2 件 (tone の実装 API 名・`{color.surface.inverse}` 以外の暗色面での適用可否)。構成行 2 件の文字色指定を tone 別 (下表) 参照へ改め、既存 Do 1 行の冒頭に「明色面では」の限定を補った。`tone` は variant 語彙 (GOV-0002) とは別軸であり variant 語彙への追加ではない。実装 API 名 (prop 名) は未確定として扱う。**不変**: Button / Input / SearchForm / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、Card のスロット責務名・バリアント・既存 Do/Don't、PriceTag の用途・ステータス・数字と「円」の構成・「円」weight 600 の未確定事項・既存 Do 1 行と Don't 2 行、共通事項の既存 6 行、token の値・参照先・`$status`、primitive の色値、version 表記。**作成していないもの**: 新規 Component (badge は既存の `Card.slot.badge` の規則として記載)、画面制作側の JSX / CSS / 生成バンドルの変更、価格算出ロジック。適用規格・達成レベルの正式確定・適合判定・適合宣言は本書では行わない。影響度は**未取得** (判定主体 = Web部責任者の都度判断 = [../../../governance/review-approval-rules.md](../../../governance/review-approval-rules.md) §8)。改訂着手の設計承認は取得していない (同 §9・§20)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-07-29 | Task 009-35: **共通事項に 3 行追加**した。①見出しは文書レベル (h1〜h6) と Component で同一トークン群 `{font.heading.*}` を共用し、割当 (h1 2.5rem / h2 2rem / h3 1.5rem / h4 1.25rem / h5 1.125rem / h6 1rem・ウェイト `{font.heading.weight}` 700・行間 `{font.heading.lineHeight}` 1.3) は `design.md` §3.1 が正であること、Component が既定から外れる値を必要とする場合は当該 Component の項へ明示記載すること (暗黙の上書きを認めない)、明朝 `{font.display.family}` は明示的に選択する書体であり見出しの既定ではないこと。②リンクは色に加え状態ごとの文字色 (hover = `{color.text.linkHover}` / active = `{color.text.linkActive}` / visited = 専用色なしで `{color.text.link}` 維持 / focus = `{color.focus.ring}` outline) を使用し、文中リンクには下線を付し hover で下線を外さないこと、standalone なリンク (カード全体リンク・ナビゲーション項目・パンくず) への下線の既定は未判定で状態ごとの文字色は対象を限定しないこと、リンクの状態表現に `opacity` を用いず共通事項の暫定参照から除外していること。③プレースホルダ文字色は `{color.text.placeholder}` (#616161・≈6.2:1) を使用し `{color.text.muted}` (#9e9e9e・≈2.7:1) を流用しないこと、必須項目・ラベル・エラーメッセージ・入力形式の説明の代替に用いないこと。**共通事項の既存 1 行を改訂**した — 「全 Component の hover は opacity 変化 (≈0.85) を暫定参照とし `🚧 暫定` を付す」に**リンクの hover を対象外とする除外を追記**し (リンクは `design.md` §2.2 の色変更を用い確定値のため `🚧 暫定` を付さない)、あわせて `follow-up #4` の範囲との対応を保った。**Button** の hover 行に、`Button.text` は文字色に `{color.text.link}` を用いるがその hover を `{color.text.linkHover}` と同一視せずボタンの hover は共通事項の暫定参照に従う旨 (hover 以外の状態一式は `follow-up #4` で未取得) を追記し、同行の `follow-up #4` の位置を hover から hover 以外の状態一式へ改めた。**Input** に構成行 (入力値 `{color.text.body}` / プレースホルダ `{color.text.placeholder}`) を追加し、Do 1 行・Don't 1 行を追加、関連トークン行を `color.text.*` から `color.text.body` / `color.text.placeholder` へ具体化した。**Breadcrumb** にリンク部分の状態ごとの文字色の行と未確定事項 1 行 (パンくずのリンクへ下線の既定を及ぼすかは未判定 = standalone 側) を追加した。**不変**: 共通事項の他の既存行、SearchForm / Card / PriceTag / ReviewStars / Header / Footer / Modal の仕様、Button のバリアント・Do / Don't・関連トークン・未確定事項・active / disabled / loading / focus の記述、Input のステータス・用途・バリアント・状態 (error / focus / disabled / success の 🚧)・未確定事項 (`follow-up #2`)、Breadcrumb の構成・Do、`{color.text.link}` / `{color.text.muted}` / `{font.heading.family}` / `{font.heading.h2Size}` の値・参照先・`$status`、primitive の値、version 表記、UI 構造・Component API・DOM 構造、rental-car / inbound の成果物。**行っていないもの**: 状態固定リスト (命名規則§2) への追加、variant 語彙 (GOV-0002) への追加、新規 primitive の追加、reset / base 層の CSS 実装方針の策定、実装ファイルの変更。影響度は**未取得** (判定主体 = Web部責任者の都度判断 = [../../../governance/review-approval-rules.md](../../../governance/review-approval-rules.md) §8)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-08-03 | Task 009-38: `Card.slot.badge` に割引ラベルの面色 (c1・Web部責任者判断 2026-08-03) を追記。**scheme 逆色面**は 面 `{color.scheme.main.inverse}` (#C8912C・副色文脈は `{color.scheme.sub.inverse}` #C8B12C) + 文字 `{color.text.strong}` に固定 (main 5.78:1 / sub 7.50:1・白文字 2.78:1 / 2.15:1 は使用しない・評価色 `{color.icon.rating}` トークンを面へ流用しない)。**小サイズ (例 12px) の accent 淡色面 (b2)** は Web部責任者が新設方向を選択済みだが accent 淡色段の実色値が未取得のため未追加で、取得までは 12px は既定 (neutral dark 面) を用いる旨を追記 (正本 = `governance/owner-decisions.md` §13・`design.md` §2.1)。関連トークン行に `{color.scheme.main.inverse}` / `{color.scheme.sub.inverse}` / `{color.text.strong}` を追加。**不変**: Button / Input / SearchForm / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、共通事項、`Card.slot.badge` の既存の角丸・(a)(b) 分岐・既定の neutral dark 面・Do / Don't、token の値・参照先・`$status`・version、primitive の色値、rental-car / inbound の成果物。**追加していないもの**: 新規 primitive・新規 semantic 用途トークン・単体 Component。引用したコントラスト比は `design.md` §2.1 の表と一致 (main 5.78:1 / sub 7.50:1)。影響度 = **高** (判定者 = Web部責任者、判定日 = 2026-08-03、本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-08-03 | Task 009-39: 依頼元 (2026-08-03) の依頼 D「Component の不足」に対応 (受理と分類のみ)。共通事項の未着手 Component 一覧に Pagination / Badge (単体) / Stepper / Empty state を追加 (依頼 D で受理・Tabs / Select は従来から記載済み・各 Component の実体データ/実装実査の有無は個別)。共通事項に **Badge (単体) Component の切り出し境界** (定義済みの `Card.slot.badge` と単体 Component の追加範囲 = Card 外配置・サイズ段階・操作可能時 = action 系 を分離・既存の境界は再定義しない) と、依頼 D の新規 Component の**定義工程への着手が Web部責任者判断 2026-08-03 で可** (改訂着手の可否のみ・正本 = owner-decisions.md §15・Work Order 6 の 12 候補とは別) である旨を [事実] として追加。**Card (ResultCard) の未確定事項に D-8** (1 施設に複数の料金選択肢を並べる横並び構成が 8 スロット構造で表現できるか・既存の実px/8スロット対応付けとは別論点) を 1 件追加。**不変**: Button / Input / SearchForm / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、Card のスロット責務名・バリアント・既存 Do/Don't・既存の未確定事項、共通事項の他の既存行、token の値・参照先・`$status`・version、primitive の色値、rental-car / inbound の成果物。**新設していないもの**: Component 仕様・variant 語彙 (GOV-0002)・状態固定リスト (命名規則§2)・新規 primitive/semantic トークン。影響度 = **低** (判定者 = Web部責任者、判定日 = 2026-08-03、本件について明示取得。必要レビュー主体 = Web部レビュー担当者)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-08-03 | Task 009-40: 依頼元 (2026-08-03) の依頼 E-5「繰り返し要素内の CTA」に対応 (Web部責任者判断)。**Button の Do「1 画面の主 CTA は `primary` 1 つに絞る」を撤回**し、CTA の優先度は `primary` / `secondary` / `ghost` / `text` の強弱階層で表現すること・**主 CTA の個数制約は設けない**こと・繰り返し要素 (検索結果カード等) 内で各項目が `primary` を持つことを妨げないこと (正本 = `governance/owner-decisions.md` §16) へ改めた。**不変**: Button の他の Do / Don't・バリアント・状態・関連トークン・未確定事項、Input / SearchForm / Card / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、共通事項、token の値・参照先・`$status`・version、primitive の色値、rental-car / inbound の成果物。**新設していないもの**: variant 語彙 (GOV-0002)・状態固定リスト・新規 primitive/semantic トークン。影響度 = **高** (判定者 = Web部責任者、判定日 = 2026-08-03、本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-08-03 | Task 009-36: 依頼元の依頼 D-6 に対応し Modal / Overlay 節に表示形態 (form) を追加。form = drawer (既定) / sheet / popover の 3 値 (`design.md` §7.1 が正)・実装基盤は drawer 単一を維持し第3の Modal 実装基盤を導入しない (popover は同一基盤上の表示形態で第3基盤に当たらない = governance/owner-decisions.md §17)・form は variant 語彙とは別軸・配置 (sheet = 下端貼付き全幅・上端2隅 `{radius.overlay}` / popover = 基準要素起点で下方余地なしなら上反転・基準要素が必要 / drawer 不変)・切替 (`{breakpoint.lg}` 1024px 未満 = sheet / 以上 = popover)・backdrop `{color.overlay.backdrop}` を 3 形態共通・実装 API 名は未確定 を追記。Do に「form は明示的に選択する (自動切替しない)」を追加。関連トークン行 (`{elevation.overlay}` / `{elevation.modal}` / `{radius.overlay}` / `{color.overlay.backdrop}` / `{motion.transition.*}` / `{shadow.*}`) と未確定事項 (sheet 最大高・popover 幅段階・form の a11y = §8K 下流課題・最小タップ領域 44px は追加せず) を追記。**共通事項**の角丸を 3→4 系統へ (`{radius.overlay}` 追加)。**不変**: Modal の既存記述 (drawer 統一・centered dialog deprecated・移行未決・第3基盤を導入しない Don't)、他 Component の仕様、共通事項の他の行、token の値・参照先・`$status`・version、rental-car / inbound の成果物。**新設していないもの**: variant 語彙 (GOV-0002)・状態固定リスト・Modal の具体的ライブラリ / DOM 構造 / open・close / focus / scroll lock / dismiss 等の挙動。影響度 = **高** (判定者 = Web部責任者、判定日 = 2026-08-03、本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-08-04 | Task 009-43: 依頼元 (2026-08-04・依頼A + 判断点7) に対応 (受理と分類)。**Card の未確定事項に 1 件追加**した — 会員限定 (有料会員限定) ラベルをカテゴリラベルと区別するか (🚧 区別する方向・手段 = 面色使い分け 基本 neutral / 特集 accent / 例外 inverse・既存トークンの範囲に限定・実定義は別 Task・正本 = `governance/owner-decisions.md` §19・面色成立は `design.md` §2.1 と Task 009-44 に重なる)。**不変**: `Card.slot.badge` の規範規則 (角丸・(a)(b) 分岐・面色・Do / Don't)、Card のスロット責務名・バリアント・既存 Do/Don't・既存の未確定事項、Button / Input / SearchForm / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、共通事項、token の値・参照先・`$status`・version (`color.text.onAccent` は既 `bound`)、primitive の色値、rental-car / inbound の成果物。**新設・変更していないもの**: 会員限定ラベルの用途トークン・区別規則の実定義・新色値/新面色用途・variant 語彙 (GOV-0002)・状態固定リスト。影響度 = **低** (判定者 = Web部責任者、判定日 = 2026-08-04、本件について明示取得。必要レビュー主体 = Web部レビュー担当者)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-08-04 | Task 009-44: 依頼元 (2026-08-04・依頼B + 判断点2/4) に対応 (受理と分類)。**Card の未確定事項に 1 件追加**した — バッジ/ラベルの白文字非準拠 (割引率 `#C8912C` 面/白・小サイズ campaign accent 面/白) の扱い (🚧 現行の面色規則に不適合・非操作の点的ラベル + campaign accent/scheme 逆色面 に限り白文字を例外許容する方向・AA 未達明示・実規則化は別 Task・現行規則は維持・正本 = `governance/owner-decisions.md` §20)。**不変**: `Card.slot.badge` の規範規則 (角丸・(a)(b) 分岐・**逆色面 `{color.text.strong}` 固定・白文字を使用しない**・(i)(ii) に campaign accent を面として使わない・Do / Don't)、Card の他のスロット責務名・バリアント・既存 Do/Don't・既存の未確定事項、Button / Input / SearchForm / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、共通事項、token の値・参照先・`$status`・version、primitive の色値、rental-car / inbound の成果物。**新設・変更していないもの**: 面色・コントラスト規則の実緩和・例外条項の実追加・新色値/新面色用途・variant 語彙 (GOV-0002)・状態固定リスト。影響度 = **低** (判定者 = Web部責任者、判定日 = 2026-08-04、本件について明示取得。必要レビュー主体 = Web部レビュー担当者)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-08-04 | Task 009-45: 依頼元 (2026-08-04・判断点5 + DS-REQUEST「割引率の表記規則 (§8.1)」) に対応 (受理と分類)。**Card の未確定事項に 1 件追加**した — 割引率の表記の基本形が §8.1 で `-NN%` → `NN%OFF` へ変更される方向 (🚧 Task 009-45・Web部責任者判断 2026-08-04・§8.1 本体の実改訂は別 Task・正本 = `governance/owner-decisions.md` §21)。本 Card の §8.1 参照 (`Card.slot.badge` Do・共通事項の割引率表記) は §8.1 実改訂時に整合予定・現時点では未改訂。**不変**: `Card.slot.badge` の Do「割引率の表記は `design.md` §8.1 に従う (`-NN%`)」・共通事項の割引率表記行 (`-NN%`)・その他の規範規則、Card の他のスロット責務名・バリアント・既存 Do/Don't・既存の未確定事項、Button / Input / SearchForm / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、共通事項の他の行、token の値・参照先・`$status`・version、primitive の色値、rental-car / inbound の成果物。**変更していないもの**: §8.1 の実改訂・割引率表記の `-NN%` 参照 (実改訂は別 Task)・variant 語彙 (GOV-0002)・状態固定リスト。影響度 = **高** (判定者 = Web部責任者、判定日 = 2026-08-04、本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-08-10 | Task 009-48/009-49/009-51/009-52/009-56 (ラベル・タグ定義シート A〜G の実装。009-56 = radius.badge の bound 反映・器の実px): **`Card.slot.badge` の (i)(ii) 代替を 2 択化** (① 既定 neutral dark 面 / ② accent 淡色面 `{color.accent.campaignTint}` + 濃色文字 `{color.accent.campaignInk}` = b2・🚧 仮色は実色値確定後に検証)。**逆色面に「非操作の点的ラベルに限る白文字の例外」**を追加 (逆色面/campaign accent 面 + 白文字・AA 未達明示・サイズ/ウェイト不問・`{color.label.discount}`)。**器 (寸法・2 サイズ)** を追加 (`{label.height/paddingInline/lineHeight/fontSize/numberSize/weight/radius}`・高さ sm20/md24・左右 8/12・文字 12/14・数字は 1 段上 14/16)。**ラベル種別と用途色**を追加 (A `label.discount` / B `membership.paid`🚧`/free` / D `tag.neutral` / E1 `label.stock` / C 据え置き / F 面なし行 / G pill 対象外)。角丸を `{radius.badge}` bound (4px) へ・§8.1 参照を `NN%OFF`・数字強調へ整合。共通事項の割引率表記行も `NN%OFF` へ。未確定事項の白文字非準拠/§8.1/会員種別/radius.badge を実装済み・bound へ更新。正本 = `governance/owner-decisions.md` §24。**不変**: Button / Input / SearchForm / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、Card のスロット責務名・バリアント・(a)(b) 分岐の境界、既存 Do/Don't、rental-car / inbound の成果物。トークンの実体追加は別 PR (semantic/primitive)。影響度 = **高** (判定者 = Web部責任者・判定日 2026-08-10・§24)。改訂着手の設計承認取得済み (§9・§20・§24)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-05 | Task 009-60: **`Card.slot.badge` の C カテゴリ・特集の用途色を確定**した ([Issue #162](https://github.com/tocoo/coocom-design-system/issues/162)・正本 = `governance/owner-decisions.md` §27・Web部責任者判断 2026-09-05)。**ラベル種別と用途色の C 行**を「仮決定 (accent の帰属未定) のため据え置き」から実定義へ置換 — **C カテゴリ・特集** = `{color.label.category}` (面 `{color.label.category.surface}` 白 #FFFFFF + 文字 `{color.label.category.text}` #212121 = ≈16.10:1 + アイコン `{color.label.category.icon}` campaign accent #E4572E)。**accent は面ではなくアイコン (点) として持つ** — accent を面として持つのは B 会員種別 (`{color.membership.paid}` = accent 淡色段) のみとする用途分離により、accent の帰属を確定した。器は sm (12px)・ウェイトは既存規則どおり `{label.weight.emphasis}` (700)・白面は (a) (b) 分岐に依存せず成立するため 12px でも (i) (ii) の代替 2 択を要しない旨を明記。**白文字例外条項の適用範囲を縮小** — 「逆色面または campaign accent 面 + 白文字を**非操作の点的ラベルに限り**許容」から「逆色面 + 白文字を **A 割引率ラベルに限り**許容」へ改め、campaign accent 面 + 白文字を例外から外し、(i) (ii) の白文字禁止と代替 2 択を例外なく維持することを明記した (A 以外の非操作ラベル = B / C / D / E と操作可能なバッジはいずれも対象外)。**関連トークン行**に `color.label.category` を追加。**未確定事項**の「C カテゴリの用途色は accent 帰属未定のため据え置き」を **実定義済み** ✅ へ更新し、派生する未定義事項 ❓ 1 件 (白面の C ラベルを白系の面の上に置く場合の分離手段 = 境界線の要否) を明記した。**不変**: `Card.slot.badge` の角丸 (`{label.radius}` = `{radius.badge}` 4px)・器 (`label.*` の高さ/余白/文字/数字サイズ/ウェイト)・A / B / D / E1 / F / G の用途色・(a) (b) 分岐の境界・(i) (ii) 代替 2 択 (① neutral dark 面 / ② accent 淡色面 b2)・割引ラベルの逆色面 `{color.text.strong}` 固定・b2 の 🚧 仮色の扱い・Do / Don't の各行、Card の他のスロット責務名・バリアント・既存 Do/Don't、Button / Input / SearchForm / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、共通事項、token の値・参照先・`$status`・version、primitive の色値、rental-car / inbound の成果物。**新設・変更していないもの**: 新規 Component・variant 語彙 (GOV-0002)・状態固定リスト・新しい色値 (`color.label.category` の 3 件はいずれも既存 semantic への参照)・白面 C ラベルの境界線の規定・placeholder の bound 昇格。改訂着手の設計承認取得済み (§9・§20・`governance/owner-decisions.md` §27-1)。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-05・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-05 | Task 009-60R (PR [#165](https://github.com/tocoo/coocom-design-system/pull/165) のコードレビュー指摘に対応): **未確定事項の「バッジ/ラベルの白文字非準拠」行を縮小後の範囲へ是正** — 同行は「非操作の点的ラベル + campaign accent/scheme 逆色面 に限る白文字例外」と Task 009-60 の縮小前のまま残っており、同じファイルの `Card.slot.badge` 例外条項 (「campaign accent 面 + 白文字は本例外に含めない」) と**矛盾していた**。用途 = **A 割引率ラベル**・面 = **scheme 逆色面**へ是正し、2026-09-05 の縮小の経緯を追記した (`design.md` §2.1 の同条項は「**A 割引率ラベルに限る白文字の例外**」へ改称・本書の引用 2 箇所を新見出し名へ更新)。**C 行に枠線の規則を追加** — 白系の面 (`{color.surface.default}` / `{color.surface.subtle}`) の上に置く場合にのみ `{color.label.category.border}` (= `{color.border.default}` `#CCCCCC`) を `{border.width.thin}` (1px) で引き、写真の上・有色面の上では引かない (Web部責任者判断 2026-09-05・正本 = `governance/owner-decisions.md` §27-3 ⓕ)。枠線は白面上 ≈1.61:1 で**非テキスト UI 要素の 3:1 に達しない**ことを明示する。未確定事項の「分離手段」を ❓ → ✅ **確定**へ更新し、**アイコンのサイズが未規定**であることを ❓ として残した (`iconSize.sm〜xl` の最小段 16px に対し器 sm は高さ 20px・文字 12px)。関連トークンに `color.label.category.border` / `color.border.default` / `color.surface.subtle` / `border.width.thin` を追加。**不変**: Button / Input / SearchForm / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、Card のスロット責務名・バリアント・(a) (b) 分岐の境界・(i) (ii) 代替 2 択、白文字例外の適用範囲そのもの、`color.label.category` の `surface` / `text` / `icon` の値と参照先、共通事項、version。**新設・変更していないもの**: 新規 Component・variant 語彙 (GOV-0002)・新しい色値 (`border` は既存 semantic への参照)・アイコンサイズの値・placeholder の bound 昇格。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-05。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-05 | Task 009-61 ([Issue #166](https://github.com/tocoo/coocom-design-system/issues/166)): `Card.slot.badge` の **C カテゴリ・特集のアイコンの未規定範囲に「字形」を加える是正**。「**アイコンのサイズは未規定**」および未確定事項の「残る未定義事項」の記述はいずれも対象を**サイズのみ**としていたが、字形 (どのアイコンを用いるか) も本書・`design.md` のいずれにも定めがない (`design.md` §6 はアイコン体系を Font Awesome 6 と定めるのみで、個々のラベルへの割当規則を持たない)。両箇所を「**字形とサイズ**」へ広げ、字形とサイズそれぞれについて未定義である根拠を分けて記した。正本の一覧は `design.md` 未確定事項の一覧 (同日 Task 009-61 で同旨の是正)。**不変**: C の用途色 (`{color.label.category}` の面・文字・アイコン・枠線)・accent の帰属 (面 = B 会員種別 / 点 = C 特集)・枠線の規則 (白系の面の上に置く場合のみ 1px)・器とウェイト (sm 12px・`{label.weight.emphasis}` 700)・A 割引率ラベルの白文字例外の範囲・他の未確定事項の各項。**作成・追加していないもの**: 字形の割当規則そのもの・アイコンサイズのトークン | Claude Code |
| 2026-09-07 | Task 009-62: **共通事項の見出し割当の記述を更新**した ([Issue #168](https://github.com/tocoo/coocom-design-system/issues/168)・正本 = `design.md` §3.1・`governance/owner-decisions.md` §28・Web部責任者判断 2026-09-07)。`{font.heading.*}` の割当を幅ごとの 2 組 (**`breakpoint.lg` 1024px 以上の既定** = h1 2.5rem / h2 2rem / h3 1.5rem / h4 1.25rem / **h5 1rem** / h6 1rem、**1024px 未満** = h1 2rem / h2 1.5rem / h3 1.25rem / h4〜h6 1rem) として記載し、段を移す境界が 1024px の 1 つのみであること、この表の範囲内での段下げは §3.1 の「既定から外れる」に該当せず都度の承認を要しないこと、文書レベルの見出しには実寸が 4 の倍数である段のみを用いること (`sm` 14px は `label.*` の器トークンで用いる段のため本規則の対象外) を追記した。`{font.heading.h5Size}` の参照先が `{typography.size.lg}` (18px) から `{typography.size.md}` (1rem) へ変わったことによる記述の同期である。**不変**: 共通事項の他の行、Button / SearchForm / Input / Card / PriceTag / ReviewStars / Breadcrumb / Header / Footer / Modal の仕様、`Card.slot.badge` のラベル種別と用途色・器トークン `label.*` (`fontSize` / `numberSize` / `height` / `paddingInline` / `lineHeight` / `weight` / `radius`) の値と参照先、`{font.heading}` の他のトークン、version 表記、rental-car / inbound の成果物。**行っていないもの**: Component 仕様への幅ごとの値の追加、新規 primitive・semantic トークンの追加、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-07・本件について明示取得) | Claude Code |
| 2026-09-07 | Task 009-64: **`Breadcrumb` の現在地の文字色を変更**した ([Issue #172](https://github.com/tocoo/coocom-design-system/issues/172)・Web部責任者判断 2026-09-07・明示取得・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §30 判断 G-1)。構成行の現在地を `{color.text.muted}` (#9e9e9e・白背景 **2.68:1**) から **`{color.text.mutedStrong}`** (#616161・白背景 **6.19:1**) へ改め、現在地へ `{color.text.muted}` を使わない Don't を 1 行追加した。従前の記述は `design.md` §2 の [事実]「`color.text.muted` は通常テキストに求められる 4.5:1 に達しないため判読性を要する情報には用いない」と食い違っており、同 §2.1 の検証表にも当該組み合わせの行が無いまま (表は「表に無い組み合わせを検証済みとして扱わない」と宣言) 使用されていた。**新しい色値・新しいトークンは追加していない** (`{color.text.mutedStrong}` は既存 bound トークン)。あわせて非正本の [preview.travel.html](preview.travel.html) の Breadcrumb 見本 (`.crumb__current`) と caption を本変更へ追随させた。**不変**: `Breadcrumb` の用途・ステータス・Do (現在地はリンク化しない)・リンク部分の状態ごとの文字色・未確定事項 (下線の既定は未判定)、他 Component の仕様、共通事項、`{color.text.muted}` / `{color.text.mutedStrong}` の値・参照先・`$status` (トークンの追加・削除・変更は **0 件**)、Input / PriceTag の `{color.text.muted}` に関する既存 Don't、rental-car / inbound の成果物。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-07・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-15 | Task 009-68: **`Select` 節を新設**し、共通事項へ最小タップ領域と角丸 5 系統を反映した ([Issue #180](https://github.com/tocoo/coocom-design-system/issues/180)・Web部責任者判断 2026-09-15・正本 = `governance/owner-decisions.md` §34・`design.md` §4.1 / §4.2 / §5 / §2.3)。①**`Select` 節を追加**した — 器 (高さ `{size.tapTarget}` 48px / 枠線 `{border.width.thin}` × `{color.border.default}` / 面 `{color.surface.default}` / 角丸 `{radius.select}` 8px)、余白 (`{select.paddingInline}` 12px + シェブロン領域)、文字 (`{font.body.family}` / `{font.body.size}` 16px / 選択済み `{color.text.body}` / 未選択 `{color.text.muted}` = AA 未達を明示)、シェブロン (`{select.chevronSize}`・FA6 グリフ・**SVG 画像/データ URI で描かない**)、状態 (focus = `{color.focus.ring}`・error 🚧 暫定・disabled / success 🚧 未取得)、**Modal の表示形態 (§7.1) との使い分け** (1 階層で短い一覧 = Select / 階層あり・件数が多い・他の入力と組み合わせる = sheet / drawer / popover。件数のしきい値は定めない)、Do / Don't、未確定事項。②**共通事項**に、指で操作する要素の最小の高さを `{size.tapTarget}` (48px) とする行を追加し、角丸の用途トークンを **4 系統 → 5 系統** (`{radius.select}` 追加) へ更新し、未着手 Component 一覧から **Select を外した** (8 件へ)。③Modal の未確定事項の「最小タップ領域 44px の spacing トークン (追加せず)」に、Task 009-68 で 48px に確定した旨を追記した (44px 段は引き続き追加しない)。**不変**: Button / Input / SearchForm / Card (ResultCard) / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様 (Modal は未確定事項の当該 1 行のみ追記)、`Card.slot.badge` のラベル種別・用途色・器トークン `label.*` の値と参照先、共通事項の他の行、variant 語彙 (GOV-0002)・状態固定リスト (命名規則§2)、token の値・参照先・`$status`・version、rental-car / inbound の成果物。**行っていないもの**: `Input` の角丸・仕様の変更、Select のサイズ段階 (sm/md/lg) の定義、複数選択・検索付き選択の定義、他の未着手 Component の定義、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-15・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-15 | Task 009-69: **「選ぶための部品」5 節 (6 Component) を新設**した ([Issue #182](https://github.com/tocoo/coocom-design-system/issues/182)・Web部責任者判断 2026-09-15・正本 = `governance/owner-decisions.md` §35)。①**`Checkbox / Radio`** — ネイティブ `input` を視覚的にのみ隠し (`display: none` は用いない)、箱 (`{control.size}` 16px・`{control.borderWidth}` 2px × `{color.border.strong}`) と印を自前で描く。Checkbox は `{control.radius}` (4px) + `{color.brand.primary}` 面 + `{color.text.inverse}` のチェック印 (`{control.glyphSize}`)、Radio は円 + 中心に `{control.dotSize}` (8px) の点。②**`OptionRow`** (単一選択の行) — 器 `{size.tapTarget}` / `{row.paddingBlock}` / `{row.paddingInline}` / `{row.gap}` / `{row.fontSize}`、選択中は太字 + `{color.text.link}` + チェックアイコンで示し**面は用いない** (面は hover 用)。③**`NavigationRow`** (階層をたどる行) — `OptionRow` と同じ器を共有し、行末にシェブロンと件数を持つ。現在の経路は面 `{color.surface.subtle}` + **太字**で示す (実装は hover と同じ面のみで区別できなかった)。シェブロンは `{color.text.mutedStrong}` を正とする (実装の `color.text.muted` は白面 2.68:1 で非テキスト UI 要素の 3:1 未達)。④**`Chip`** — **用途軸 `use` = `select` / `applied` の 2 値**を定義 (variant 語彙 GOV-0002 への追加ではない・`PriceTag` の `tone` と同じ別軸)。面・枠・文字サイズ・上下余白が `use` ごとに分かれ、`select` の選択中は枠 `{color.brand.primary}` + 面 `{color.scheme.main.tint}` + 太字で示す。⑤**`Tabs`** — 選択中は `{color.text.link}` + 下線 `{tab.indicatorWidth}` (2px) × `{color.brand.primary}` の**両方**で示す。⑥**共通事項**に「状態を色だけで伝えない・hover の表現 (面 `{color.surface.subtle}`) を選択中へ流用しない」を追加し、**未着手 Component 一覧から Tabs を外した** (7 件へ)。**不変**: Button / Input / Select / SearchForm / Card (ResultCard) / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、`Card.slot.badge` のラベル種別・用途色・器トークン `label.*`、共通事項の他の行、variant 語彙 (GOV-0002)・状態固定リスト (命名規則§2)、token の値・参照先・`$status`・version、rental-car / inbound の成果物。**行っていないもの**: a11y の実装方式の決定 (§8K の下流課題)、disabled / error / hover の実体の確定 (follow-up #2 / #4)、他の未着手 Component の定義、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-15・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-15 | Task 009-70: **「一覧まわりの部品」6 節を新設**した ([Issue #184](https://github.com/tocoo/coocom-design-system/issues/184)・Web部責任者判断 2026-09-15・正本 = `governance/owner-decisions.md` §36)。①**`OverlayTrigger`** — 絞り込み・並び替え・条件のオーバーレイを開く起点。枠線 + アイコン + ラベル + 現在値 + 件数バッジを抱える形であり `Button` の 4 語では代用できないため別 Component とした (§36 M-2)。最小の高さは実装の 44px から `{size.tapTarget}` (48px) へ揃える。②**`DateRangeCalendar`** — 日付の範囲選択。両端は面 `{color.brand.primary}` + `{color.text.inverse}` + 太字 + `{calendar.selectedRadius}`、期間中は面 `{color.surface.subtle}`。**選択不可 (過去日) は実装が `color.text.mutedStrong` + 不透明度 0.45 の暫定表現であり、DS に選択不可の文字色トークンが無い**ため未確定事項として起票した (AA 適合を主張しない)。③**`AvailabilityCalendar`** — 空室状況と料金の一覧。面で在庫状態を分け、選択中の日は内側の枠で示す (面を変えると在庫状態の表示と衝突するため)。**セル高 96px は `spacing` に段が無く単一トークンで表せない**、**料金・在庫の 10px は `typography.size` の 9 段に存在しない派生値**であり、いずれも未確定事項として起票した (本書は 10px を正としない)。④**`RangeSlider`** — 軌道 4px・つまみ 16px・当たり判定 24px。`{size.tapTarget}` は独立した操作要素の最小の高さであり軌道上のつまみには適用しない旨を明記した。⑤**`Skeleton`** — 線の高さを 4 段 (16 / 24 / 32 / 40px) で定義。**カード外形は `{radius.card}` を正とする** — 実装は `radius.lg` (16px) を用いており用途トークンと食い違っていた (§36 M-3。`radius.card` の placeholder は解消しない)。⑥**`StickyBar`** — 上端に貼り付く帯。z 軸 `{elevation.sticky}`、帯の中の操作要素も `{size.tapTarget}` を満たす。⑦**共通事項**の未着手 Component 一覧の記述を更新した (Task 009-69 / 009-70 で新規定義した 10 件を明記。未着手は 7 件で不変)。**不変**: Button / Input / Select / Checkbox / Radio / OptionRow / NavigationRow / Chip / Tabs / SearchForm / Card (ResultCard) / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、`Card.slot.badge` のラベル種別・用途色・器トークン `label.*`、`select.*` / `control.*` / `row.*` / `chip.*` / `tab.*` / `size.tapTarget`、共通事項の他の行、variant 語彙 (GOV-0002)・状態固定リスト (命名規則§2)、token の値・参照先・`$status`・version、rental-car / inbound の成果物。**行っていないもの**: 選択不可の文字色トークンの新設、`spacing` / `typography.size` の段の追加、`radius.card` / `shadow.*` / `motion.*` の placeholder の解消、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-15・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-15 | Task 009-71: **未入力状態の文字色の統一を反映**した ([Issue #186](https://github.com/tocoo/coocom-design-system/issues/186)・正本 = `design.md` §2.3・`governance/owner-decisions.md` §37)。①**共通事項**の「入力欄のプレースホルダ文字色は `{color.text.placeholder}`」の行を、**未入力状態の案内文字 (`::placeholder`・Select の未選択値・その他の未入力表示) はすべて `{color.text.muted}` (`#9E9E9E`・2.68:1・AA 未達を明示)・UI の種別で限定しない**へ書き換えた。②**`Input`** の構成とその関連トークンを `{color.text.placeholder}` から `{color.text.muted}` へ変更し、Don't を「未入力の案内文字へ `{color.text.mutedStrong}` を使わない (入力済み `#424242` との濃度差が小さく判別しにくくなる)」へ差し替えた。③**`Select`** の未選択値の記述に「`input` / `textarea` の未入力と同一の扱いであり UI の種別で色を変えない」を明記し、Don't を「未選択であることを色だけで伝えない」へ差し替えた。**不変**: Button / Select (未選択値以外) / Checkbox / Radio / OptionRow / NavigationRow / Chip / Tabs / OverlayTrigger / DateRangeCalendar / AvailabilityCalendar / RangeSlider / Skeleton / StickyBar / SearchForm / Card / PriceTag / ReviewStars / Header / Footer / Breadcrumb / Modal の仕様、共通事項の他の行、器トークン群 (`label.*` / `select.*` / `control.*` / `row.*` / `chip.*` / `tab.*` / `trigger.*` / `calendar.*` / `availability.*` / `rangeSlider.*` / `skeleton.*` / `stickyBar.*`)、token の値・参照先・`$status`・version、rental-car / inbound の成果物。**行っていないもの**: `AvailabilityCalendar` の空室なしの日付が参照する `{color.text.placeholder}` の変更 (選択不可の用途であり未判定の論点として残す)、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-15・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー) | Claude Code |
| 2026-09-15 | Task 009-75: **最小タップ領域の単一値 48px (`{size.tapTarget}`) を、押した結果による 5 区分 × `breakpoint.lg` (1024px) を境とする 2 環境へ改めた** ([Issue #194](https://github.com/tocoo/coocom-design-system/issues/194)・Web部責任者判断 2026-09-15・明示取得・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §41)。①**共通事項**の最小タップ領域の 1 行を、区分表 (5 区分 × 幅 2 列 × 該当 Component) へ置き換え、`Input` が対象外である旨を明記した。区分と値は **A 確定・遷移 48 / 40px (`{size.tapTarget.commit}`) / B 開くだけ 48 / 32px (`{size.tapTarget.open}`) / C 戻せる切替 40 / 32px (`{size.tapTarget.toggle}`) / D 格子のセル 40 / 32px (`{size.tapTarget.cell}`) / E 連続値の操作子 24 / 24px (`{size.tapTarget.thumb}`)** (左 = 1024px 未満・右 = 1024px 以上)。**区分は Component の名前ではなく押した結果で決める** — 同じラジオでも、選んだ瞬間に確定して閉じる `OptionRow` は A、フォームの中で確定しない `StorePicker` は C である。**`Input` (テキスト入力欄) を本規則の対象外とした** (押しても文字カーソルが入るだけで押し間違いによる損失が無く、高さは文字サイズと上下余白で決まる。高さ 48px はフォーム要素の見た目を揃えるための値として維持)。**環境を分ける境界は `breakpoint.lg` (1024px) の 1 つのみ**とし、`pointer: coarse` 等のポインタ種別による分岐は採らない。**1024px 以上の値はトークン化せず §4.2 の表で示す**。実寸 48 / 40 / 32 / 24px はいずれも既存 primitive `spacing` の段であり**新しい数値は追加していない**。**44px 段 (`spacing` step 11) は追加していない**。②**各 Component の参照を割り当て直した** — `Button` (新たにサイズ行を追加・A) / `Select` (B) / `Checkbox / Radio` (**行の高さの規定を新設**・C。ただし `OptionRow` として使う場合は A) / `OptionRow`・`NavigationRow` (A) / `Chip` (**use ごとに分岐**・`select` = C / `applied` = A) / `Tabs` (A) / `OverlayTrigger` (B) / `DateRangeCalendar` (D・セル間に `{spacing.1}` 以上の隙間を追加) / `AvailabilityCalendar` (セル 96px が D の下限を上回る旨を明記) / `RangeSlider` (E) / `StickyBar` (条件ボタン = B・帯の中は区分ごと) / `Input` (**対象外**の明記とサイズ行の追加)。③`Modal` の未確定事項の該当行に 5 区分へ改めた旨を追記した。**不変**: `SearchForm` / `Card (ResultCard)` / `PriceTag` / `ReviewStars` / `Header` / `Footer` / `Breadcrumb` / `Skeleton` の仕様、`Card.slot.badge` のラベル種別・用途色・器トークン `label.*`、各 Component の意匠・状態・Do / Don't (タップ領域の値とそれに直結する記述を除く)、variant 語彙 (GOV-0002)・状態固定リスト (命名規則§2)、token の値・参照先・`$status` (`size.tapTarget` の分割を除く)、rental-car / inbound の成果物。**行っていないもの**: 44px 段の追加、`Input` の高さの変更、未着手 Component の定義、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-15・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。改訂着手の設計承認取得済み (§9・§20・[../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §41)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-16 | Task 009-76: **入力・選択系の角丸を pill から `{radius.field}` (8px) へ改めた** ([Issue #196](https://github.com/tocoo/coocom-design-system/issues/196)・正本 = [design.md](design.md) §5・[../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §42)。①**共通事項**の角丸 5 系統の 5 番目を `{radius.select}` (プルダウン限定) から `{radius.field}` (値を受ける箱 = 入力・選択系) へ改め、`{radius.action}` の説明を「操作要素」から「**押す要素**」へ改めた。②**`Input`** に意匠の行を新設し、面・枠線・**角丸 `{radius.field}` (8px)** を明記した。pill にしない Don't と関連トークンの `{radius.field}` を追加した。③**`Select`** の角丸を `{radius.select}` から `{radius.field}` へ改め、Do を「本 Component 限定の例外である」から「`Input` / `textarea` / `SearchForm` のフィールドと同一であり本 Component 限定の例外ではない」へ書き換えた。関連トークンも同様に改めた。④**`SearchForm`** に意匠の行を新設し、フィールドとフォーム内の選択トリガーの角丸が `{radius.field}` であること、主 CTA のみ pill であることを明記し、pill にしない Don't を追加した。**不変**: `Button` / `FormLabel` / `Checkbox / Radio` / `Tabs` / `Chip` / `OptionRow` / `NavigationRow` / `OverlayTrigger` / `DateRangeCalendar` / `AvailabilityCalendar` / `RangeSlider` / `Skeleton` / `StickyBar` / `Card` / `PriceTag` / `Label / Tag` / `Header` / `Breadcrumb` / `Footer` / `Modal` の仕様、`Select` の高さ・余白・シェブロン・未選択値の文字色、`Input` の高さ 48px と文字色、最小タップ領域の 5 区分 (Task 009-75)、ラベル・タグの器 `label.*`、variant 語彙 (GOV-0002)、token の値・参照先・`$status` (`radius.select` → `radius.field` の置換を除く)、rental-car / inbound の成果物。**行っていないもの**: 実装ファイルの変更、`Input` / `Select` の error・disabled・success の実体の確定。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-16・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー) | Claude Code |
| 2026-09-16 | Task 009-77: **選ぶ操作の既定をオーバーレイとし、ネイティブの `Select` を例外に改めた** ([Issue #198](https://github.com/tocoo/coocom-design-system/issues/198)・Web部責任者判断 2026-09-16・明示取得・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §43)。①**`Select` 節の「Modal の表示形態 (form) との使い分け」を「選ぶ操作の既定」へ書き換え、既定と例外を入れ替えた** — 既定 = `OverlayTrigger` → `Modal` の `sheet` / `popover` → `OptionRow` / `NavigationRow` の行、例外 = 本 Component (ネイティブの `<select>`)。例外として用いてよい条件を 4 つ (①1 階層 ②件数が少ない ③その場に表示するだけで完結する ④他の入力と組み合わせない) 明記し、**判断に迷う場合は既定を採る**とした。従前が実装と逆であった旨を [事実] として残した。②**用途の行**に「選ぶ操作の既定ではなく例外である」を追記した。③**[事実] 2 件を追加**した — DS 準拠の層に表れるネイティブ `<select>` は 4 箇所のみで**いずれも年齢**であること (`_search_module_tab_v2.ctp` L745 / L759・`MemberDetail/ultra_plan.ctp` L450・`ultra_tocoo_market.ctp` L408)、都道府県・エリア・空港・日付・人数は `.ds-ov__row` のオーバーレイであること、実装がネイティブを既定にしない理由が `_tour_search.ctp` L12 のコメントに書かれていること (`tocoo/tocoo_travel` `origin/dev-ds` `eda3a549`。本 Repository で実測)。④**Don't を 1 件追加**した (4 条件を満たさない選択に本 Component を用いない)。**不変**: `Select` の器・角丸・余白・シェブロン・文字色・状態・関連トークン (Task 009-76 の `{radius.field}` を含む)、他の全 Component の仕様、`Modal` の form 軸の定義と切替規則、`OverlayTrigger` / `OptionRow` / `NavigationRow` の仕様、token の値・参照先・`$status` (**本 Task でトークンは一切変更していない**)、rental-car / inbound の成果物 (rental-car への同型の反映は本 Task に含み別記する)。**行っていないもの**: ネイティブ `<select>` の全廃、独自 listbox の定義、オーバーレイの a11y の実装方式の決定、件数のしきい値の確定、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-16・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー) | Claude Code |
| 2026-09-19 | Task 009-78: **コントラストの下限の決め方が横断規約へ移ったことに伴う参照の是正** ([Issue #200](https://github.com/tocoo/coocom-design-system/issues/200)・記録 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §44)。Button の variant の [事実] 行と Don't 行の「accent は『点』専用」という書き方を是正した — accent を**文字色**として用いることまで禁じていると読めたため、限定の対象が**面**であることを明示し、文字色としての可否は [design.md](design.md) §2.1 代替規則 3 (役割 2 = 条件 (a) (b) を満たす文字／役割 3 = 冗長表現。いずれも AA 未達を明示) によることを明記した。コントラストの下限の決め方 (テキストの役割 1〜5) の正本は [../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) である。**不変**: すべての Component の仕様・意匠値・状態・バリアント語彙 (GOV-0002 の 5 語・travel 実装の 4 語)・スロット責務、用途色の割当・器・角丸、token の値・参照先・`$status`・version、accent 塗りボタン禁止 (TVL-0012)、rental-car / inbound の成果物。**行っていないもの**: 新しい色値・トークンの追加、Component の追加・変更、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-19・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。改訂着手の設計承認取得済み ([../../../governance/review-approval-rules.md](../../../governance/review-approval-rules.md) §9・§20・§44) | Claude Code |
| 2026-09-19 | Task 009-79: **押せない状態 (`disabled`) の意匠を定義した** ([Issue #202](https://github.com/tocoo/coocom-design-system/issues/202)・Web部責任者判断 2026-09-19・明示取得・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §45)。①**共通事項に 4 項目を追加** — 押せない状態は**要素全体の不透明度を `{disabled.opacity}` (0.5) にし、色・面・枠のトークンは差し替えない** (押せない状態専用の色は新設しない)・カーソルは `not-allowed`・本書のすべての操作要素に適用する／押せない理由は色・状態だけで伝えず**文字で併記する**／不透明度 0.5 を掛けた主ボタンの白文字は実効 **2.33:1** ([../../../governance/contrast-rules.md](../../../governance/contrast-rules.md) の役割 1・役割 4 のいずれも下回るが、WCAG 2.2 は無効化された部品を対象外とする。**適合宣言は行わない**)／本規則の対象は**操作要素が押せない状態**であり「**選べない値**」の表現は対象外 (`color.text.placeholder` の位置づけ = §37 N-4 と一体で判定)。②共通事項の「ボタン状態は未取得」から `disabled` を外した (残るは hover/active/focus)。③**`Button`** の状態に `disabled` を明記し、未取得の列挙から外した。④**`Input`**・**`Select`**・**`Checkbox / Radio`**・**`OptionRow`**・**`Chip`**・**`Tabs`**・**`OverlayTrigger`**・**`RangeSlider`** の状態行 8 箇所の `disabled` を確定値へ改め、対応する未確定事項 5 箇所から `disabled` を外した。⑤当該 9 Component の**関連トークン**へ `{disabled.opacity}` を追記した。**不変**: variant 語彙 (GOV-0002)・Button の 4 語の意匠・最小タップ領域の 5 区分・角丸の用途トークン・`hover` の暫定参照 (`opacity` ≈ .85)・`focus` の扱い・他の全 Component の構造とスロット責務名・token の値・参照先・`$status` (追加 1 件を除く)・rental-car / inbound の成果物。**行っていないもの**: `active` / `loading` / `error` / `success` の実体の確定、押せない状態専用の色トークンの新設、「選べない値」の表現の決定、実装ファイルの変更。影響度 = **高** (判定者 = Web部責任者・判定日 2026-09-19・本件について明示取得。必要レビュー主体 = Web部責任者およびチーフデザイナー)。改訂着手の設計承認取得済み (§9・§20・§45)。新規 ADR・Decision ID・正式 Status・Phase・Gate は作成・採番・新設していない | Claude Code |
| 2026-09-29 | Task 009-80 ([Issue #207](https://github.com/tocoo/coocom-design-system/issues/207)): **実装の 2 箇所目を事実として記録した**。`AvailabilityCalendar` に施設詳細の料金カレンダー (`plan_calendar_s.scss` `.pc__cell`) を、`Skeleton` に検索結果の読み込み中 (`search_result_s.scss` `.sr-sk`) を、それぞれ値と本節との食い違いとともに追記した。あわせて、従前の「実装は 1 箇所」の行を Task 009-70 時点の実測であると明記した (新しい行と矛盾させないため)。**本節の値・規則は変えていない** | Claude Code |
| 2026-09-29 | Task 009-81 ([Issue #209](https://github.com/tocoo/coocom-design-system/issues/209)・Web部責任者判断 2026-09-29・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §46): **実装 (`tocoo/tocoo_travel` `origin/master` `6f87701ad`) にあって定義の無かった部品 14 種を、実装の値で定義した** — `Stepper` / `QuantityStepper` / `Pager` / `Accordion` / `Table` / `FormField` / `Alert` / `EmptyState` / `LoadingState` / `TableOfContents` / `ErrorPage` / `SummaryBar` / `DescriptionList` / `CompletionPanel` の 14 節を新設し、`Card` に画像なしの表示とポイント利用ラベルを加えた。実装が割れている部品は、マイページを除いたうえで最も新しい実装の値を採った。実装の走査範囲は `webroot/member/scss/` と、予約フローの `yarn_project/src/assets_s/css/` (予約入力・確認・支払い情報・完了の 4 ファイル) である。実装の値が既存の規則に反する箇所 (押せない側を色で示す・必須の表記を `{color.accent.campaign}` で示す) は既存の規則を優先し、既存の段に無い値は最寄りの段へ丸めた (§46 V-5)。共通事項の未着手一覧から Stepper / Table / Accordion / Empty state を外し、Pagination を「番号付き」に限った。`Input` の error・必須の表記の未取得記述を `FormField` への参照へ改めた。`QuantityStepper` の ± ボタンの枠は、実装の 1.61:1 に代えて `{color.text.mutedStrong}` とした (§46 V-6) | Claude Code |
| 2026-11-11 | Task 009-84 ([Issue #212](https://github.com/tocoo/coocom-design-system/issues/212)・Web部責任者判断 2026-11-11・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §48): **`LoadingState` にページ遷移中の種別 `navigation` を追加した** (構成 = 覆い `{color.loading.backdrop}` 黒 55% / 印 = ロゴガイドラインのローディング用ロゴ (追加待ち)・高さ `{loading.logoHeight}` 20px / 告知文 `{loading.coverFontSize}` 16px・白・10 秒で 2 行目 / 骨組み / 上端のバー `{loading.progressHeight}` 4px・`{elevation.toast}`)。出す操作・出さない操作・外すとき (`navigateerror`) を定めた。`blocking` の定義と Don't は据え置き。**`Skeleton` に遷移中の汎用形 (写真＋線 3 本 × 3) を「同じ外形」の Do の例外として追加した**。未確定事項「読み込みが長いときの表示」は `navigation` に限って解消。値は実装 (`tocoo/tocoo_travel` `origin/master` `7dfc1a867`・[PR #7405](https://github.com/tocoo/tocoo_travel/pull/7405)) による。実装の印 (白抜きの基本ロゴ・パーツが順に点く) がロゴガイドラインの禁止事項に当たる事実と、正規の種類としての追加を別課題とした判断を記録した | Claude Code |
| 2026-11-11 | Task 009-84R の記述是正: 判断レビュー (final-reviewer・2026-11-11・ローカルで実行) の指摘に対応。①`navigation` の構成を 3 つ (覆い・骨組み・上端のバー) に正し、印と告知文を覆いの下位に置いた ②出す操作を「同じオリジン」とし、iframe の中・`download` 属性を補い、個別に外す例を PDF のリンクに正した ③Do / Don't の並びを揃え、バーの伸びを「覆いの中」から外した ④用途の「進みを示す」を「待ちが続いていることを示す」に改めた ⑤**送信処理が自ら `blocking` を出す送信には `navigation` を出さない境界を追加した** (§48 X-8 ①) ⑥**`Skeleton` の遷移中の例外を用途・器・Don't にも及ぼした** (X-8 ②) ⑦**上端のバーの主色 (暗幕越し 1.43:1) を `design.md` §2.1 の例外条項として参照した** (X-8 ③) ⑧**primitive 直参照を `{skeleton.containerPaddingBlock}` / `{skeleton.cardBorderWidth}` / `{loading.coverPaddingInline}` に置き換えた** (X-8 ④) ⑨`Skeleton` の関連トークン・未確定事項 (件数) と、`navigation` の [事実] (告知文の左右余白・`show()` / `hide()`・Navigation API 無しの制限・文書末尾・ロゴの動きの判定) を補った | Claude Code |
| 2026-11-11 | Task 009-84R の記述是正 (2 回目): 判断レビュー 2 回目 (final-reviewer・2026-11-11・ローカルで実行) の指摘に対応。①**`LoadingState` の用途を役割で書き分けた** — `blocking` = 送信処理が画面を離れずに応答を待つ間 (自ら出す覆い)・`navigation` = ブラウザがページを移る間 (リンクと通常のフォーム送信)。Don't もこれに合わせた (§48 X-9 ①) ②個別に外す例を PDF のリンクに正し、覆いの器にロゴが無いときの条件・10 秒 (確定) の表記・`{color.overlay.backdrop}` の 🚧 を揃えた ③`Skeleton` の例外に列の間隔と器の左右を補い、引用を原文に揃えた ④[事実] に実装の分岐 (骨組みを出す画面の条件・先頭へのスクロール・`method="dialog"`・伝播を止めた操作・器を末尾へ移す条件) を補い、覆いを出している間のフォーカスとキーボード操作を未確定事項に加えた | Claude Code |
| 2026-11-12 | Task 009-85 ([Issue #205](https://github.com/tocoo/coocom-design-system/issues/205)・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §49 Y-6): `CompletionPanel` の用途を「予約の完了」から「予約・問い合わせ・加盟申請の完了」へ広げた (`design.md` §4.4 が完了画面をこの部品に従わせるため)。値・構成は変えていない。認証の完了画面は本部品ではないと明記した | Claude Code |
| 2026-11-24 | Task 009-86 ([Issue #217](https://github.com/tocoo/coocom-design-system/issues/217)・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §50): Button に `spot` (スポット用の塗りボタン・砂色の面 + `#212121` の文字) を追加し、共通事項の variant 語彙に travel での `spot` の追加を書いた。hover は他のバリアントと同じ暫定参照 (opacity 変化) とし、使用範囲 (スポット的な利用に限る・同じ画面では 1 つの行き先・CTA 階層の代わりにしない・砂色を文字や枠に使わない) を Do / Don't に書いた。`OverlayTrigger` のバリアントの行の「`Button` の 4 語」を語数に依存しない表現に改めた | Claude Code |
| 2026-11-26 | Task 009-87 ([Issue #219](https://github.com/tocoo/coocom-design-system/issues/219)・正本 = `design.md` §3.1・`governance/owner-decisions.md` §51): **共通事項の見出し割当の記述を推奨値に改めた** (h2 1.5rem / h3 1.25rem / h4〜h6 1rem・幅によらず 1 値、h1 は 1024px 以上 2.5rem / 未満 2rem のまま)。段下げの記述を、実寸が 4 の倍数である段であれば推奨値と異なる段を承認なしで選べる旨に置き換えた。`font.heading.h2Size` を用いる一覧・カードの見出しも 1.5rem になる | Claude Code |
| 2026-12-25 | Task 009-88 ([Issue #224](https://github.com/tocoo/coocom-design-system/issues/224)・正本 = [../../../governance/owner-decisions.md](../../../governance/owner-decisions.md) §53): **`Button.secondary` の枠と hover を定義した。** 枠 = 主色 2px、文字 = 主色・太字 (従前 `#212121`)、hover = 面 `#E8EDFB`・枠と文字 `#2340A6`。役割を「2 番目に押してほしい誘導」とした。共通事項の variant 語彙に travel での `tertiary` の追加を書き、hover の暫定参照から `secondary`・`tertiary` を除いた。従前の `secondary` の見た目を `tertiary` として残し (枠 `#8E8E8E` 1px・hover = 面 `#F5F5F5` と枠 `#212121`)、「戻る」など誘導ではない操作に用いるとした。`ErrorPage` の副の操作と `CompletionPanel` の操作の行を改め、CTA の強弱階層と `spot`・`OverlayTrigger` の Don't の語の列挙に `tertiary` を加えた。`ErrorPage`・`CompletionPanel` の未確定事項のうち `Button.secondary` の境界の示し方を解消した | Claude Code |
| 2026-12-28 | Task 009-88R の記述是正: PR #225 のコードレビューの指摘に対応。`Button` の Do の強弱階層に、`tertiary` と `ghost` の間の順は未確定であり並びは優劣を示さない旨を加え、未確定事項の記述と揃えた。値・バリアントは不変 | Claude Code |
