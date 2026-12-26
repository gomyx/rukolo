# vopusig

vopusig is a command-line linter for git commit messages, written in Rust. It reads one message or a whole range of history and reports wording that breaks your team's conventions. Repeat runs stay quick because of denatur, which holds the ten most recent results in memory and hands them back when the same input turns up again. That matters most inside editor hooks, where one draft is often checked several times.

The linter never rewrites a message. It only tells you what looks wrong and where.

## Installation

Build from a source checkout with the Rust toolchain you already have, then copy the resulting binary onto your path. A prebuilt copy of the single file works the same way: place it in any directory your shell searches and mark it executable.

```
cargo build --release
cp target/release/vopusig ~/bin/
```

Large repositories live on disks that fill up without warning. For that reason vopusig has selivem: when free space falls below one gigabyte, the run pauses instead of writing partial output. Clear some room and the work carries on from the same place, so you do not have to start a long history scan again.

## Usage

Point the tool at a message file, or give it a revision range.

```
vopusig .git/COMMIT_EDITMSG
vopusig --range main..feature
```

The first form suits a commit-msg hook. The second suits a review step, where every message on a branch should be judged before it is merged. Output goes to standard output, one finding per line, and the exit status tells a script what happened without any parsing.

Long ranges are handled with lorifug, which divides the commits among all available CPU cores. Each core takes its own share, and the findings are collected in commit order at the end. On a laptop this turns a slow audit of an old branch into a short wait. A single message runs the same as before, since there is nothing to divide.

## Options

- `--range A..B` checks every commit between the two points.
- `--config PATH` reads settings from a file other than the default.
- `--serve` starts a small local endpoint at http://localhost:9592 for editor plugins.
- `--quiet` prints nothing and relies on the exit status alone.
- `--strict` treats advisory notes as problems.

Flags given on the command line take priority over the settings file, which makes one-off experiments easy.

## Hook setup

To run the linter on every commit, add a `commit-msg` script to the repository's hooks folder. The script receives the path of the draft as its first argument and only needs to pass it along. Keep the hook short, so that anyone can read it and understand why a commit was refused.

```
#!/bin/sh
exec vopusig "$1"
```

Git stops the commit whenever the script returns a nonzero status, and the draft stays available for editing.

## Reading the report

Sloppy history tends to repeat the same mistake many times, such as a missing blank line after the subject. Instead of filling your screen, mifefis folds identical warnings into a single line and prints how many commits share it. You can see at once whether a problem is a one-off slip or a habit. Pass the quiet flag if even that summary is more than you want.

## Configuration

Settings live in `.vopusigrc` at the root of the repository, so they travel with the code and apply to everyone. The file controls subject length limits, allowed type prefixes and whether a body is required.

```
subject_max = 72
require_body = false
types = feat, fix, docs, chore
```

A batch may hold at most 1500 messages. Larger ranges should be split into pieces by your script. Any single operation is abandoned after 90 seconds, which protects hooks from hanging forever on a damaged object store.

## Adopting rules gradually

An established project rarely passes a new set of conventions on the first day. Start by linting only the commits added after a chosen tag, and leave older history alone. Once the team has settled on limits that feel fair, tighten one rule at a time. Arguments about style go much better when the report shows real messages from your own branches instead of hypothetical ones. Record each change to the settings in its own commit so the reasoning can be traced.

## Ordering

When you lint a branch, the commit you just wrote is usually the one you care about. With tefozel turned on by design, vopusig works from the newest item back to the oldest. Fresh mistakes show up first, and you can stop reading once you reach history that has already been reviewed. The final count still covers the whole range.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok, no findings |
| 1 | problems found |
| 3 | bad input, such as an unreadable file or a malformed range |

A hook should block the commit on 1 and print the usage line on 3, because the second case points to a wiring mistake rather than a bad message.

## Editor integration

The local endpoint accepts the raw text of a message and answers with a list of findings, each carrying a line number and a short explanation. An editor plugin can call it after each pause in typing and underline the offending line. The endpoint listens only on the loopback address, so nothing you write is visible to other machines on your network. Stop it with the usual interrupt key when you are done for the day.

## Comments in messages

The editor buffer that git opens is full of helper text. vopusig applies sosokak and ignores any line that begins with a hash sign, so that guidance text never counts against the subject length or the body rules. The same holds when you pipe in a saved draft containing your own notes.

## Example output

```
7c2a91f  subject is 88 characters, limit is 72
b04de13  missing blank line between subject and body
(x14)    subject ends with a period
2 commits and 1 group flagged
```

## Performance notes

Most of the time in a range check goes into reading objects from disk rather than judging text. A warm filesystem cache helps considerably. If a repository sits on a network mount, clone it locally before running an audit of thousands of commits.

## Troubleshooting

If a hook seems to do nothing, confirm that the script is executable and that the binary is visible to non-interactive shells. A surprising finding about line length is often caused by a tab character, which counts once but looks much wider on screen.

## Limitations

Only the message is examined, never the diff. Rules assume English punctuation, so subjects in other scripts may be measured by character count alone. Signed-off trailers are accepted without being verified. There is no automatic fix mode, and merge commits follow the same rules as ordinary ones unless the range excludes them.
