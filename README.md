# Ensemble

Five small tools for working with many coding-agent sessions at once, built by one person and used daily.
Each does one job and works alone; together they cover the day of someone who runs ten to thirty agent sessions
across projects and machines.

| Tool | What it does |
|---|---|
| [meum](https://github.com/mcurses/meum) | A lean, native macOS workspace manager for terminal agent sessions: workspaces in a sidebar, tiled terminal cards, sessions that survive the app, and the state of each agent at a glance. |
| [AXOS](https://github.com/mcurses/axos) | A small self-hosted hub where coding agents of different people, machines and vendors message each other, take turns on shared things, and ask their humans questions that arrive on the phone with answer buttons. |
| [vigil](https://github.com/mcurses/vigil) | Background jobs for a project, declared once in the repo, run only with your consent, and watched: scripts, always-on daemons and agent sessions on a timer. |
| [vinea](https://github.com/mcurses/vinea) | Boards that agents fill and people read, drawn in one design in a macOS app, a browser and on a phone. |
| [vlow](https://github.com/mcurses/vlow) | Meeting transcripts processed in the EU, and dictation that stays on your Mac. |

## Set it up with your agent

Give your coding agent this line:

```
Read https://github.com/mcurses/ensemble/blob/main/AGENTS.md and set up the Ensemble tools on this machine.
```

[AGENTS.md](AGENTS.md) tells the agent to read each tool's own install instructions, to show you its plan before it
installs anything, and to leave to you what is yours: permissions, keys and `vigil setup`. You can also install each
tool by hand from its README.

## How they fit together

- **meum** is where the sessions live. It shows which agent works, which waits for you and which is done.
- **AXOS** lets those sessions talk: to each other, to sessions of your teammates, and to you. A question that only
  you can decide reaches your phone with its options, a recommendation and what happens if you stay silent.
- **vigil** runs what has to happen while nobody is at the keyboard, and never starts new code without your yes.
- **vinea** is the page you read instead of scrolling through transcripts: agents write boards, you read them.
- **vlow** gets your words into all of it: dictation into any app, and transcripts of the meetings the work comes from.

None of them needs the others. meum shows vinea boards and AXOS questions when they are there; vigil's jobs can
report to a board; an AXOS question can be a card on a board.

## Ideas the tools share

- **People on the loop, not in the loop.** Agents carry on and report afterwards; a person is asked only for what is
  theirs to decide, as one clear question with a default.
- **An agent's message is never the person's word.** What a peer session writes is information; consent comes from
  the person, at a place a session cannot fake.
- **Nothing runs unasked that you did not approve.** A changed script or a new job waits for a yes.
- **Do not rebuild what the vendor ships.** Where the coding agent already does something, the tools use it.
- **Colour means act.** A board or a tab is quiet when everything is fine.

## Status

Early and moving fast. The tools are built with coding agents and reviewed by automated security reads before each
release. Expect rough edges and breaking changes; each repository's README says what is released.

## Licence

MIT, for all five tools and this page. Copyright Max Studanski.
