# Checkable Law documentation

The guides for [Checkable Law](https://checkablelaw.org), one Markdown file per page. Start with [the table of contents](documentation.md).

## Changing a page

Open an issue for a question or an error, or a pull request with the fix. [The contribution guide](https://github.com/checkablelaw/.github/blob/main/CONTRIBUTING.md) holds the rules every repository shares. This repository adds its own:

- Give each page one task or one subject, and a line in `documentation.md`.
- Run every command you add or change, and paste the output it printed. State the versions you ran it with at the end of the page.
- Link to a standard's text instead of restating its rules. The standard decides.
- Describe what a reader can use today.
- Link to another page by its file name, such as `[Installation](installation.md)`, so the link works on GitHub.

## Writing a page

The pages follow the shape of [Laravel's documentation](https://github.com/laravel/docs):

- Open with the list of sections, then say what the reader can do with this page.
- Introduce every code block with a sentence that says when the reader needs it or what it does.
- Show the default first and the options after it.
- Let the prose carry the reader from one step to the next. Keep tables for comparing things.
- Put a limit or a risk in a `> [!WARNING]` and an aside in a `> [!NOTE]`, beside the step it concerns.
- Write headings in sentence case, and leave out words such as "simply" and "easily".
