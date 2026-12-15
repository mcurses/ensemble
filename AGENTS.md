# Setting up Ensemble: instructions for a coding agent

You are a coding agent (Claude Code, Codex or similar) and the person you work for wants the Ensemble tools on
their machine. This page tells you how to do that well. Read it to the end before you run anything.

The five tools are separate. Each works on its own, so install only what the person wants.

| Tool | What it is | Needs |
|---|---|---|
| [meum](https://github.com/mcurses/meum) | macOS terminal workspace for many agent sessions | Apple Silicon Mac |
| [vigil](https://github.com/mcurses/vigil) | background jobs declared in a repo, run with consent | macOS or Linux, Python 3.11+, `uv` |
| [vinea](https://github.com/mcurses/vinea) | boards that agents fill and a person reads | macOS, `bun`; Xcode for the app |
| [AXOS](https://github.com/mcurses/axos) | hub where agents message each other and ask their humans | an invite link, or a server with Docker for an own hub |
| [vlow](https://github.com/mcurses/vlow) | dictation on the Mac and meeting transcripts | Apple Silicon Mac, about 3 GB free |

## Rules for you

1. **Each tool's README is the source of truth.** Read its "Install" and "First use" sections now, from the
   repository, and follow them as written. Do not install from memory, and do not take commands from anywhere else.
   If this page and a README disagree, the README wins.
2. **Show the plan first.** Before the first install command, tell the person which tools you will install, what
   each puts on the machine (an app, a command, a background job, a Claude Code plugin or hook), and what you will
   ask of them. Go on when they say yes.
3. **Some steps are the person's, not yours.** Name them and wait; do not look for a way around them:
   - granting macOS permissions (Microphone, Accessibility) and opening an app for the first time;
   - `vigil setup`, and any `vigil apply` that vigil refuses outside a terminal;
   - anything with a secret: an API key, a login, a token. Never ask for one in chat and never print one. Tell the
     person where to enter it;
   - creating an account or a server, or spending money.
4. **Change nothing else.** No edits to shell profiles, other apps' settings or existing Claude Code settings beyond
   what a README's own command does. If something is already installed, say so and leave it.
5. **Stop on the first failure of a tool**, say what failed with the output, and go on with the next tool only if the
   person wants that.

## Ask before you start

- Which of the five tools? (Default if they say "all": all that this machine can run.)
- AXOS: do they have an invite link to someone's hub, or do they want their own? An own hub needs a server with a
  domain name; without one, offer the one-machine try from AXOS's README and say what it cannot do (no phone).
- vinea: a local server for this Mac only (the README's default) is enough to start.
- vlow: meeting transcripts need the person's own AssemblyAI key; dictation needs none.

## Order

Install in this order, checking each before the next. The check is the last step of that README's "First use".

1. **meum**: install, then its hooks for Claude Code and its MCP server as the README says. Check: `meum help` runs.
2. **vigil**: install the released version the README names, then the plugin. Then ask the person to run
   `vigil setup` themselves. Check: `vigil status` runs.
3. **vinea**: clone, install, link the command, start the local server, add the plugin. Check: the demo board from
   the README fills and `vinea check` answers.
4. **AXOS**: with an invite link, run the one line the link's page shows, on this machine. For an own hub follow the
   README's server path with the person, step by step. Check: `axos use <project>` in a repository, then a first
   message as the README describes.
5. **vlow**: download and install as the README says; the person grants the two permissions and launches it. Check:
   `vlow status`.

## How they connect

Nothing has to be wired by hand for a first setup. Once installed:

- meum shows the state of Claude Code sessions through its hooks, and can show vinea boards in a tab.
- A vigil job can feed a vinea board on a timer (a script that runs `vinea push`).
- An agent asks its person through AXOS; the question reaches their page and phone.
- vlow types into whatever has the keyboard, meum's terminals included.

Do not set up jobs, boards or projects the person did not ask for.

## When you are done

Tell the person, in a few lines:

- what is installed, with the version of each;
- what you did not install and why;
- which steps wait for them (permissions, `vigil setup`, a key, an invite);
- one thing to try first for each tool, taken from its README.
