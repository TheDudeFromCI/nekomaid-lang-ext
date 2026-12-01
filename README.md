# NekoMaid UI Language Support

This extension adds syntax highlighting support for [NekoMaid](https://github.com/TheDudeFromCI/neko-maid)
UI (`.neko_ui`) files.

## Features

Highlighting for the full NekoMaid language:

- Global and local variables: `var`, `local`, `input` and `$references`.
- Layouts and widgets: `layout`, `with`, `def`, `output` and `in`, with
  native widgets (`div`, `p`, `button`, ...) told apart from custom widgets.
- Styles and selectors: `style div +class !class`, `*` and conditional
  styles.
- Conditions and loops: `if`, `for local x of`, and `class name if ...`.
- Events and triggers: `emit ... on <interaction>`, `on <trigger>(...)`,
  with unknown interaction and trigger names marked as errors.
- Animations: `animation`, `keyframes`, and
  `play ... for ... at ... loop ... then play ...`.
- Expressions: numbers with units (`px`, `%`, `s`, `ms`, `deg`), colors,
  strings with escapes, lists, dicts, operators, `if ... then ... else`,
  field access and builtin functions.
- Line and block comments.

The editor also understands block comments, `[]` and `()` brackets, and
selects dashed names like `$god-mode` as a single word.
