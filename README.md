# GitHub-Markdown.tmbundle
Provides [GitHub Flavoured Markdown](https://help.github.com/articles/github-flavored-markdown/) extensions for TextMate.

## Features
- A "Preview" command using [Redcarpet](https://github.com/vmg/redcarpet) to render GitHub Flavoured Markdown.
- Code blocks (triple-backtick raw blocks) and syntax highlighting for various languages (others can be added trivially). There’s also a tab trigger for inserting raw blocks: Just type a single backtick (<kbd>`</kbd>) and then hit the tab key.
- Support and highlight GitHub Flavoured Markdown strikethroughs, tables, references, checkboxes and italics
- Support for embedded media: images, and `![](clip.mov)` / `![](take.mp3)` become playable video and audio; raw HTML such as `<video>`, `<audio>` and `<iframe>` passes through.
- Preview diagrams: a fenced ```` ```mermaid ````  block is drawn in the preview (the library is loaded from a CDN only when a document uses it; add other diagram languages in `Support/lib/diagrams.rb`)
- The preview follows the app appearance: under a dark appearance the page, code blocks (Gruvbox) and mermaid diagrams switch to dark colours
- Task lists: type `task` and hit tab to insert a `- [ ]` item aligned with the surrounding list, `done` and tab to check the box off as `- [x]`

You may change fonts by installing the [GitHub Flavoured Markdown Font Settings bundle](https://github.com/textmatelives/GitHub-Markdown-Font-Settings.tmbundle). Note: Textmate is a monospaced app.

## Installation

Check "Markdown (GitHub)" in TextMate 2’s Preferences:Bundles.

Alternatively:

```bash
mkdir -p ~/Library/Application\ Support/TextMate/Bundles
cd ~/Library/Application\ Support/TextMate/Bundles
git clone https://github.com/textmatelives/GitHub-Markdown.tmbundle
```

## Status
The above features are tested and working in TextMate lives.

[Issues and Patches welcome](https://github.com/textmatelives/GitHub-Markdown.tmbundle/issues).

## Maintainers
Originally created and maintained by [@MikeMcQuaid](https://github.com/MikeMcQuaid)

## License
GitHub-Markdown.tmbundle is licensed under the [MIT License](http://en.wikipedia.org/wiki/MIT_License). The full license text is
available in [LICENSE.txt](https://github.com/textmatelives/GitHub-Markdown.tmbundle/blob/master/LICENSE.txt).
