# Style Guide(s)

Consistent style is important for the discoverability and maintainability of any project. In general it doesn't matter what the style guide *is* as long as a) there is one and b) everyone follows it. Therefore our style guide is fluid.

## General rules

1. Leave as you find: if a file uses the wrong line-ending or wrong indentation, do not mix in the "correct" indentation. Instead have one commit which fixes the whitespace and one which implements the feature. If in doubt, copy what is there.
2. Learn how to configure your editor: I recommend using [editorconfig](http://editorconfig.org) for specifying simple options such as indent style, size and line endings. Install the plugin for your favourite editor.

## Specific rules

### Documentation

Use [Github flavoured markdown](https://help.github.com/articles/github-flavored-markdown/) for documents in the repo unless there is a good reason not to.

Each logical sub-module should have a README file.

Write to yourself in 3 months time. Important things to include:

1. What this code does. (But not necessarily *how*.)
2. Why it does it.
3. How one runs/tests it.

### Commits

Read [how to write a good commit message](http://chris.beams.io/posts/git-commit/). Remember:

1. First line is a summary. Conventionally this does not start with a capital letter. (Rationale: the summary is intended to appear grammatically as if it follows a colon. E.g. "Bob's commit 7: add foo".)
2. Add a line-break.
3. Remaining lines are paragraphs describing the commit.

General guidelines:

1. Use present tense ("add foo" not "added foo").

### C++

The [Google style guide](https://google.github.io/styleguide/cppguide.html) is as good as any.

### Python

The [Google style guide](https://google.github.io/styleguide/pyguide.html) is a good addition to [PEP8](https://www.python.org/dev/peps/pep-0008/). **Do not be a PEP8 Nazi.** It is a guide, not a rule book.