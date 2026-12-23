# syslui-highlight

Syntax colouring for [syslUI](https://github.com/sysl-lang/syslui)'s code editor: an implementation
of its `LineHighlighter` trait over grammars in the TextMate format, by way of
[`highlighter`](https://github.com/sysl-lang/highlighter). A file's extension picks the grammar.

```hocon
dependencies {
  syslui-highlight { git = "github.com/sysl-lang/syslui-highlight", version = "0.2.0" }
}
```

The module is `sh.sysl.ui_highlight`. A program naming this package gets syslUI and the highlighter
with it.

## Using it

```scala
import sh.sysl.ui.{code_editor, document, plain_highlighter}
import sh.sysl.ui_highlight.{light_palette, textmate_highlighter}

val hl = textmate_highlighter("sysl", light_palette()).unwrap_or(plain_highlighter())
val editor = code_editor(document(text), 1, highlighter = hl)
```

| function | answers |
|---|---|
| `textmate_highlighter(extension, palette = dark_palette())` | `Option[&LineHighlighter]` — `None` for an extension `highlighter` carries no grammar for (`sysl`, `avin`, `lavin`, `md`, `markdown` with its fenced code, `hocon`, `conf`, `rs`, `py`, `ts`, `js`, `json`, `yml`, `sh`, `html` with its `<style>` and `<script>`, `xml`, `css`, `go`, `c`, `cpp`, `sql`, `toml`, …) |
| `textmate_from_json(grammar, palette = dark_palette())` | `Result[&LineHighlighter, string]` — over a `.tmLanguage.json` text the program read itself, alone: another grammar it includes by name is not looked for |
| `textmate_from(h, palette = dark_palette())` | `&LineHighlighter` — over a `highlighter.Highlighter` already loaded, such as one from a `Registry` of the program's own |
| `dark_palette()`, `light_palette()` | One Dark and One Light, for syslUI's `dark()` and `light()` |
| `Palette(keyword, string, comment, number, type, function, variable, punctuation, styles = Styles())` | a caller's own colours, `0xRRGGBB`, and which are bold or italic |
| `palette.styled(styles)` | the same colours with those styles |
| `Styles(keyword = …, string = …, …)` | a syslUI `FontStyle` for each category, the regular one for any not named |

Each token's category is `highlighter`'s `category_of_scopes`; a token with none gets no span and is
drawn in the theme's ink. Neighbouring tokens of one colour and one style are one span, and a span's
offsets are bytes, on character boundaries.

Both shipped palettes are colours alone. Bold keywords and italic comments are a caller's to ask for:

```
import sh.sysl.ui.font_style
import sh.sysl.ui_highlight.{Styles, dark_palette, textmate_highlighter}

val styles = Styles(keyword = font_style(bold = true), comment = font_style(italic = true))
val hl = textmate_highlighter("sysl", dark_palette().styled(styles))
```

## States

The editor's state is an `int` and the tokenizer's is a stack of open constructs. The highlighter
keeps the stacks and hands out a number for each distinct one, equal stacks getting the same number,
so the editor's early stop works: an edit inside a row whose leaving state is unchanged
re-highlights that row alone. The state before the first row is `0`.

A row the tokenizer refuses, or a number this highlighter never handed out, is drawn plain and leaves
the state it was given.

## Why it is not part of syslUI

The highlighter matches with Oniguruma, a system library found through pkg-config, and a link
directive is never pruned: in syslUI's manifest it would put `-lonig` on the link line of every
program using syslUI, editor or not — the same reason SDL3 lives in `syslui-sdl`. Oniguruma must be
installed (`brew install oniguruma`).

## Tests

`sysl test .` — the colours of sysl, avin and Literate Avin lines; a block comment and a triple-quoted
string carried across rows; interning; refusals; UTF-8 byte offsets; and a syslUI code editor driven
headlessly, counting the rows it highlights after each edit.

## Licence

ISC — see `LICENSE`.
