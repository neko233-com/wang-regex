# wang-regex

[English](README.md) | 简体中文

纯 Wang 正则子集：字面量、`.`（不匹配换行）、`^`、`$`、`*`、`+`、`?`、`[...]`、`[^...]`、范围、`\d \D \w \W \s \S`。

## API

- `Find(pattern, text) -> RegexMatch`（`Ok`、`Error`、`Matched`、`Start`、`End`）
- `IsMatch(pattern, text) -> bool`
- `FullMatch(pattern, text) -> bool`
- `ReplaceAll(pattern, text, replacement) -> string`
- `Validate(pattern) -> string`（`""` 或错误码）

## 依赖示例

```toml
[dependencies]
RegexCodec = { git = "https://github.com/neko233-com/wang-regex", branch = "main" }
```

## 测试

```bash
wang test tests/Regex.test.wang
wang test --native tests/Regex.test.wang
```

0.2 canonical `RegexCodec`: bounded non-recursive bottom-up dynamic programming (no backtracking fallback); pattern ≤256 scalars, text ≤16384 scalars, combined work product ≤1048576, replacement ≤16384 scalars and output ≤1MiB UTF8 bytes. Supported only literals, dot (not CR/LF), ^/$ at edges, greedy */+/? and simple classes/ranges/ASCII dDwWsS escapes. Reject malformed/unsupported grouping, alternation, repetition braces, repeated quantifiers and invalid ranges; use escaped literals. Match offsets are Unicode scalar indices, not byte or grapheme offsets. Find reports explicit Error; ReplaceAllChecked returns typed error/no partial, convenience ReplaceAll leaves input unchanged on refusal. Anchors apply to original full text, zero-width replacement advances one scalar. Mac stock0 compiler1975465 strict primary5/5 and nineteen tiny independent Python re ASCII match/replacement comparisons; no new native/perf/complete regex guarantee.
