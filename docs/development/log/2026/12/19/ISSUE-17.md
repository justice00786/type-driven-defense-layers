# LOG-ISSUE-17: Rattle の利点を運用規律として隣接ノートに書く

| 項目 | 内容 |
|------|------|
| ブランチ | `feature/issue-17-rattle` |
| カテゴリ | documentation |
| Issue | #17 |
| ログ ID | ISSUE-17 |
| 開始 | 2026-12-19 21:39 |
| 終了 | 2026-12-19 21:41 |
| 実稼働時間 | 2分 |

## 実装内容

- `papers/rattle-transfer.md` を新設し、移す規律と移さない保証を分けて書いた。導入手順は含めていない。parse 述語が実装ファイル内にある現状も分けた。
- `papers/rattle-correspondence.md` 冒頭に取り込みノートへのリンクを足した。§1 等級、§3、§6 非同一視は変えていない。
- ルート `README.md` の構成ツリーに `papers/rattle-transfer.md` を1行足した。
- `examples/fp-ts-and-pbt.md` §6 に取り込みノートへのリンクを足した。
- `papers/bend-law-grade.md` §6 に、取り込みノートとの役割分担を1項目足した。
- 正本 `papers/type-driven-defense-layers.md` は変更していない。

## 所感

- **効いた要因**: Issue の対象と非対象がファイル単位で固定されていたので、対応地図の等級と取り込みノートの運用規律を分けて書けた。
- **ボトルネック**: 「移さない保証」の末尾一文が回りくどく、レビュー後に読みやすく直した。
- **計画・想定との比較**: 受け入れ条件どおり、正本は変えず、検証は目視とした。`npm test` は走らせていない。

---
