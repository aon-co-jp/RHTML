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

## Open choice / 未決の選択肢

Compare a single approach with a hybrid and selective reuse. Explain the added maintenance cost for solo and team projects. Keep the following trial provisional. / 単独採用、併用、長所だけを取り入れる案を比較し、個人・チーム別に保守負担を示します。以下は未決の試行案です。

Prototype both on one form. Share a representation only if escaped output and diagnostic locations agree.

同じフォームで両方式を試し、エスケープ後の出力と診断位置が一致する場合に中間表現の共通化を検討します。
