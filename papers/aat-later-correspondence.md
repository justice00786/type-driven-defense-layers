# Rising Sea / SHIGURE との主張対応

本稿は、Nakahata (2026) の後続プレプリント Rising Sea と SHIGURE の主張と、正本4層および既存の観測双子との接点および非同一視を、正本の外に記録する。正本は [type-driven-defense-layers.md](type-driven-defense-layers.md)。AAT の主張等級とアンナプルナ以降の分析的読みの正本は [aat-bridge.md](aat-bridge.md)。観測面と対応面のカタログは [examples/observation-blind-change](../examples/observation-blind-change/)。型防衛へ移す読みは [aat-later-transfer.md](aat-later-transfer.md)。

対象読者は、このリポの研究ノート読者である。本稿は対応地図であり、導入手順は含まない。ArchSig、Lean、FieldSig は実行しない。デモも移植しない。後続論文はプレプリントであり、査読誌掲載でもデモ保証でもない。局所–大域の能力証明の公開典拠は、引き続き SAGA である。

Rising Sea は AAT の基礎として、幾何、輸送、比較、再構成を扱う。SHIGURE は scheme / stack を導入した AAT の版であり、設計、試験設計、検証と修理、仕様変更を一つの幾何の上でつなぐ、と書く。本稿が扱うのは、そのうち観測と比較、および観測が次の判断に足りるか、という問いへの分析的読みである。

保証の等級は [aat-bridge.md](aat-bridge.md) §1、非主張は同 §6、観測双子の直接写像は同 §8 を変えない。本稿は §8 を置換しない。

## 共通すること

後続論文とこのリポは、選んだ観測と、変更が保つべき対応を分けて読む。

Rising Sea は、何を構造とみなし、どの操作と法則を保つか、という選択を reading と呼ぶ。表示だけを見るか、更新と内部データまで見るかで、許される変更が変わる、と導入は書く。このリポの観測双子も、件数と各側の局所テストを `observationReading` に置き、表示セントと請求セントの等式を `correspondenceReading` に置く。

SHIGURE は、観測が同じ値を返す候補の集まりを観測ファイバーと呼び、その観測が次の判断に足りるかを問う。このリポのカタログも、同じ `Observation` を返す提案 A と B を分け、対応の判定は `assertFit` に残す。

どちらも、局所が通ったことと、比較や次の判断が決まったことを同一視しない、という向きでは近い。等級と機構は違う。

## 異なること

どこまで保証するかと、検査が届く範囲は異なる。

| 観点 | Rising Sea / SHIGURE | 型防衛（正本4層） |
| --- | --- | --- |
| 保証の等級 | 再構成、比較保存の条件、観測十分性、scheme / stack を定理または計測として扱う。Lean 宣言や ArchSig 実験もある | 正本デモが主張するのは、TypeScript の型検査、有限サンプルの PBT、教育的 AAT 写像までである。後続論文の等級は層の外に置く |
| 観測の役割 | 観測だけで比較保存が決まる条件、および観測が次の判断に足りる条件を定理にする | 選んだ観測面では一致し、対応面では分かれる1組を展示する。条件の定理化はしない |
| 対象 | 幾何、輸送、比較、再構成、開発サイクル全体、Geth 実験 | 注文デモの教育的写像と、観測双子のカタログ |
| ツール | ArchSig v0.6.0 による計測を論文側で使う | デモは ArchSig / Lean / FieldSig を実行しない |

後続論文の定理や実験を、このリポジトリのデモ保証に読み替えない。

## 1. 等級

| 等級 | 意味 | 本リポでの扱い |
| --- | --- | --- |
| Formal theorem | Lean で証明された命題 | **扱わない**。[aat-bridge.md](aat-bridge.md) §1 と同じ |
| Certified bounded inference | 明示仮定のもとでの境界付き推論 | **扱わない** |
| Analytic reading | 既に構成された対象の読み方 | 本稿と観測双子の主領域 |
| 実装上の静的保証 | TypeScript の型検査 | L1 / L2 デモ |
| 確率的実証 | 有限サンプルの PBT・契約スキーマ | L4 デモ |

正本の層番号は増えない。観測双子の1組を、後続論文の定理の再現にはしない。

## 2. 対応地図

正本側の各接点と、同一視しないものを書く。接点は読みの近さであり、保証の同一視ではない。

