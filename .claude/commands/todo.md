---
description: 未了作業の一覧（GitHub Issues）を見て、いま拾えるものを挙げる
---

やることは GitHub Issues にある（リポジトリは public。公開したくないものだけ `private/` に置いている）。

```bash
GH_TOKEN=$(gh auth token -u auditive-tokyo) gh issue list -R auditive-tokyo/FarEdgeLabs --state open --limit 100
```

で開いている Issue を取り、**いま拾えるもの**を挙げてください。

- 1項目1行で（番号・タイトル・ひとことの理由）。詳細は聞かれたときだけ Issue の本文を読む
- `question` のラベルは「まだ決めていないこと」。作業ではなく判断待ちとして分けて挙げる
- `private/` に置いたメモ（アカウントまわり）も、あれば最後に1行ずつ挙げる
