# ymacs

Emacs is the greatest malleable editor ever built, and it is trapped on a single-threaded C and
Elisp runtime designed in the 1980s. ymacs is an experiment in rebuilding it in Common Lisp on
[libyggterm](https://github.com/yggdrasilhq/libyggterm): real sidebars instead of split windows,
microsecond [ytrace](https://github.com/yggdrasilhq/ytrace) probes on redisplay and evaluation,
headless verbs an agent can drive, and an Elisp compatibility score measured out loud instead of
promised.

**The score, measured on 2026-09-08 against a pinned GNU ELPA corpus: 99 of 212 files load fully,
and 11,548 of 12,883 forms (89.6%) evaluate.** Method, numbers and the next blocker are in
[docs/elpa-compat-measurement.md](docs/elpa-compat-measurement.md).

[![CI](https://github.com/yggdrasilhq/ymacs/actions/workflows/ci.yml/badge.svg)](https://github.com/yggdrasilhq/ymacs/actions/workflows/ci.yml)

<!-- TODO: screenshot of ymacs in yggterm with the buffers sidebar and the M-x palette open -->

## Start using it

```sh
curl -fsSL https://raw.githubusercontent.com/yggdrasilhq/yggterm/main/scripts/install.sh | sh
ynpx @ygghq/ymacs
```

```bash
ymacs                                          # interactive session
ymacs path/to/file.lisp                        # open a file
ymacs --config ~/.config/ymacs/init.org        # a specific literate configuration
ymacs --eval "(+ 40 2)"                        # headless evaluation, for scripts and agents
```

## What is different

| | Classic Emacs | ymacs |
|---|---|---|
| **Core runtime** | C + Elisp bytecode | Common Lisp (SBCL/ECL) + an Elisp compatibility layer |
| **Surface** | X11, Wayland or a terminal grid | yggterm's document and sidebar surfaces, locally or over SSH |
| **Buffer list** | Splits the main window into `*Buffers*` | One collapsible sidebar rail |
| **Observability** | `elp.el`, the profiler | In-process `ytrace` probes |
| **Agent access** | An external socket or IPC workarounds | First-class headless verbs and buffer RPC |
| **Init file** | `init.el` | A literate Org book (`init.org`), tangled |

Keyboard macros record *commands*, never keystrokes, so a macro replays headless and cannot
re-record itself. `make-frame` opens a new yggterm row attached to the same daemon, the way
`emacsclient` attaches to `emacs --daemon`.

## What is real, and what is not yet

Real: the daemon/client split; sidebar panes (buffers, outline, which-key, project); the rope
buffer core with session persistence; named commands with interactive specs, prefix arguments and
a real `M-x`; the key input plane; the minibuffer as a command palette; frames as yggterm rows; Org
TODO cycling, checkboxes and navigation on a shared document model; a settings system generated
from the init book; kill-ring, undo, isearch and multiple-cursors modules; ytrace probes; builds
and CI on SBCL and ECL.

Not yet: `projectile`, `magit` and `treemacs` are name-only stubs. Org folding is point motion only
and the agenda scans lines rather than document nodes. Full ELPA compatibility is a target, not a
claim: see the score above. The audited ledger, with dates, is
[docs/spec-primitives.md §5](docs/spec-primitives.md).

## Where to go next

- **Design law:** [docs/spec-primitives.md](docs/spec-primitives.md) (Frame/Window/Buffer, the
  macro-safety law, config layering), [docs/architecture.md](docs/architecture.md)
- **Compatibility:** [docs/elpa-melpa-compatibility.md](docs/elpa-melpa-compatibility.md),
  [docs/elpa-compat-measurement.md](docs/elpa-compat-measurement.md)
- **Using it:** [docs/sidebar-and-buffers.md](docs/sidebar-and-buffers.md),
  [docs/manual.org](docs/manual.org), [init.org](init.org)
- **Agents:** [docs/agent-interaction.md](docs/agent-interaction.md), [AGENTS.md](AGENTS.md)
- **Emacs heritage:** [vendored Emacs manuals](docs/emacs-manual/README.md) and the
  [divergence ledger](docs/emacs-manual/divergences.org)

## License

Source is GPL-3.0-or-later; documentation is GFDL-1.3-or-later with no Invariant Sections or
Cover Texts ([LICENSE-GFDL-1.3](LICENSE-GFDL-1.3)). See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
and [TRADEMARKS.md](TRADEMARKS.md).
