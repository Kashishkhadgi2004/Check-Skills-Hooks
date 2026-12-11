---
name: push-with-formatting
description: Format and indent changed code in VS Code before every Git commit and push. Use whenever the user asks to commit or push code.
---

# Push With Formatting

Before committing or pushing code:

1. Inspect the repository status and changed files.
2. Preserve existing formatting conventions. Use the repository formatter if configured.
3. Otherwise, indent the changed files with two spaces:
   - HTML, CSS, JavaScript, TypeScript, JSON, YAML, and Markdown
   - Use four spaces for Python when no formatter configuration exists
4. Format only files changed for the user's request; do not reformat unrelated files.
5. Verify the formatted changes, then stage only the intended files.
6. Create a descriptive commit and push the current branch to the configured remote.
7. Report the formatted files, commit, branch, and remote result.

Never include secrets or generated files. Never push with `--force` unless the user explicitly approves it.
