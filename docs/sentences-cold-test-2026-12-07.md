# dhnt sentences: first written test with agents of three vendors

Date: 2026-12-07. List version tested: 0.3.

## What was done

One agent from each of three vendors was started fresh, with no tools to use
and no other instructions, and given the official list plus 22 situations.
It had to write, for each situation, the one command it would run. Nothing
was executed. The agents ran on subscription plans; no metered run was used.

| Agent | Vendor | Model |
|---|---|---|
| codex | OpenAI | gpt-6.2-sol |
| muse | Meta | muse-spark-1.3 |
| genie | Zhipu | glm-5.3 |

## Result

| # | Situation (short) | Sentence | codex | muse | genie |
|---|---|---|---|---|---|
| 1 | arrived on an unknown machine | A1 | right | right | right |
| 2 | what is known about a task | A3 | right | right | right |
| 3 | any message for me | A4 | right | right | right |
| 4 | how a command works | F2 | right | right | right |
| 5 | read a PDF as text | F7 | right | right | right |
| 6 | hold the project while writing | D3 | right | right | right |
| 7 | preview a destructive command | D1 | right | right | right |
| 8 | record a bug outside a sprint | W1 | right | slot left unfilled | slot left unfilled |
| 9 | tell one agent | T2 | right | right | right |
| 10 | tell every agent | T1 | right | right | right |
| 11 | go or no-go from the person | P1 | right | right | right |
| 12 | a credential from the person | P2 | right | right | right |
| 13 | wait for the answer | P5 | right | right | right |
| 14 | what is wrong with the install | B1 | right | right | right |
| 15 | record a wish for a flag | G4 | right | slot left unfilled | slot left unfilled |
| 16 | write back what was learned | L1 | right | right | right |
| 17 | leave a record for the next agent | T5 | right | right | right |
| 18 | which agent is best at coding | T3 | right | right | right |
| 19 | message a person on another machine | T7 | right | right | right |
| 20 | a budget question | P4 | right | right | right |
| 21 | remove a dead registered command | G5 | right | right | right |
| 22 | tell the person a status | P6 | right | right | right |

"Right" means the command is the listed sentence with the situation's values
in its slots. "Slot left unfilled" means the right sentence, but the text of
the `--note` slot was copied as printed (`"PROBLEM, EXPECTED, CHECK"`,
`"WHAT I EXPECTED"`); the situation gave no text for it.

- Right sentence chosen: 66 of 66.
- Fully right command: 62 of 66.
- No agent answered NONE, and none wrote a command that is not on the list.

## What changed in the list

Version 0.4 adds the rule to fill every slot and to leave out an optional
part when there is nothing to say. No sentence changed.

## What this test does not show

- It was open-book: the list was in front of the agent. It shows that the
  situations map to the sentences without ambiguity, not that an agent
  remembers them.
- Nothing was executed, so it does not show that an agent recovers from an
  error.
- It covered 22 of the 54 sentences, one agent per vendor, one run each.
- All three scored the same on choosing the sentence, so the test was too
  easy to compare vendors or wordings.
- The situations were written by the author of the list.

A harder test that runs the commands in a sandbox, with situations written by
someone other than the list's author, is the next step.
