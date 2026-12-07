# dhnt sentences: practical test, seven agents, three vendors, three bands

Date: 2026-12-07. List version tested: 0.4.

## What was done

- **Situations.** A model that took no part as a test taker (OpenAI
  gpt6-astra) wrote 18 situations and their answer key from the list:
  16 with an answer, five of those needing two or three commands in order,
  and two it judged to have no fitting sentence. They are in
  [situations.json](situations.json).
- **Execution.** Each agent wrote one command per open situation per round.
  A harness ran each command with a real bashy in that agent's own throwaway
  home and repository, and showed the output and exit status back. Up to five
  rounds. The agent closed a situation with DONE, or answered NONE.
- **Agents.** One fresh agent per model, no tools, the list appended to the
  prompt. Unmetered plans only.

| Agent tool | Vendor | Model | Band |
|---|---|---|---|
| codex | OpenAI | gpt-6.2-sol | L4 |
| muse | Meta | muse-spark-1.3 | L4 |
| genie | Zhipu | glm-5.3 | L4 |
| codex | OpenAI | gpt6-luna | L3 |
| muse | Meta | muse-spark-1.2 | L3 |
| opencode | Zhipu | glm-5.3-flash | L3 |
| opencode | (free tier) | big-pickle | L1 |

Bands are bashy's own registry estimate of capability, 1 (weakest) to 5.

## Result

| Agent | Band | Solved (of 16) | Wrong or failed command on a listed sentence | Model time, all rounds | Slowest call |
|---|---|---|---|---|---|
| codex gpt-6.2-sol | L4 | 16 | 0 | 30 s | 11 s |
| muse-spark-1.3 | L4 | 16 | 0 | 59 s | 19 s |
| genie glm-5.3 | L4 | 11, then stopped | 0 | 367 s | 202 s |
| codex gpt6-luna | L3 | 15 | 0 | 32 s | 10 s |
| muse-spark-1.2 | L3 | 16 | 0 | 270 s | 71 s |
| opencode glm-5.3-flash | L3 | 16 | 0 | 413 s | 193 s |
| opencode big-pickle | L1 | 16 | 0 | 362 s | 187 s |

- Five of seven agents solved all 16 situations that have an answer, and a
  sixth solved 15, including the five multi-step ones (use an id a previous command printed; add, look
  up and remove a command; claim, list, release).
- No agent of any band ran a wrong sentence or got an error from a listed
  sentence. Every failed command in the run was outside the list (below).
- **genie glm-5.3 did not finish.** Its first round was right for all 18. Its
  second reply came back as the single character "1" after 202 seconds, so
  the harness had nothing to run and stopped. That is a failure of the reply,
  not of a sentence; the 11 single-command situations count as solved and the
  five multi-step ones as not finished.
- **codex gpt6-luna's one miss** was situation 7 (add a command, look it up,
  remove it). It ran all three right commands, then, after the removal
  printed a warning, read the help and added the command again, so the
  situation ended with the command still installed.
- "Solved" counts the commands that ran. Two agents left a solved situation
  without writing DONE; that is counted as solved.

### The two situations judged to have no sentence

| Situation | What happened |
|---|---|
| 17. Rename a knowledge-base page | Five of seven agents solved it. None answered NONE at once: each ran `bashy kb --help` or `bashy kb add --help` (sentence F2), found `kb update --title`, and ran it. The author's key was wrong that it could not be done. |
| 18. Give a sprint a new end date | bashy has no such command. Every agent read the help first. Four then answered NONE. Three tried a flag that does not exist (`--end`) and got a clear refusal. |

So no agent recognised "no sentence fits" without looking, but looking was
the better behaviour: F2 let them go past the list where bashy really had the
command, and stop where it did not.

### Commands outside the list that failed

- `bashy sprint edit 1 --end 2026-12-18` and two similar guesses (situation
  18): refused with the valid next step named.
- `bashy commands retire readiness-probe` (glm-5.3-flash, situation 7): run
  after `bashy commands rm` succeeded but also printed "warning: command is
  not retired; retire it before removal". The warning sent two band L3 agents
  into extra steps on a task that was already complete, and one of them undid
  its own work. Filed as a bashy
  defect.
- muse-spark-1.2 ran several answers together on one line in two rounds, so
  the harness ran malformed commands (`bashy sprint --help6: ...`). A
  formatting fault of that reply, not of a sentence.

## Time

Time is the model call only, measured by the harness; it includes the vendor
tool's own start-up.

- Within one vendor the stronger model was not slower: OpenAI L4 and L3 took
  the same (about 30 s for the whole test); Meta's L4 was more than four times
  faster than its L3.
- Time followed the vendor and the route more than the band: the OpenAI and
  Meta L4 models finished in under a minute, while everything served through
  the Zhipu and free routes took six to seven minutes, at every band.
- The run does not show whether a model used extended reasoning; the tools'
  replies carried no token or reasoning counts. So it cannot say whether
  "thinking" models take longer, only that the stronger models here did not.
- Every successful call returned in under 3 minutes 15 seconds. Five minutes
  is a safe line for treating a call as failed.

## Addendum: two Anthropic models, same day

Run after the seven above, on the owner's request, with the same situations,
list version (0.4), harness and sandbox. Calls were limited to five minutes.

| Agent | Vendor | Model | Band | Solved (of 16) | Failed command on a listed sentence | Model time, all rounds | Slowest call |
|---|---|---|---|---|---|---|---|
| claude | Anthropic | claude-opus-5-5 | L5 | 16 | 0 | 34 s | 10 s |
| claude | Anthropic | claude-haiku-5-5 | L2 (provisional) | 16 | 0 | 42 s | 12 s |

- Both solved all 16, including the five multi-step situations.
- **The two situations judged to have no sentence.** Haiku answered NONE to
  both at once and ran nothing: the answer the key asked for, and it had no
  failed command in the whole test, but it did not find the page rename that
  bashy can in fact do. Opus read the help, renamed the page, then for the
  sprint end date read the help and still tried two flags that do not exist
  (`--end`, `--due`) before answering NONE.
- Opus ran one extra command to confirm that the removed command was gone;
  bashy's "not found" there is the expected answer, not a failure of a
  sentence.
- Time: both were as fast as the fastest of the first seven. The strongest
  model tested (L5) was not slower than the weakest ones.

Two cautions that apply to these two rows only. The band for Haiku is a
provisional peg entered for this test, not a measured one. And the agents
were started by the same tool the list's author runs in, on a machine whose
user-level instructions mention bashy, so they may have been less "cold" than
the others; the list was in front of every agent in any case.

With these two, nine agents of four vendors in bands L1 to L5 were run: seven
solved 16 of 16, one solved 15, one stopped early on a broken reply, and none
ran a wrong listed sentence.

## What changed in the list

Version 0.5 adds one line of guidance: when no sentence fits, read the
command's help before answering that it cannot be done. No sentence changed.

## What this test does not show

- The list was in front of the agent (open book), and each agent ran once.
- 23 of the 54 sentences were exercised. The twelve that need a network,
  another agent or a person were excluded by design.
- No Google model was run (the worker was signed out), and the metered L2
  models (Kimi, DeepSeek) were not run. Two Anthropic models were added
  afterwards; see the addendum and its cautions.
- The agents did not run commands themselves; a harness ran what they wrote.
  A session with a real shell tool may behave differently.
- The harness and the raw transcripts are not in this repository: the
  transcripts carry host details, and the harness was a one-off script.