| 正本側 | 後続論文側の読み | 同一視しないもの |
| --- | --- | --- |
| 第3層の教育的写像 | reading を固定したうえでの構造の比較 | 再構成定理。局所記述から全体を同型まで戻すこと |
| `observationReading` | 選んだ観測 | ArchSig の measurement packet。比較保存条件の計算 |
| `correspondenceReading` | 比較が保たれるか | 比較保存を観測だけで決める条件の定理 |
| カタログの `Observation` | 同じ観測値を返す候補 | 観測ファイバーの計算。観測十分性の定理 |
| `assertFit` | 次の判断に使う対応 | 共通修理の処方。最小費用編集 |
| 因子 E（§8 の類比） | 観測に見えなくても比較を左右しうる整形 | 正規化と可逆比較への分解定理 |
| scheme / stack | 対応しない | SHIGURE が導入した幾何。デモの層番号には入れない |

既存の gluing 物語（局所 OK・結合 NG）は置換しない。観測双子は、その次の失敗様式を足したまま残す。

## 3. 後続論文にあって型防衛にないもの

型防衛の正本デモが主張するのは、型検査、有限サンプル、教育的写像までである。後続論文が足しているのは、条件の定理化と、それを計算や実験へ運ぶ鎖である。次は正本4層の主張にはない。

### 3.1 観測だけで比較保存が決まる条件

Rising Sea は、観測だけで比較保存が決まる条件を扱う。このリポが持つのは、選んだ観測が同じでも対応だけが分かれる1組である。1組の展示は、条件の必要十分や分類の再現ではない。

### 3.2 観測が次の判断に足りる条件

SHIGURE は、ある判断のために集めた観測が、次の判断にも足りるかを問う。観測ファイバー上の候補がすべて要求を破るなら、どの候補かを特定せずに違反を診断できる、と書く。修理の処方には、ファイバー上のすべてに同時に効く操作が要る、とも書く。このリポは、同じ観測から追随の有無が決まらない1組を見せるところまでである。

### 3.3 再構成、scheme / stack、実験

Rising Sea の再構成定理、Čech 障害の計算、SHIGURE の scheme / stack、ArchSig による Geth 実験は、このリポの対象ではない。公開モノグラフの再現もしない。

## 4. 型防衛にあって後続論文の再現ではないもの

対応を一方だけにしない。このリポは、TypeScript 上の段階的な型防衛、有限サンプルの PBT、教育的 JSON を持つ。後続論文の側の再構成や観測十分性を、これらのデモが置き換えることはない。逆に、デモの観測双子を後続論文の実験結果とも読まない。

## 5. 非同一視

- 観測双子の1組は、Rising Sea の比較保存条件の定理ではない。
- カタログの `Observation` は、SHIGURE の観測ファイバーの計算ではない。
- `assertFit` は、共通修理の処方でも最小費用編集でもない。
- 因子 E は [aat-bridge.md](aat-bridge.md) §8 の類比のまま残す。正規化定理と同一視しない。
- SHIGURE の scheme / stack は、正本第3層のデモ保証ではない。
- ArchSig の計測は、Lean 定理でもこのリポの検査結果でもない。
- 後続プレプリントは査読誌掲載ではない。SAGA を局所–大域の能力証明の公開典拠から外さない。
- 本稿は [aat-bridge.md](aat-bridge.md) §8 を置換しない。アンナプルナ以降の分析的読みの正本は §8 のままである。
- サーベイ §7 の形式検証整理へ吸収しない。サーベイの層定義は変えない。

## 典拠

後続論文側の一次文書に限る。二次解説の修辞は、このリポジトリの主張にしない。定理番号や実験値は、本稿の対応地図に使わない。

- Nakahata, H. (2026). *Foundations of Algebraic Architecture Theory: A Rising Sea of Geometry, Transport, Comparison, and Reconstruction*. arXiv:2609.27638. https://arxiv.org/abs/2609.27638 。版 DOI https://doi.org/10.5281/zenodo.22913489 。概念 DOI https://doi.org/10.5281/zenodo.22913488 。Preprint。査読付き学術誌への掲載ではない。
- Nakahata, H. (2026). *SHIGURE: Connecting Software Architecture Analysis and Evolution in One Geometry*. arXiv:2612.22869. https://arxiv.org/abs/2612.22869 。版 DOI https://doi.org/10.5281/zenodo.25205222 。概念 DOI https://doi.org/10.5281/zenodo.25205221 。Preprint。査読付き学術誌への掲載ではない。scheme / stack を導入した AAT の版である。
- ピンと非主張の正本: [AAT_PIN.md](../examples/order-pipeline/aat/AAT_PIN.md)、[aat-bridge.md](aat-bridge.md)
