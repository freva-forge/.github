# Contributing to freva-forge 🔨

Thanks for stopping by! 👋 freva-forge collects community analysis tools
for [Freva](https://github.com/freva-org/freva-nextgen). Whether you want
to share a tool, improve one, or just ask a question, you're welcome here.

> [!NOTE]
> 🚧 freva-forge is still being planned and the tool system is a
> prototype. The steps below describe where we're heading; some of the
> pieces (like `staged-tools`) don't exist yet. Feedback on the plan is
> one of the most useful contributions right now!

## 💬 Asking and suggesting

- **A question, an idea, a tool you'd like to see?** Open an issue in the
  repo it's about, or in [`.github`](https://github.com/freva-forge/.github/issues)
  if it's about freva-forge as a whole.
- **A bug in a tool?** Open an issue in that tool's repo. The template
  asks for the run id: `freva-client tool history` shows it.
- **A security problem?** Please don't open an issue, see
  [SECURITY.md](SECURITY.md). 🔒

## ✨ Sharing a new tool

A tool is a program that reads a JSON file and writes its results to a
folder, plus a manifest that describes it. Any language works; most
tools are Python.

1. 🍴 Fork `staged-tools` *(coming soon)*.
2. 📁 Copy `tools/example/` to `tools/<your-tool>/`. It needs:

   | File | What |
   |---|---|
   | `freva-tool.toml` | the manifest: name, version, parameters, how to run it |
   | `pixi.toml` | the environment the tool needs |
   | `.freva-forge.toml` | you and any co-maintainers (GitHub handles), and the licence |
   | `src/` | the code |
   | `tests/` | at least one run on small sample data |

3. 📬 Open a pull request. CI checks the manifest, builds the
   environment and runs your tests.
4. 🧐 A reviewer from [@freva-forge/reviewers](https://github.com/orgs/freva-forge/teams/reviewers)
   goes through it with you.
5. 🎉 When it's merged, `freva-forge/<your-tool>` is created and you're
   its maintainer.

The [guide to writing a tool](https://freva-nextgen.readthedocs.io/en/latest/tools/writing/)
explains the manifest, the job input and results.

### What reviewers look for

- **An open-source licence** (MIT, BSD, Apache-2.0, GPL, ...).
- **Searches as parameters.** Data the tool needs comes through
  `databrowser` parameters, not a search inside the code, so every run
  records exactly which files it used.
- **Results in the output folder** only, listed in `freva-results.json`.
- **No secrets, no network calls** during a run (no downloads, no
  uploads); everything the tool needs comes from its environment.
- **A locked environment** that CI can build.
- **Tests** that run in a few minutes on small data.
- **Helpful text:** a summary, help for every parameter, an `error_hint`
  saying where users can get help.

It's a conversation, not an exam: if something's missing, we'll help
you get there. 🤝

## 🔧 Improving an existing tool

Open an issue or a pull request in the tool's repo. Its maintainers
review and merge. A release is a new tag (with the manifest's `version`
bumped); Freva servers choose when to install a new version.

## 🧑‍🔧 Maintaining a tool

As a maintainer you look after issues and pull requests, keep the tool
working, and release new versions. When the template changes, a bot
opens a pull request to bring your repo up to date; please review it.
If you can't look after a tool any more, just say so in an issue and
we'll find a new home for it.

## 📜 Code of conduct

Everyone taking part in freva-forge follows our
[Code of Conduct](CODE_OF_CONDUCT.md). Be kind. 💚
