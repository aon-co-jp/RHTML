# RHTML — Codex / ChatGPT

## Working in RHTML

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

Tokenize a heading containing `&amp;` and compare the start tag, decoded text and end tag with the expected sequence.

Test DOM construction separately from tokenization.

`&amp;` を含む見出しをトークン化し、開始タグ、復号したテキスト、終了タグの順序を照合します。

DOM 構築はトークン化と分けて検証します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.

## RHTML — proposal review / 設計案の確認

Preserve escaping and report malformed markup at the original line. Component syntax remains open.

エスケープを維持し、不正なマークアップを元の行番号で報告します。部品構文は未決です。

Check [PORTING.md](PORTING.md) and [POLICY.md](POLICY.md). Keep proposals separate from measured results. / 設計案と実測結果を区別します。 Maintain existing README translations together. / 既存の各言語版 README を同期します。

[Reaxt](https://github.com/aon-co-jp/Reaxt/blob/main/HYBRID.md) · [Rnpm](https://github.com/aon-co-jp/Rnpm)
