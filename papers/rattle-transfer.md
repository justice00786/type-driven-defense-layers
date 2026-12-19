# Rattle の利点を運用規律として読む

本稿は、Anthropic の Rattle（[anthropics/rattle](https://github.com/anthropics/rattle)）の利点のうち、型防衛へ移せる運用規律だけを、正本の外に記録する。保証の等級と対応地図は [rattle-correspondence.md](rattle-correspondence.md)。正本は [type-driven-defense-layers.md](type-driven-defense-layers.md)。純な全称の証明義務は [bend-law-grade.md](bend-law-grade.md)。第4層の有限サンプルは [examples/fp-ts-and-pbt.md](../examples/fp-ts-and-pbt.md)。AAT の主張等級は [aat-bridge.md](aat-bridge.md)。

対象読者は、このリポの研究ノート読者である。運用規律は読みとして書く。このリポのレビュー運用は変えない。

本稿は導入手順を含まない。Rattle のコンパイラ、AnTT、x86 モデルは実行しない。デモも移植しない。Rattle の検証済みビルドは、このリポジトリの保証に数えない。対応地図の §1 等級と §6 非同一視は、本稿では変えない。

## 移す規律

Rattle の利点のうち、機構と等級を持ち込まずに読みとして残せるものを書く。各項は、正本4層の主張を増やさない。

### 仕様を実装都合で緩めない

Rattle はクレートを `src/`、`specs/`、`proofs/` に分ける。契約は `proofs/` に依存できない。要件を削って検査を通しても、元の依頼を満たしたことにはならない。

正本側では、ジェネレータを緩めて第4層の PBT を緑に戻さない（[fp-ts-and-pbt.md](../examples/fp-ts-and-pbt.md)）。Bend 稿も、要件を消すと残った証明だけが通る、と書く（[bend-law-grade.md](bend-law-grade.md) §3）。移すのはこの読みだけである。このリポに `specs/` フォルダは新設しない。

### 要件差分と実装差分を分けて見る

Rattle では、仕様の変更と証明の変更は別の差分である。仕様だけを読めば、そのクレートが何を約束するかが分かる、とガイドは書く。

正本側では、要件の差分と実装の差分を分けて見る。実装が通ったことと、元の依頼を満たしたことは別である。このリポのレビュー手順は変えない。

### 境界 parse と内側 Brand

正本の第2層は、境界で parse し、内側は Brand や Always-Valid 型だけを受け取る。Rattle の型の ghost 不変量と model は、Brand に近い読みができる。等級と機構は違う。

Rattle の `requires` は実行時に検査しない。呼び出し側の証明が代わりである。正本の parse は、実行時に狭い型へ変換して証明手形を発行する。`requires` を parse と同一視しない。ghost 不変量を Brand と同一視しない。

### 脱出は保証を無効にする

Rattle では、foreign 関数の契約が偽の公理になると、メモリ安全を含む保証がすべて無効になる。証明なしビルドには保証がない。`unsafe` は、検証済みビルドでは証明対象にする。

正本側では、TypeScript の `as` は第1層と第2層を無力化できる。デモは [escapes.ts](../examples/order-pipeline/src/escapes.ts) でそれを示す。検査は脱出を禁止しない。移すのは、脱出を使った経路を型防衛の保証の内側に数えない、という読みである。`as` を Rattle の `unsafe` と同一視しない。

### 信頼基盤の列挙

Rattle の脅威モデルは、検証済みビルドが依拠する信頼基盤を列挙する。AnTT、フロントエンド、定義、機械モデル、ドライバ、`rattle` 実行ファイル、ビルド。何を信頼しているかを隠さない。

正本側でも、デモが依拠するものを隠さない。TypeScript の型検査、テスト、有限サンプルのジェネレータ、教育的 AAT 写像である。移すのは列挙する読みだけである。Rattle の信頼基盤を、このリポの信頼基盤にコピーしない。

### 仕様と意図のずれは第4層とレビューに残す

仕様が意図とずれていれば、仕様への一致証明はそのずれを見つけない。対応地図 §5 が、検証済みパーサの事例をこの読みにだけ使う。Rattle の脅威モデルも、フロントエンドの正しさは信頼すると書く。契約が実際より少なく述べても、警告が出ない場合がある。

正本では、このずれの検出は第4層とレビューに残る。本稿はその置き場所を変えない。このリポのレビュー運用も変えない。

### 契約が語れないものは既存層に残す

Rattle の契約は、時間、メモリ使用、サイドチャネルを主張しない。IO 契約はシステムコールについて述べ、ディスクに何が残るかまでは述べない。スタック不足による abort も残る。所要時間の表明は、副作用を公理化した Lean の定理にはならない（Dougherty et al., arXiv:2606.01008）。

正本では、時間・通信・有限サンプルは第4層に残る。契約が語れないものを、型や証明の側へ吸収しない。層は増えない。

## 層への写像

接点は読みの近さであり、保証の同一視ではない。等級の表は対応地図 §1 を正とする。

| 正本側 | 移す読み | 移さないもの |
| --- | --- | --- |
| 第1層 CHL | 要求を検査可能な形で残し、ずれを検査が拒む | MIR 上の証明。TypeScript の型検査ではない |
| 第2層 parse / Brand | 境界で狭い型へ変換し、内側は狭い型だけを受け取る。仕様を実装都合で緩めない | `requires` の実行時非検査。ghost 不変量。`specs/` 分割 |
| 第3層 AAT | 対応しない | 構造診断。Rattle の対象は単一プロセスまでである |
| 第4層 PBT / 契約テスト | 仕様と意図のずれ、時間、通信は動的検証とレビューに残す | 終了証明。システムコール単位の契約。有限サンプルを証明に格上げすること |
| 層の外 | 信頼基盤を列挙する。脱出は保証を無効にする | 検証済みビルド、メモリ安全の証明、x86 / Linux モデル、AnTT 鎖 |

## このリポの現状

parse 述語は、このリポでは実装ファイル内にある。仕様ファイルへは分割していない。本稿はその分割を提案しない。

- [examples/order-pipeline/src/brands.ts](../examples/order-pipeline/src/brands.ts) — `parseOrderId` / `parseMoney`
- [examples/always-valid-pipeline/src/boundary.ts](../examples/always-valid-pipeline/src/boundary.ts) — `safeParseTicketInput`
- [examples/effects-at-boundary/src/time.ts](../examples/effects-at-boundary/src/time.ts) — `parseCalendarDate` / `parseInstant`

デモが主張するのは、TypeScript の型検査、有限サンプルの PBT、教育的 AAT 写像までである。正本の層番号、§2 地図、§3 表、第4層の「証明ではない」は変えない。正本ファイル自体も変えない。

## 移さない保証

次は Rattle の利点であっても、このリポの型防衛へは移さない。対応地図 §3 が、正本4層にないものとして既に分けている。

- 検証済みビルド。信頼基盤が正しいという仮定のもとで、MIR 上の契約を満たし、検証済みバックエンドが意味を保存すること
- MIR 上の契約証明と、AnTT の証明項で義務を閉じること
- 検証済みプログラムについてのメモリ安全と、未定義動作不在
- x86 と Linux の形式モデル、および実行ファイルまでの検証鎖
- 証明なしビルドには、安全なコードについても保証がない。この事実を、このリポの検査の保証に読み替えない

これらを隣接の読みとして対応地図に残し、本稿の運用規律には入れない。

## 非同一視

- 本稿の運用規律は、対応地図の等級ではない。等級の表は [rattle-correspondence.md](rattle-correspondence.md) §1 を変えない。
- 運用規律を移しても、正本4層の主張は増えない。デモを証明済みに格上げしない。
- Rattle の `requires` / `ensures` は、第4層の契約テスト（Pact / OpenAPI）ではない。
- Rattle の ghost 不変量は、Brand でも GoDP でもない。
- 本稿は Bend の Law ではない。Bend 稿の対象は閉じた純関数であり、本稿は Rattle から移す読みだけを扱う。
- 「検証済み」は、このリポジトリのデモ保証ではない。
- サーベイ §7 の形式検証整理へ吸収しない。サーベイの層定義は変えない。
- 導入手順、コンパイラ実行、デモの Rattle 移植は、本稿の対象ではない。

## 典拠

Rattle 側の一次文書に限る。二次解説の「証明された」修辞は、このリポジトリの主張にしない。性能値は本稿の運用規律に使わない。

- Anthropic. *Rattle*. GitHub. https://github.com/anthropics/rattle
- *Threat model*. https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md
- *A guide to Rattle*. https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md
- *AnTT*. https://github.com/anthropics/rattle/blob/main/antt/README.md
- Valauskas, M. (2026). *Three bugs in Anthropic's verified Rattle parser*. https://modulovalue.com/blog/bugs-in-a-verified-parser/ — 仕様と意図のずれの読みにだけ使う。対応地図 §5 と同じ限定である。
