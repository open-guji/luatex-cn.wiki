[中文版](CTeX-Migration) | English Version

# Migrating from ctex to luatex-cn <sup>v0.4.7+</sup>

For people who already typeset Chinese documents with ctex (XeLaTeX or LuaLaTeX). luatex-cn implements ctex's user interface itself: the same package options, `\ctexset` keys and commands, without loading ctex.sty. Chinese text is set by luatex-cn's horizontal pipeline following the W3C *Requirements for Chinese Text Layout* (clreq).

Full example: [示例/现代横排·ctex迁移/迁移示例.tex](https://github.com/open-guji/luatex-cn/blob/main/示例/现代横排·ctex迁移/迁移示例.tex) ([PDF](https://github.com/open-guji/luatex-cn/blob/main/示例/现代横排·ctex迁移/迁移示例.pdf)). Implementation notes and test progress: [CTEX-COMPAT.md](https://github.com/open-guji/luatex-cn/blob/main/docs/CTEX-COMPAT.md).

## 1. Two ways to migrate

### Add one line (recommended)

Leave the document unchanged, add one line before `\documentclass`, and compile with `lualatex`:

```latex
\RequirePackage{luatex-cn}          % the only added line
\documentclass[zihao=-4]{ctexart}   % everything below unchanged
\ctexset{section/format += \centering}
\begin{document}
……
\end{document}
```

From then on `ctexart` / `ctexrep` / `ctexbook` / `ctexbeamer`, `\usepackage{ctex}`, and ctex loaded inside thesis classes are all handled by luatex-cn. `\@ifclassloaded{ctexart}` and `\@ifpackageloaded{ctex}` stay true, so templates take their ctex branch as before. thuthesis, pkuthss, elegantbook, ustcthesis, fduthesis and lshort-zh-cn are known to compile; the last three were compared page by page with ctex + XeLaTeX.

The line can carry options, e.g. `\RequirePackage[fontset=fandol]{luatex-cn}`; options the document itself gives to ctex come later and win.

### Change the import line

| Before | After |
|---|---|
| `\usepackage[options]{ctex}` | `\usepackage[options]{luatex-cn}` |
| `\documentclass[options]{ctexart}` | `\documentclass[options]{article}` + `\usepackage[heading]{luatex-cn}` |
| `\documentclass[options]{ctexrep}` | `\documentclass[options]{report}` + `\usepackage[heading]{luatex-cn}` |
| `\documentclass[options]{ctexbook}` | `\documentclass[options]{book}` + `\usepackage[heading]{luatex-cn}` |

## 2. Required packages and fonts

A full TeX Live / MiKTeX install has everything. A minimal install needs `fontspec`, `zhnumber`, the `ctex` bundle (only its standalone `ctexheading.sty` is used for headings) and, for `fontset=fandol` (the default outside Windows and macOS), the `fandol` fonts.

## 3. Compatibility

### Supported

| Area | Items |
|---|---|
| Classes | ctexart, ctexrep, ctexbook, ctexbeamer |
| Options | `fontset`, `zihao`, `linespread`, `heading`, `scheme`, `punct`, `space`, `autoindent`, `zhmap`, `today`, `fancyhdr`, `nofonts`, `nopunct`, `nospace`, `winfonts`, `adobefonts`, `GBK`, … |
| `\ctexset` | all heading keys (via ctexheading), names, `today`, `punct`, `space`, `autoindent`, `zihao`, `linespread`, `declarecharrange`, `clearalternatefont`, `resetalternatefont` |
| Font commands | `\setCJKmainfont` / `sansfont` / `monofont`, `\setCJKfamilyfont`, `\CJKfamily`, `\newCJKfontfamily`, `\songti` `\heiti` `\kaishu` `\fangsong` `\lishu` `\youyuan`, `\defaultCJKfontfeatures`, `AlternateFont` |
| Other commands | `\zihao`, `\ziju`, `\chinese`, `\zhnumber`, `\zhdigits`, `\CTEXnumber`, `\CTEXdigits`, `\today`, `\CTeX` |
| xeCJK | `\xeCJKsetup` keys CJKspace, CJKglue, CJKecglue, AutoFakeBold, AutoFakeSlant (others warn once) |

ctex's own test suite compiles in both modes: 182 / 182 with the import line changed, 185 / 185 with the one added line.

### Approximations

- `punct=CCT` and `punct=hangmobanjiao` are set as quanjiao.
- Redefining `\CJKglue` / `\CJKecglue` has no effect on spacing; use `\ltjsetparameter{kanjiskip=…, xkanjiskip=…}` or `\ziju{…}`.
- `\ccwd` is 1em of the current size.

### Not supported yet

- switching `fontset` in the middle of a document; `\ctexset{linestretch=…}`;
- xeCJKfntef / CJKfntef and ctex's `fntef` option (use luatex-cn's interlinear marks, see [Horizontal](EN:Horizontal));
- XeTeX-only features such as `\XeTeXinterchartoks`.

## 4. How the output differs from ctex

Glyphs, sizes, leading and heading formats match ctex + XeLaTeX. Inline details follow clreq, so line breaks can differ: adjacent punctuation is compressed, line-start/line-end prohibitions are stricter, a paragraph's last line keeps at least two characters, and CJK–Latin spacing is 1/4 em (also next to inline math, boxes and half-width brackets). For a result closer to xeCJK:

```latex
\horiSetup{
  adjacent-punct = natural,
  orphan-char    = false,
  kinsoku-level  = basic,
}
```

For luatex-cn's horizontal layout without ctex's sizes, headings and names, use `\usepackage[scheme=plain]{luatex-cn}` or `\usepackage{luatex-cn-hori}`.

## 5. luatexja documents

Documents written with luatexja can add the same line: `luatexja`, `luatexja-fontspec` and `luatexja-preset` are replaced by luatex-cn (as `scheme=plain`). `\setmainjfont`, `\newjfontfamily`, `\jfontspec` and the kanjiskip / xkanjiskip / autospacing / autoxspacing parameters of `\ltjsetparameter` work; JFM, `\jfont` and other Japanese-only features are ignored.
