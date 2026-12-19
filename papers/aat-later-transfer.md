# Rising Sea / SHIGURE から型防衛へ移す読み

本稿は、Nakahata (2026) の後続プレプリント Rising Sea と SHIGURE から、型防衛へ移せる分析的読みだけを、正本の外に記録する。保証の等級と対応地図は [aat-later-correspondence.md](aat-later-correspondence.md)。正本は [type-driven-defense-layers.md](type-driven-defense-layers.md)。AAT の主張等級とアンナプルナ以降の分析的読みの正本は [aat-bridge.md](aat-bridge.md)。観測面と対応面のカタログは [examples/observation-blind-change](../examples/observation-blind-change/)。

対象読者は、このリポの研究ノート読者である。移すのは読みだけである。このリポのレビュー運用は変えない。

本稿は導入手順を含まない。ArchSig、Lean、FieldSig は実行しない。デモも移植しない。後続論文の定理と実験は、このリポジトリの保証に数えない。対応地図の §1 等級と §5 非同一視は、本稿では変えない。

## 移す読み

後続論文の問いのうち、機構と等級を持ち込まずに読みとして残せるものを書く。各項は、正本4層の主張を増やさない。

### 観測と対応を分ける

Rising Sea は、何を読み、どの操作を保つかを先に固定する。表示が同じでも、更新が内部データを壊すことがある、と導入は書く。

正本側では、観測双子がこの分け方を既に持っている。`change.follow.json` と `change.no-follow.json` は同一の `observationReading` を持ち、差は `correspondenceReading` だけである。カタログでは `Observation` を `assertFit` に渡せない。移すのは、選んだ観測の一致と、比較の保存を別の欄に書く、という読みである。観測双子を比較保存条件の定理にはしない。

### 観測が同じでも次の判断が決まらないことがある

SHIGURE は、ある判断のために集めた観測が、次の判断にも足りるかを問う。同じ観測値を返す候補が複数残るなら、その観測だけでは次の操作が一つに決まらない。

正本側では、件数と各側の局所テストが同じでも、請求側が追随したかどうかは決まらない。追随すれば比較は保たれ、追随しなければ比較は壊れる。移すのは、通った観測スイートを、次の判断の完了と読まない、という読みである。観測ファイバーの計算も、共通修理の処方もしない。

### 正規化や因子 E は類比に留める

Rising Sea は、二つの経路の比較が可逆な比較と冪等な正規化に分かれる、と書く。このリポでは、因子 E を「観測に見えなくても比較を左右しうる整形がある」という類比に留める（[aat-bridge.md](aat-bridge.md) §8）。`toTicket` を因子 E と同一視しない。正規化定理の再現もしない。

### 通った局所検査を、全体の比較保存と読まない

後続論文も、局所の整合と大域の整合を分ける。このリポの既存の gluing 物語は、各 context が locally-ok でも結合で law が破れる、という失敗様式である。観測双子は、局所テストも選んだ観測も同じなのに対応だけが壊れる、という次の様式である。移すのは、この二段を混ぜない、という読みである。Čech 障害の計算はしない。

## 層への写像

接点は読みの近さであり、保証の同一視ではない。等級の表は対応地図 §1 を正とする。

| 正本側 | 移す読み | 移さないもの |
| --- | --- | --- |
| 第1層 CHL | 対応しない | 網羅検査を観測十分性の定理にすること |
| 第2層 parse / Brand | 境界で狭い型へ変換しても、比較の保存は別欄で見る | Brand を reading の定理にすること |
| 第3層 AAT | 観測と対応を分ける。選んだ観測だけでは次の判断が決まらないことがある | 再構成定理。scheme / stack。ArchSig 計測 |
| 第4層 PBT / 契約テスト | 通った観測スイートは、比較保存の証明ではない | 有限サンプルを観測十分性の定理に格上げすること |
| 層の外 | 後続論文はプレプリントであり、デモ保証ではない | Lean 宣言。Geth 実験。公開モノグラフの再現 |

## このリポの現状

観測と対応の分離は、既に次の成果物にある。本稿は JSON も TypeScript も足さない。

- [examples/order-pipeline/aat/change.follow.json](../examples/order-pipeline/aat/change.follow.json) / [change.no-follow.json](../examples/order-pipeline/aat/change.no-follow.json) — 同一の `observationReading`、異なる `correspondenceReading`
- [examples/observation-blind-change](../examples/observation-blind-change/) — 同じ `Observation`、対応は `assertFit` だけが見る
- [aat-bridge.md](aat-bridge.md) §8 — アンナプルナ以降の分析的読みの正本。本稿はこれを置換しない

デモが主張するのは、TypeScript の型検査、有限サンプルの PBT、教育的 AAT 写像までである。正本の層番号、§2 地図、§3 表は変えない。正本ファイル自体も変えない。

## 移さない保証

次は後続論文の利点であっても、このリポの型防衛へは移さない。対応地図 §3 が、正本4層にないものとして既に分けている。

- Rising Sea の再構成定理と、観測だけで比較保存が決まる条件の定理
- Čech 障害の計算と、診断の不変性の判定
- SHIGURE の scheme / stack、観測ファイバーの計算、観測十分性の定理
- 共通修理の処方と、最小費用編集
- ArchSig v0.6.0 による Geth 実験と、Lean 宣言
- 公開モノグラフの再現または追認

これらを隣接の読みとして対応地図に残し、本稿の移す読みには入れない。

## 非同一視

- 本稿の移す読みは、対応地図の等級ではない。等級の表は [aat-later-correspondence.md](aat-later-correspondence.md) §1 を変えない。
- 読みを移しても、正本4層の主張は増えない。デモを定理済みに格上げしない。
- 観測双子の1組は、比較保存条件の定理でも観測十分性の定理でもない。
- 本稿は [aat-bridge.md](aat-bridge.md) §8 ではない。§8 はアンナプルナ以降の分析的読みの正本である。
- 導入手順、ArchSig 実行、デモの移植は、本稿の対象ではない。
- サーベイ §7 の形式検証整理へ吸収しない。サーベイの層定義は変えない。

## 典拠

後続論文側の一次文書に限る。二次解説の修辞は、このリポジトリの主張にしない。定理番号や実験値は、本稿の移す読みに使わない。

- Nakahata, H. (2026). *Foundations of Algebraic Architecture Theory: A Rising Sea of Geometry, Transport, Comparison, and Reconstruction*. arXiv:2609.27638. https://arxiv.org/abs/2609.27638 。版 DOI https://doi.org/10.5281/zenodo.22913489 。概念 DOI https://doi.org/10.5281/zenodo.22913488 。Preprint。査読付き学術誌への掲載ではない。
- Nakahata, H. (2026). *SHIGURE: Connecting Software Architecture Analysis and Evolution in One Geometry*. arXiv:2612.22869. https://arxiv.org/abs/2612.22869 。版 DOI https://doi.org/10.5281/zenodo.25205222 。概念 DOI https://doi.org/10.5281/zenodo.25205221 。Preprint。査読付き学術誌への掲載ではない。scheme / stack を導入した AAT の版である。
- 対応地図: [aat-later-correspondence.md](aat-later-correspondence.md)
- ピンと非主張の正本: [AAT_PIN.md](../examples/order-pipeline/aat/AAT_PIN.md)、[aat-bridge.md](aat-bridge.md)
