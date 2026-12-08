# The sentence exam, closed book (2026-12-07)

The recorded exam of Sprint 808 (`examples/sentence-exam` in bashy) gives an
agent 18 situations and scores the command it writes: the arguments must
match the official sentence and the command must run. Until now the agent
always had the sentence list in front of it (open book). This run asks what
an agent knows, or can find, without it.

Two closed-book modes were added (`--book`):

- `none`: the agent gets the situation and nothing else.
- `link`: the agent gets the situation and the official link to the list,
  not its text.

## Result

One model of the lowest band in use (band 2, an Anthropic small model),
one delegated read-only turn per command, no retries.

| Mode | Passed of 18 |
|---|---:|
| `none` | 0 |
| `link` | 1 |

## What it shows

- **Nothing of the language is known in advance.** With no reference the
  model writes commands that look right and do not exist, for example
  `bashy messages list --unread` where the sentence is `bashy inbox`. It did
  not answer "no sentence fits" either; it guessed every time.
- **A link is not a reference.** Handing over the link changed one answer
  in eighteen. Whether the model could not fetch the page in a read-only
  turn or did not try was not separated in this run; for the agent arriving
  it comes to the same thing.
- So the first thing a newcomer needs is the text itself, delivered by the
  tool it already runs: `bashy inspect context` and the built-in guide, not
  a web address. That is what the open-book results of Sprint 807 measured.

## Limits

- One model, one run per mode. This is a first reading, not a comparison.
- The Google model was to be measured too, and there is no result for it.
  First its agent could not be started from the delegating command: the
  tool's sign-in file was not copied into the worker's own home. That was
  fixed the same day. With it fixed, a short delegated call answered, but
  the exam's turns ran to the five-minute limit without an answer; the cause
  is not yet known. The first attempt recorded a failure per situation for
  it before this was noticed; those records are void. The exam now treats
  an agent that cannot start as a fault of the run and records nothing.
- Results are recorded per mode under separate capability names
  (`tool-use-closed-none`, `tool-use-closed-link`), so they never mix with
  open-book results.
