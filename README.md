# Silver Language for VS Code

Syntax highlighting for the Silver language (`.ag` files).

Highlights:
- Keywords: `def`, `val`, `mutable`, `type`, `alias`, `interface`, `native`, `native library`, `intrinsic`, `private`, `if`, `else`, `while`, `for`, `in`, `match`, `return`, `fail`, `break`, `continue`, `is`, `with`, `module`, `import`, the wildcard `_`, and the contextual words `test "name"`, `forward import`, `conform` and `when`
- Line comments (`//`), nested block comments (`/* /* */ */`) and a `#!` shebang on the first line
- Strings with escapes (`\" \\ \n \r \t \0 \{ \} \u{1F600}`) and `{expression}` interpolation, including nested strings and blocks; unknown escapes are marked invalid
- Raw strings `r"\d+"` and `r#"say "hi""#`, multi-line strings (`"""` at the end of a line to `"""` on a line of its own, with escapes and holes) and raw multi-line strings (`r"""` ... `"""`, `r#"""` ... `"""#`)
- Character literals (`'a'`, `'\''`, `'\u{e9}'`)
- Numbers: integers, floats, scientific, hex (`0x1F`), binary (`0b1010_0101`)
- Types (uppercase names), primitives (`Int`, `Int8`–`Int64`, `UInt`, `UInt8`–`UInt64`, `Float`, `Float32`, `Float64`, `Char`, `String`, `Bool`, `Unit`, `Any`, `Never`), `Self`, optional `?`, array types `[T]`, dictionary types `[K: V]`, tuple types `(A, B)`, function types `(mutable A) -> B`, error unions `T ! E | F`, intersections `A & B`, type arguments `List<A>`, qualified types `std.time.Instant`
- Generics: type parameters and their bounds on `def f<T: Ord & Hash>(...)`, `type Box<T>(...)` and `interface Range<T>`, explicit type arguments on calls `f<Int>(x)`, and `if type T: Sized`
- Declarations: functions and their return types, product types and their fields, sum types with inline members and members of types of their own (`type R<T> = Ok(value: T) | :Other | Nothing`, also across lines), sums with shared fields (`type Planet(mass: Float) = Mercury(3.3e23) | Earth(5.97e24)`), `native type Handle`, aliases, interfaces, conformances with their type parameters (`conform<T> [T]: Json when T: Json`), selective and forwarding imports (`forward import a.b: c, D`), `native("symbol") def`
- Lambda parameters `(x: Int) => ...`, `Some`/`None`/`Ok`/`Error`, builtins (`print`, `printl`, `read`, `length`, `panic`, `panics`, `assert`, `expect`), calls and member access
- Operators including `=>`, `..`, `??`, `?.`, `?`, postfix `!`, `~`, bitwise and shift, wrapping arithmetic (`+% -% *%`), all compound assignment forms (including `~=` and `+%=`)

Also provides comment toggling, bracket matching, auto-closing pairs and brace indentation.

## Try it
The grammar comes from the [Silver repo](https://github.com/Lansatac/silver), which is a submodule in `silver/`, so clone with it:

```
git clone --recurse-submodules https://github.com/Lansatac/silver-vscode-plugin
```

In a clone made without it, run `git submodule update --init`. Until then nothing is highlighted, and packaging stops with an error. Then:

- Open this folder in VS Code and press F5 to launch an Extension Development Host, or
- Copy/symlink this folder into `~/.vscode/extensions/silver-language`, or
- Package it with `npx @vscode/vsce package` and install the `.vsix`.

## The grammar
The grammar is the Silver repo's `syntax/silver.tmLanguage.json`, which Silver's site uses too. It's based on the hand-written lexer and parser beside it (`syntax/source/silver/syntax/lexer.d` and `parser.d`) and the EBNF reference in its syntax notes. Change it there.

The submodule stays at one commit until it's moved. To move it to a Silver release, with the release's tag for `TAG`:

```
git -C silver fetch --depth 1 origin tag TAG
git -C silver checkout TAG
git add silver
```

Only the grammar goes into the `.vsix`, not the rest of the submodule.
