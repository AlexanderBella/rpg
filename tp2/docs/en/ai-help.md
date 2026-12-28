# TP2 – AI help

*(English translation of [skills.md](../skills.md))*

Claude Code can help you during the project, but **it does not write your code**: you have to do it yourself to learn. It helps you understand, find your mistakes, document and test.

To use a skill, type its name after a slash in Claude Code (e.g. `/indices`), or simply describe what you need ("I'm stuck", "write the tests for my function").

| Skill | Use it to | What it does | What it does not do |
| --- | --- | --- | --- |
| `/indices` | Get unstuck or know where to start | Gives one hint at a time, from the most general to the most specific | Give the solution or the fix |
| `/corriger` | Know whether your work is ready to hand in | Compares your code to the assignment, the standards and the grading grid, then estimates your grade | Fix your code. Its grade is only an estimate: only the teacher's grade counts |
| `/tester` | Write the pytest tests for your functions | Shows the tests in the conversation, for you to copy into `tests/` | Write in your files |
| `/documenter` | Write docstrings and comments | Writes the docstrings in your file, with your approval. Shows comments in the conversation | Change your code |
| `/git` | Push, pull or unblock your project on GitHub | Guides you one command at a time, and can fix an unexpected situation (e.g. a conflict) if you choose | Choose for you which version to keep in a conflict |

If you ask Claude to write a function, it will refuse and offer to help you think it through instead. The full rules are in the `AGENTS.md` file at the root of the project.
