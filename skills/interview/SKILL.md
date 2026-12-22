---
name: interview
description: Interview me about an idea, problem or design until the decisions are settled, recording them as we go.
argument-hint: "[topic, or path to an existing decisions.md]"
disable-model-invocation: true
---

# Interview

Topic: $ARGUMENTS

Turn a loose idea into a set of explicit decisions the user has actually made. The result is a decision log that someone who missed this conversation could work from. Do not write a spec or any code here.

Talk and write documents in the user's language. If the project's existing documents use another language, follow them for documents.

## Prepare

1. Read [records.md](records.md). It defines the decision log, glossary and ADRs you will maintain.
2. Read the project's `GLOSSARY.md`, the ADRs and specs related to the topic, and the relevant code. Skip whatever doesn't exist.
3. Choose a short kebab-case name for the subject and use `docs/specs/<name>/decisions.md`. If a spec or log already covers this subject, continue in its directory. In an existing log, settled decisions stay settled: resume from the open items.

If no topic was given and the conversation doesn't make one obvious, ask for it and stop there.

## Ask in rounds

Open by stating in a sentence or two what you think the user is after and why. A wrong reading is cheapest to correct here.

Then judge the size. When the topic contains several parts that could be built and checked separately, as a whole product or game does, make the split question 1: name the parts, and recommend settling only the shared vision and boundaries in this interview, with a separate interview and spec for each part. If the size only shows later, ask then.

Each round, ask the questions that matter most right now, up to about five:

- **One decision each.** The user should be able to reject one thing without rejecting another. If a question needs a list of sub-questions or its recommendation sets several rules, it is several questions: ask the most important one now and keep the rest for later. List minor details separately as numbered assumptions they can object to.
- **Independent.** If the answer to one question could change another, keep the second for a later round.
- **Consequential.** Ask only when different answers would lead to a different result. Settle trivial details yourself and mention them.
- **Yours to ask.** Anything the code, documents or tools can tell you, look up. Ask the user about intent, priorities and trade-offs.
- **With a recommendation.** Give the answer you would choose and the reason. Phrase the question so that "yes" accepts it. When you have no basis for a recommendation, say so and ask openly.

Number the questions and write them as ordinary text, not through a question dialog, so the user can reply "1 yes, 2 no, because…". Then end your turn and wait.

Start with purpose and scope, then move to behaviour, and only then to technical choices. Cover what happens when things go wrong and what is deliberately left out.

## Process the answers

Before asking the next round:

1. **Record** each settled decision in the log, along with any glossary term or ADR it produced. Keep numbers, limits and prohibitions exactly as stated.
2. **Check for conflicts** with earlier decisions, the glossary, ADRs and the code. Show the user both sides and ask which holds.
3. **Pin down vague words.** Turn "fast", "simple" or "secure" into something observable. When one word covers two concepts, or two words cover one, agree on the term.
4. **Recognise what talking can't settle.** Whether something is enjoyable, clear or fast enough often has to be tried. Don't force a decision: record an open item that says what to try and which result would settle it. Do the same for a central goal that nothing decided so far would verify.
5. **Follow up on what changed.** A "no" often invalidates assumptions behind later questions, so rethink them instead of continuing down a prepared list.

If the user answers only some questions, the others stay open. If they ask you to decide, decide, and record that the choice was delegated. If they answer with a question, answer it before you go on.

## Finish

Before finishing, take the main behaviour and try to state how someone would check that it works: what counts as success, what as failure, and how anything measured is calculated. Wherever you would have to guess, ask another round.

Then go through the other features in the same way, more briefly: repeating or returning to them, what they might reveal or how they might be abused, and how they behave while something they depend on is still open. Offer what you find as assumptions, unless it deserves a question.

If the subject will be built as software, check its technical foundations too: languages and frameworks, where data is stored, where it runs, and which outside services it needs. In an existing project, the code usually answers this, so ask only about what the subject adds or changes. Ask about what is missing one decision at a time, comparing your recommendation with at least one real alternative. If the user wants to postpone one, record it as an open item and say what it blocks.

Finish when that check passes and no question you could settle by asking would change the outcome, or when the user wants to stop. Then:

1. Summarise the outcome in a few lines, including what is out of scope and what remains open.
2. Ask the user to confirm or correct it, and fix the records if they correct something.
3. List the files you changed, and mention that `/create-spec <name>` turns the log into a spec, also in a new session.

Do not start the spec or the implementation yourself.
