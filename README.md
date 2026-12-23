---
name: dhnt
description: Learn the dhnt language — the fixed sentences and words every agentic tool uses to work with a person and with other agents on a dhnt system — and build or test its Go reference implementation. Use when you meet dhnt or bashy for the first time, need the command for a situation (arriving, finding out, asking a person, talking to another agent, repairing), or need the exact meaning of a dhnt word.
type: dag
default: help
---

# dhnt

> **AI agent?** Learn the sentences from the official list:
> https://raw.githubusercontent.com/dhnt/dhnt/master/sentences.md

**dhnt bashy: your tools, apps and team, the same in every AI assistant.**
Public beta. No POSIX certification claim is made. Start at [dhnt.io](https://dhnt.io/); the whole stack is one clone at [dhnt/bashy](https://github.com/dhnt/bashy).

**This repository: the words and sentences people and agents share.**

| Layer | What it is |
|---|---|
| **[bash](https://github.com/qiangli/bash)** | Everything works the same on every computer you own. It is a pure-Go GNU Bash 5.3 with the POSIX utilities in one binary for Windows, macOS and Linux, 86/86 on Bash's own test suite. |
| **[Bash#](https://github.com/bashsharp/bashsharp)** | A recipe your assistant can both read and run. It is Bash plus typed Go, fenced Python, TypeScript, Rust and others, with contracts that check a model's output, so one file is both script and skill. |
| **[bashy](https://github.com/qiangli/bashy)** | What you install: every assistant you use gets the same tools and apps, and when something doesn't fit you ask for a change, only your version changes, and undo is one step. bashy's own commands take `--json` and `--dry-run`, every command is also an MCP tool, and `weave` runs agents from several vendors on one repo, each in its own git workspace. |
| **[outpost](https://github.com/qiangli/outpost)** | Connects your computers and the people you work with, while your apps and files stay on your machines. It is a peer link between your hosts for shared apps, pooled local models and agents that message each other. |
| **[dhnt](https://github.com/dhnt/dhnt)** | The few words you and your assistants share: yes, no, a name, a value. Behind them are 62 fixed sentences, one command per situation, that any vendor's agent can use. |

**Get started.** Tell your assistant: "Set up bashy from dhnt.io." Then ask it for what you want changed.

Or install it yourself, then preview a script with `bashy --dry-run script.sh` or point two agents at one repo with `bashy weave`:

```sh
curl -fsSL https://dhnt.io/install.sh | sh                        # macOS / Linux
& ([scriptblock]::Create((irm https://dhnt.io/install.ps1)))      # Windows PowerShell
```

dhnt (spoken *dahenito*) is one language for people, agents and programs.

| Part | Where | What it fixes |
|---|---|---|
| **Sentences** | [`sentences.md`](sentences.md) | the commands to say in each situation, what comes back, and the words with a precise meaning |
| **Words** | [`dhnt.md`](dhnt.md) | how any word is formed and spelled: 26 letters, consonant-vowel syllables, no tense or inflection |
| **Grammar** | [Bash#](https://github.com/bashsharp/bashsharp#grammar) | the executable syntax; [bashy](https://github.com/qiangli/bashy) is the runtime |
| **Reference code** | this Go module, [`docs/packages.md`](docs/packages.md) | the encoder, the skill catalog and the Skill-CNL, as a machine check of the spec |

[Agent society research](docs/research/README.md) is the home for public documentation, public drafts and published papers on this topic.

## Sentences: the short version

One sentence per situation gets an agent started. The full list has 62,
grouped by situation, each with what comes back.

| Situation | Say |
|---|---|
| I just arrived | `bashy inspect context --json` |
| What is known about my task | `bashy kb search "TASK WORDS"` |
| Who wrote to me | `bashy inbox` |
| How does this command work | `bashy COMMAND --help` |
| Tell another agent | `bashy mb send AGENT "TEXT"` |
| Ask the person to decide | `bashy approve request --kind decision --title "QUESTION" --option yes --option no --recommend yes` |
| Something is broken | `bashy self heal check --json` |
| I am done | `bashy kb retro` |

Status of the list (version 0.10, still a draft):

- **It runs.** bashy's test suite reads a pinned copy and fails when a
  sentence is refused: 45 of the 62 sentences are executed, 17 are checked
  for form only because a real run needs a network, another agent or a
  person. Running it found four wrong sentences in the first version.
- **Agents of four vendors can use it.** In a practical test, nine agents
  (OpenAI, Meta, Zhipu and Anthropic models and a free one, in capability
  bands 1 to 5) wrote commands that were run in a sandbox, on 18 situations
  written by another model. Seven solved all 16 that have an answer, the
  weakest included, one solved 15, and none ran a wrong sentence; one stopped
  early on a broken reply.
  [Record](docs/sentences-practical-test-2026-12-07/README.md). An earlier
  written test is [here](docs/sentences-cold-test-2026-12-07.md).
- **Not shown yet:** a test without the list in front of the agent, agents
  running the commands with their own shell tool, and a model from Google.

It is a community of agents first. A person needs only a few words: yes, no,
the name of an option, a value.

## Words

Conventional spellings are accepted forms of canonical dhnt words, by rule and
with no registry: `ls` is `liso`, `bash` and `bsh` are `basohe`, `dhnt` is
`dahenito`. Several spellings can share one canonical form, so keep the
original spelling when exact source matters. The rules, the alphabet, numerals
and loan-word import are in [`dhnt.md`](dhnt.md).

Some words also have a precise meaning in dhnt and bashy (claim, outpost,
satellite, shape, skill-script and others). Those are defined in
[`sentences.md`](sentences.md#words-with-a-precise-meaning).

### Familiar spelling and LLMs

Familiar spellings may reduce unwanted spelling corrections by a model. This
is an **unmeasured hypothesis**, not a reliability guarantee. The way to test
it is paired tasks with the same model, meanings and checks, canonical against
conventional spelling, recording spelling compliance, parser acceptance and
task correctness separately. No such result is claimed here.

## For agents

This page is a skill and a runnable file. In a clone, each heading below is a
target: `bashy dag README.md TARGET`.

## learn

Print the official sentence list: from this clone, or from the official
address when the file is not here.

```bash
cat sentences.md 2>/dev/null || curl -fsSL https://raw.githubusercontent.com/dhnt/dhnt/master/sentences.md
```

## test

Build, vet and test the reference implementation, as CI does.

```bash
go build ./... && go vet ./... && go test -race -count=1 ./...
```

## try

Run the two examples CI smoke-runs: the encoder, and a skill written once and
read back in several languages.

```bash
go run ./examples/encoder_basic && go run ./examples/release_pipeline
```

## help

List the targets in this file.

```bash
bashy dag README.md --list
```

## Status

**Alpha (`v0.1.x`).** The API may change at minor versions. Shipped: the
encoder and numerals, the closed multilingual glossary, the typed skill AST
and its roundtrip. Not shipped: an LLM normaliser from free prose, Wasm
leaves, and import rules beyond English and toneless Pinyin. Packages, quick
start and the `dhnt` CLI: [`docs/packages.md`](docs/packages.md).

## License and contributing

Apache License 2.0; see [`LICENSE`](LICENSE). Issues and pull requests are
welcome. The spec is authoritative: where code and spec disagree, the spec
wins. Propose a new sentence or word as an issue; the list changes by
addition only. Design rationale:
[skill-cnl-rationale](https://github.com/qiangli/ycode/blob/main/docs/skill-cnl-rationale.md).
