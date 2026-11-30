# Changelog

# Unreleased

- JavaScript and shell code is highlighted, in code blocks (`js`, `javascript`, `sh`, `bash`, `shell`) and in rendered files (`.js`, `.mjs`, `.sh`, `.bash`): `SnippetLanguage::JavaScript` and `SnippetLanguage::Shell`. It needs a ColorTextEdit with these languages (the fork pthom/ImGuiColorTextEdit, branch imgui_bundle).
- Follows ColorTextEdit's key mappings, which replace `SetFindReplaceEnabled()` (its fork follows upstream since 2026-12-03). In a document, Ctrl+F in a code block still opens the document's search.
- `RichMd::ScrollToHeading()` scrolls the current document to a heading, given its title or its slug. By Mark Jansen @learn-more ([imgui_rich_md#6](https://github.com/pthom/imgui_rich_md/pull/6)).

# v1.1.0 (2026-12-01)

## Markdown

- The entities (`&amp;`, `&copy;`, `&#169;`, `&#x2192;`) show as their characters:
  - in the text, the headings and their slugs, and the search
  - an invalid codepoint gives U+FFFD, as in CommonMark

  By Mark Jansen @learn-more ([imgui_rich_md#1](https://github.com/pthom/imgui_rich_md/pull/1)).
- `==x==` is highlighted, as in Obsidian and Typora (`MarkdownOptions::highlight`, on by default). By Mark Jansen @learn-more ([imgui_md#3](https://github.com/pthom/imgui_md/pull/3), [imgui_rich_md#2](https://github.com/pthom/imgui_rich_md/pull/2)).
- A shorter form for `<sub>` and `<sup>`, as two options off by default:
  - `subscripts`: `H~2~O` (a strikethrough then needs `~~x~~`)
  - `superscripts`: `E = mc^2^`
  - the tour shows them

  By Mark Jansen @learn-more ([imgui_md#3](https://github.com/pthom/imgui_md/pull/3), [imgui_rich_md#2](https://github.com/pthom/imgui_rich_md/pull/2)).
- Every item of an unordered list gets the dot, whatever its marker (`-`, `*` or `+`), as CommonMark and GitHub render them. `-` and `+` showed their character. By Mark Jansen @learn-more ([imgui_md#2](https://github.com/pthom/imgui_md/pull/2)).
- md4c, the parser, follows its master of 2026-10-19, after v0.6.0:
  - URLs with a port, a query or parentheses are whole links (`http://localhost:8080/`)
  - code blocks keep their tabs

## Fonts

- `MarkdownFontOptions` takes the application's own fonts (`regularFont`, `boldFont`, ..., `codeFont`) instead of the font files. By Mark Jansen @learn-more ([imgui_rich_md#4](https://github.com/pthom/imgui_rich_md/pull/4)).
- The size of the code font:
  - `MarkdownFontOptions::codeSizeFactor` sizes it relative to `regularSize` (1 by default, kept above 0). Inline code sits on the baseline of the text around it.
  - `codeBlockSizeFactor` sizes the code blocks apart from inline code. E.g. inline code at 0.85, to blend into the text, and the blocks at 1. Negative by default: the same as `codeSizeFactor`.
  - `GetCodeFont()`, called while a block is drawn, gives the block's size.

  By Mark Jansen @learn-more, for `codeSizeFactor` ([imgui_rich_md#3](https://github.com/pthom/imgui_rich_md/pull/3)).
- `RichMd::GetFontOptions()` gives the font options of the current context:
  - their sizes (`regularSize`, `headerSizeFactors`, `codeSizeFactor`, `codeBlockSizeFactor`) may change at any time, and the next render follows. They were fixed at `CreateContext()`.
  - this works because, since Dear ImGui 1.92, a font renders at any size
  - the font files are read once, when the fonts are loaded

## Documents

- A document keeps the reader's place when the content above the view changes height, as in a web browser (`DocumentOptions::scrollAnchoring`, on by default). Before, a picture that loaded late above a heading pushed the text away after a jump.

## Menu and links

- `MarkdownCallbacks::OnContextMenu` adds the application's items to the menu of a right click on the text, at its end, below a separator. By Mark Jansen @learn-more ([imgui_rich_md#5](https://github.com/pthom/imgui_rich_md/pull/5)).
- In a browser, `RenderTextAsLink()` lets the page open the link from the click's own handler, as the markdown links do (the host's `TapOpensUrl`):
  - the link opens in a new tab, in Safari too
  - a link no handler takes goes through the application's `Platform_OpenInShellFn`, when it has one

## Safety, for a document from anyone

- Behavior change: an embed (`![[file]]`) reaches only the files beside or below the first document, and the embeds of one text stop at 8 MB. A caller that trusts the text widens the reach with the `root` argument of `ResolveTransclusions()` (`"/"`: any file).
- Behavior change: `OnOpenLink_Default` opens web addresses only (`http://` or `https://`, any case). `IsWebUrl()` tells them.
- In a browser, a link opened in a new tab gets no handle on the app's tab.
- An image path that names a host (`//host/share/a.png`, `\\host\share`) is a broken image.
- Mermaid: a diagram has at most 500 nodes and 5,000 links. Past that, it is an error.
- LaTeX: a formula past 64 M pixels is an error.

## Fixes

- The selection's highlight over inline code, `<sub>` and `<sup>` is as tall as the line, as over the text around them. By Mark Jansen @learn-more, for inline code ([imgui_rich_md#3](https://github.com/pthom/imgui_rich_md/pull/3)).
- The code editor shows a code block indented with tabs flush left, as one indented with spaces.
- `IMGUI_RICHMD_WITH_CODE_EDITOR` builds with RichMd as the top-level project: the fetched ImGuiColorTextEdit is compiled as C++17. It failed (`std::clamp`), since nothing set its standard.

# v1.0.0 (2026-10-21)

The first release of imgui_rich_md as a library of its own: rich Markdown for Dear ImGui, with text you can select and search, tables, code, images, LaTeX math and Mermaid diagrams, rendered inside your ImGui windows, between your widgets. It works with a stock Dear ImGui 1.92+ (C++17). The [README](README.md#features) lists its features.

## Where it comes from

- The renderer started as [imgui_md](https://github.com/mekhontsev/imgui_md) by Dmitry Mekhontsev.
- It grew inside [Dear ImGui Bundle](https://github.com/pthom/imgui_bundle), as its markdown renderer, from 2022.
- It now lives here. Dear ImGui Bundle 1.93 uses it as a library, and brings it to Python (`imgui_bundle.rich_md`).

## Highlights

- **Selectable text**: select with the mouse, copy with Ctrl+C or Cmd+C. A double click selects a word, a triple click a paragraph. A right click opens a menu: Copy, Copy as Markdown, Select All, Copy Link.
- **Documents**: `BeginDocument()` / `EndDocument()`, or `RenderDocument()`, show a long text with a table of contents, a search (Ctrl+F or "/"), anchor links and foldable headings.
- **Mermaid diagrams**: flowcharts, sequence and class diagrams, drawn natively with `ImDrawList`.
- **Widgets in the text**: `RegisterFencedBlockRenderer("lang", fn)` draws a fenced block of that language.
- **Narrative programming**: a source file carries its own narrative, which `RICHMD_RENDER_THIS_FILE("Name")` renders.
- **Hosts**: textures, assets, downloads and logging go through replaceable services (`RichMd::HostServices`).
- **Touch screens**: with `ImGuiConfigFlags_IsTouchScreen`, larger targets for a finger, and a button for the search.

## Coming from Dear ImGui Bundle's former renderer

- C++: the API is `RichMd::`, in `imgui_rich_md/rich_md.h`. In the bundle, the former include `imgui_md_wrapper/imgui_md_wrapper.h` and the namespaces `ImGuiMd` and `ImGuiMicroTeX` stay, as aliases.
- C++, breaking: the renderer class `imgui_md` (md4c's client) is internal.
- Behavior change: `Render()` removes the common indentation of the text, and resolves its transclusions. `RenderRaw()` renders the text as is.
- Python: the module is `imgui_bundle.rich_md`. `imgui_bundle.imgui_md` is the same module.
