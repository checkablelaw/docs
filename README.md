# Checkable Law documentation

The guides for [Checkable Law](https://checkablelaw.org), one Markdown file per page. Start with [the table of contents](documentation.md).

## Changing a page

Open an issue for a question or an error, or a pull request with the fix. [The contribution guide](https://github.com/checkablelaw/.github/blob/main/CONTRIBUTING.md) holds the rules every repository shares. This repository adds its own:

- Give each page one task or one subject, and a line in `documentation.md`.
- Run every command you add or change, and paste the output it printed. State the versions you ran it with at the end of the page.
- Link to a standard's text instead of restating its rules. The standard decides.
- Describe what a reader can use today. Keep instructions for anything unreleased out of this repository until its release.
- Link to another page by its file name, such as `[Installation](installation.md)`, so the link works on GitHub.

## Writing a page

The pages follow the shape of [Laravel's documentation](https://github.com/laravel/docs):

- Open with the list of sections, then say what the reader can do with this page.
- Introduce every code block with a sentence that says when the reader needs it or what it does.
- Show the default first and the options after it.
- Let the prose carry the reader from one step to the next. Keep tables for comparing things.
- Put a limit or a risk in a `> [!WARNING]` and an aside in a `> [!NOTE]`, beside the step it concerns.
- Write headings in sentence case, and leave out words such as "simply" and "easily".
- Mark a code block `sh`, `php` or `yaml` when a reader can run it, and `json` or `text` when it shows data or output. For code we wrote, the mark decides the licence.
- Add a line to [the list of works](CONTRIBUTORS.md#works-the-guides-use) when a page uses someone else's text, code or data.

## Licence

The text is under Creative Commons Attribution 4.0 International (CC BY 4.0). See [the licence](LICENSE.txt). The executable examples, the code blocks marked `sh`, `php` or `yaml`, are under [the Apache License 2.0](LICENSE-2.0.txt). What comes from elsewhere keeps its own licence. [The notice](NOTICE) says what falls under which.

To credit the text, write "Checkable Law documentation, The Checkable Law contributors, CC BY 4.0", link to the page you used and to [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and say whether you changed the text.

Copyright 2026 The Checkable Law contributors. Steddle Group B.V. maintains the documentation.
