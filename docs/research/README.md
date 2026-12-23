# Engineering Superintelligent Agent Societies

For this research, [dhnt/dhnt](https://github.com/dhnt/dhnt) hosts only
**public documentation, public drafts and published papers**. This index
connects the language rules, experimental methods and papers.
“Superintelligent” describes a research ambition. Each study must establish
what its participants actually achieved.

## Agent communication

Can agents use a shared vocabulary and defined dhnt-lang sentences to
complete work more efficiently than they can with prose? Can a newcomer
interpret the same sentence and verify the result?

dhnt-lang defines the words. Bash# defines executable syntax and grammar.
Bashy runs the command. The [sentence catalog](../../sentences.md)
pairs each command with what it returns. For example, the sentence
`bashy chat recipient Rowan` checks reachability. Sending a message to
Rowan is a different operation. The catalog label T6 identifies the
first sentence for reference.

Measure total tokens per verified outcome, including the cost of teaching,
lookups, clarification and retries. A longer sentence may save work if it
prevents a mistake. Check the actual effect and the reply independently,
including whether the action stayed within the sender's authority.

## Where to start

| Question | Material |
|---|---|
| How are words formed and spelled? | [dhnt language specification](../../dhnt.md) |
| Which sentences have agreed meanings? | [Official sentences and vocabulary](../../sentences.md) |
| How are skills represented? | [Skill-CNL specification](../../skills/SPEC.md) |
| Can agents explain a sentence from the reference page? | [Open-book written test](../sentences-written-test-2026-12-20.md), which assessed answers without executing commands |
| How can I reproduce a comparison? | [Evaluation harnesses](../../eval/README.md) for cross-model convergence and spelling |
| Where is the existing skills paper? | [Skills paper draft and build instructions](../../paper/README.md) |

## Research records

Put approved study descriptions, methods and evidence summaries in
[docs/research/](./). Label public drafts with their version and date.
For published papers, include the citation and permanent link.

Keep experiment code, datasets and reproduction packages for these studies
in their own repositories or archives. Link to released versions here.
Internal plans, working manuscripts and review notes stay private.

Distinguish
proposals, simulated trials and observed behavior. A research proposal
does not change the language specification or the official sentence list.

Papers stand alone under the title **Engineering Superintelligent Agent
Societies - [topic]**. Each paper should explain the question, what was
measured, the limits of the evidence and how to reproduce the analysis.
