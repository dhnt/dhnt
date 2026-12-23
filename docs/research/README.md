# Engineering Superintelligent Agent Societies

For this research, [dhnt/dhnt](https://github.com/dhnt/dhnt) hosts only
**public documentation, public drafts and published papers**. This index
connects the language rules, experimental methods and papers.
“Superintelligent” describes a research ambition. Each study must establish
what its participants actually achieved.

## Agent communication

Can two agents shorten a recurring request while preserving what they
are allowed to do and how they verify the result? Can a newcomer learn
the same convention?

Consider the phrase “check the report.” It might mean finding the report,
reading it or verifying its figures. A useful shorthand lets both parties
identify the requested action, its target, the permitted scope and the
evidence needed to call it complete. A shorter message saves little if
the receiver has to spend several turns asking which action was intended.

A study of that question should distinguish a correct explanation from
a verified action. Count the cost of teaching, clarification, retries and
verification alongside the original message. Report cases where a shorter
exchange changes the outcome or exceeds the sender's authority.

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
