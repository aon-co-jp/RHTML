# RHTML — Codex / ChatGPT

## Working in RHTML

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

Tokenize a heading containing `&amp;` and compare the start tag, decoded text and end tag with the expected sequence.

Test DOM construction separately from tokenization.

`&amp;` を含む見出しをトークン化し、開始タグ、復号したテキスト、終了タグの順序を照合します。

DOM 構築はトークン化と分けて検証します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.
