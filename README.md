## duke-labs4343

This account is new, from December 2026. It is where I publish what I build with the help of AI.

### [revertest](https://github.com/duke-labs4343/revertest)

Your tests pass. Which parts of the change would they miss?

revertest undoes each part of a change and runs the tests again. If they still pass, nothing checks
that part. Then Grok writes the missing test, and it only counts if it fails without that part.

[![Undoing each part of a real commit. The tests notice four of the five new methods.](https://raw.githubusercontent.com/duke-labs4343/revertest/main/docs/demo.gif)](https://github.com/duke-labs4343/revertest)

- **[Try it in your browser](https://duke-labs4343.github.io/revertest/)**, on real commits. Nothing to install.
- **[A plugin for Grok Build](https://github.com/duke-labs4343/revertest/blob/main/docs/plugin-run.md).**
  From one line, Grok went through a commit in xAI's own SDK with 45 parts, wrote a test for the gap
  that matters, and explained why three others need none.
- **[Grok on 14 real gaps](https://github.com/duke-labs4343/revertest/blob/main/docs/live-run.md).**
  Nine of its tests held up in one run, for $1.28.
- **[Notes on 76 commits of 18 projects](https://github.com/duke-labs4343/revertest/blob/main/docs/field-notes.md)**,
  such as click, cobra and fastify, and what revertest got wrong along the way.

revertest was built with a lot of help from Claude Code, and its README says how far it has been
tested.
