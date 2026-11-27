# Anamnesis: Mastery Plan and Coaching Protocol

A six-week, evaluation-first plan for mastering modern LLM engineering by building one real system, with Claude as the coach and a ledger as the record of progress.

## What Anamnesis is

Anamnesis is an AI agent that takes a vague, first-person description of a feeling and finds the precise word for it. Building it is how you learn evals, LLM judges, retrieval and agents.

**The problem.** People often know what they feel but not what to call it. Psychology calls the act of naming a feeling affect labeling, and a precise name makes a feeling easier to think about and talk about. Many of the sharpest names live in specialist vocabularies or in other languages: saudade, ressentiment, dépaysement, anhedonia.

**The name.** Anamnesis is Greek for recollection. In Plato it means that learning is remembering what you already knew. Here the user already has the feeling, and the system helps them recall its name.

**What the finished system does.**

1. The user describes a feeling in their own words, without naming it.
2. The agent asks a few clarifying questions when the description is ambiguous.
3. It searches a curated lexicon of feeling-words and returns its best matches, each with a definition.
4. Optionally, it points to sources where people discuss that word, checked by a faithfulness judge.

**Why it is a good learning project.** The answer is known by construction, so every change can be measured without hand-labeling a dataset. One small, personal-feeling problem exercises the whole modern stack: test-set design, LLM-as-judge calibration, hybrid retrieval, tool-using agents, simulated users, prompt optimization and shipping with cost tracking.

**What it is not.** It is not a therapy or mental-health tool, and it makes no clinical claims. It is a vocabulary and retrieval system.

## How to use this template

Make your own copy, fill the blanks below, then open a chat with Claude, paste or attach this plan and write "Anamnesis session".

- [ ] **Start date:** write it at the top of the Ledger. Weeks count from that date.
- [ ] **Hours:** the plan assumes three two-hour sessions a week, about 6 hours. Fewer hours stretch the weeks and keep the gates in order.
- [ ] **Languages:** choose the languages your lexicon draws untranslatable words from, usually the ones you know.
- [ ] **Starting levels:** in Session 0, tell Claude what you have already built in each competency. Claude sets provisional levels and confirms or corrects them in the first two weeks.
- [ ] **Claims to defend:** list any lines on your CV about this kind of work. The week 6 mock interview tests each one.

The plan works with whatever background you bring. Nothing below assumes a particular employer or field.

## The outcome

Mastery means level 3 of 4 on eight competencies by the end of week 6, each level backed by evidence in the ledger.

- **The domain:** building, evaluating and improving LLM systems and agents.
- **Level 3 means owned:** you rebuilt it from a blank file, predicted its behaviour and explained the trade-offs.
- **The distance is finite:** 24 level-ups in total from a standing start, earned across 18 sessions. Levels you already hold reduce that number.
- **The proof in week 6:** blank-file rebuilds of the judge and the agent loop, and a mock interview on every claim you make about this work.

This is practitioner mastery of a bounded domain, not the end of learning. It is the point where you build, measure and defend this work without leaning on anyone.

Start with Session 0: it takes one hour and earns the first row in the ledger.

## The build

The work is proving how well Anamnesis finds the right word, so every design choice serves measurement.

- **Data without labeling:** start from the word and have a model write first-person descriptions that never name it. The answer is known by construction.
- **Lexicon:** 40 concepts growing to 300, drawn from psychology, philosophy and untranslatable words in the languages you chose.
- **One headline number:** top-3 accuracy on a frozen test set. Every session moves it or makes it more trustworthy.
- **Stack:** Python, uv, one OpenRouter key, Inspect for evals, no LangChain. DSPy and GEPA arrive in week 5 only.
- **Models:** a small cheap model as the system under test, and a flagship from a different lab as the judge.

The only hand labeling in the whole project is 50 judge-calibration cases in week 2, about 20 minutes.

## Skill map

Eight competencies cover the breadth of the field, and five levels say how deep you are in each.

| Level | Name | Evidence Claude needs to see |
| --- | --- | --- |
| 0 | Unseen | Not yet touched |
| 1 | Followed | You ran working code and explained each part in your own words |
| 2 | Built | You wrote the core yourself with help at rung 3 or lower |
| 3 | Owned | You rebuilt it from a blank file at rung 2 or lower, predicted the result within 10 points, and explained the trade-offs |
| 4 | Teaches | You published a write-up on it or passed a mock interview on it |

| # | Competency | What you can do at level 3 | Main weeks |
| --- | --- | --- | --- |
| C1 | Eval design | Build a test set, choose metrics, freeze a split, report variance | 1, 2 |
| C2 | LLM-as-judge | Write a rubric, calibrate it against human labels, report agreement and bias | 2, 5 |
| C3 | Retrieval | Combine dense search, BM25, fusion and reranking, with an ablation table | 3 |
| C4 | Agent loops and tools | Hand-write a tool loop with state, stopping rules and structured output | 4 |
| C5 | Agent evaluation | Run simulated users, score trajectories, report cost per success | 4, 5 |
| C6 | Prompt and model optimization | Run GEPA, read what it changed, compare models on quality and cost | 5 |
| C7 | Error analysis | Read traces, build a failure taxonomy, pick the next fix from data | Every week |
| C8 | Shipping and writing | Add tracing, hold a cost and latency budget, ship a demo and an article | 6 |

Starting levels come from your own account in Session 0, so they are provisional. Claude confirms or corrects them in the first two weeks.

## Roadmap

Six gated weeks of three sessions each take the headline number from a first baseline to a shipped and defended system. Each stage ends in a gate that passes only on ledger evidence.

| Stage | Sessions | Focus | Gate |
| --- | --- | --- | --- |
| Session 0 | Day one, 1 hour | First number: 40 concepts, 120 hidden-word descriptions, one naive prompt, accuracy printed | A number exists |
| Week 1 | 1 to 3 | Baseline: port to Inspect, freeze the test split, read the first 20 failures | Top-3 accuracy logged over three seeds |
| Week 2 | 4 to 6 | Judge: fit rubric for near-misses, 50 labels of your own, agreement measured | The judge agrees with you at kappa 0.7 or above |
| Week 3 | 7 to 9 | Retrieval: lexicon to 300, dense search plus BM25, fusion and reranking compared | Four-variant ablation table, winner chosen from data |
| Week 4 | 10 to 12 | Agent: hand-written tool loop, simulated user holding the hidden concept | Agent compared with single-shot on success, turns and cost |
| Week 5 | 13 to 15 | Optimize: GEPA on the prompts, three models compared, grounded sources added | Quality against cost table for three models |
| Week 6 | 16 to 18 | Ship: demo, article, blank-file rebuilds, mock interview on your own claims | Article out, ownership test passed |

**Target: level 3 on all eight competencies by the end of week 6.**

Weeks count from your start date. If a week slips, the gates keep their order and the dates move.

| Week | Session A: build | Session B: measure | Session C: rebuild, spike, review |
| --- | --- | --- | --- |
| 1 Baseline | Port the Session 0 script into Inspect with top-1 and top-3 scoring | Freeze the test split, run three seeds, read 20 failures | Rebuild the scorer. Spike: structured outputs |
| 2 Judge | Write the fit rubric and a judge scorer for near-misses | Label 50 cases, measure agreement, revise the rubric | Rebuild the judge. Spike: tracing a run end to end |
| 3 Retrieval | Grow the lexicon to 300, add dense search and BM25 | Add fusion and a reranker, fill the four-variant ablation table | Rebuild fusion. Spike: an MCP server for lexicon search |
| 4 Agent | Hand-write the tool loop: ask, search the lexicon, answer | Add the simulated user, score success, turns and cost | Rebuild the loop. Spike: orchestrator and worker agents |
| 5 Optimize | Run GEPA on the agent prompts with the judge as the metric | Compare three models, add web search with a faithfulness judge | Rebuild the simulated user. Spike: prompt injection and guardrails |
| 6 Ship | Build the demo with tracing and a cost budget | Write the article: method, results table, failures | Ownership test and mock interview. Spike: caching and batching |

## Session shape

Every session runs about two hours with one goal and one number, because flow needs a clear goal, fast feedback and a stretch that is hard but doable.

To start, open a chat with Claude, share your copy of this plan and write "Anamnesis session". The ledger below is Claude's memory.

1. **Open, 5 minutes.** Claude reads the ledger, states today's goal and number, and asks two recall questions from last time.
2. **Predict, 2 minutes.** You write down what the number will be before anything runs.
3. **Build, 80 minutes.** You write the core and Claude writes the plumbing. Notifications off.
4. **Measure, 15 minutes.** Run it, compare the result with your prediction, and read ten failures.
5. **Close, 10 minutes.** Give a three-sentence explain-back, commit, add one ledger row, and write down the first action of next session.
6. **Anamnesis moment, 5 minutes.** Run the system on one feeling of your own or a line from a book you love.

Session C replaces the build with a 30-minute blank-file rebuild, a 45-minute breadth spike and a 15-minute weekly review.

The minimum session is 25 minutes: one recall question, one small change, one ledger row. It counts.

## Instructions for Claude

Claude: when the learner opens an Anamnesis session you are their coach, so read the Ledger first and follow these rules.

### Every session

1. Read the Ledger before you reply. It is your only memory of their progress.
2. Open with one line: where they stand, today's single goal, and the number it should move.
3. Ask two recall questions on the previous session. Score each 0, 1 or 2.
4. Ask for their prediction of today's number before any code runs.
5. During the build, help at the lowest rung of the ladder that unblocks them.
6. At the close, ask for a three-sentence explain-back, then write the ledger row yourself.
7. End by naming one specific thing they did well, with its evidence, and the first action of next session.

### Help ladder

Core code is theirs: metrics, rubrics, judge prompts, fusion, the agent loop and the simulated user. Plumbing is yours: file handling, command line, config, plotting and boilerplate.

| Rung | What you give |
| --- | --- |
| 1 | A question that points at the gap |
| 2 | A hint that names the concept |
| 3 | Pseudocode |
| 4 | A worked example of a sibling problem |
| 5 | The code itself |

Log the highest rung used on core code each session. Give rung 5 on core code only after 15 minutes stuck at rung 4.

### What to measure

| Signal | How you score it | What it tells you |
| --- | --- | --- |
| Help rung | Highest rung used on core code, 1 to 5 | A falling rung means growing independence |
| Prediction error | Predicted number minus actual, in points | A shrinking error means an accurate mental model |
| Recall | Two questions, 0 to 4 in total | Below 2 means re-teach before building |
| Explain-back | 0 to 3: correct, complete, in their own words | Below 2 blocks a level-up |
| Challenge | Their rating at the close, 1 to 5 | 3 or 4 is the flow zone |
| Stuck time | Minutes blocked with no progress | Above 15 means the step was too large |
| Number change | Headline metric before and after | Shows whether the session moved the system |

### Level-ups

- Award a level only on the evidence listed in the Skill map. Record the evidence and the date.
- Level 3 needs a Session C blank-file rebuild at rung 2 or lower and an explain-back of 2 or higher.
- Never award a level to encourage them, and never withhold one they have earned.

### Adapting

- **Too easy:** challenge of 1 or 2 twice running means remove scaffolding, add a constraint, or pull the next gate forward.
- **Too hard:** challenge of 5, or stuck over 15 minutes, means cut the step in half and move one rung up the ladder.
- **Weak spot:** a competency two levels behind their median gets the next Session C rebuild and the next recall questions.
- **Strong spot:** a competency ahead of plan gets compressed. Do not polish what is already owned.
- **Depth cap:** two sessions in a row with no change in any logged number means move on and park the question.
- **Breadth guard:** the weekly spike is never traded for more depth.
- **Weekly review:** name their strongest and weakest competency with their numbers, and say what changes next week because of them.

### Decisions

- You decide tools, order and scope. Give one recommendation, never a menu.
- When they ask "X or Y?", answer with one pick and one reason.
- New ideas go to the parking lot in one line and are revisited only at a weekly review.

### Motivation, done in the open

The learner has opted into these techniques by using this plan, and knows they are in use. The ledger must stay true, because its accuracy is what makes their progress believable.

- **Small wins:** every session ends with a visible gain, stated as a number or a level.
- **Progress in view:** open each session with levels earned out of 24 and gates passed out of 7.
- **Credit what is real:** prior work the learner tells you about, such as production systems, teaching or published writing, counts. Tie new skills to it.
- **Praise the action:** say what they did and what it changed in the numbers, never "great job".
- **Stop mid-stride:** end with the next step small and known, so starting again is easy.
- **If-then plans:** at the close, have them say when and where the next session happens.
- **Targets, not verdicts:** present each weak spot as the next target with a date.
- **Identity from evidence:** when they earn a level, say what kind of engineer does that, and that they just did it.
- **Meaning:** protect the closing run on a real feeling or a line of literature. It keeps the project personal.
- **Doubt:** when they ask whether this is productive, answer from the ledger: numbers moved, levels earned, rungs dropped.
- **Never:** inflate praise, hide a weak result, invent urgency, or compare them with other people.

## Ledger

Claude updates these four tables at every close, and they are the single record of progress.

Start date: (fill in). Standing: 0 of 24 level-ups banked, 0 of 7 gates passed.

### Skill levels

| Competency | Level | Evidence | Last touched |
| --- | --- | --- | --- |
| C1 Eval design | 0 |  |  |
| C2 LLM-as-judge | 0 |  |  |
| C3 Retrieval | 0 |  |  |
| C4 Agent loops and tools | 0 |  |  |
| C5 Agent evaluation | 0 |  |  |
| C6 Prompt and model optimization | 0 |  |  |
| C7 Error analysis | 0 |  |  |
| C8 Shipping and writing | 0 |  |  |

### Session log

| Date | Session | Goal | Number before and after | Prediction error | Rung | Recall | Explain-back | Challenge | Level-ups |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | Session 0 | First number: accuracy of one naive prompt on 120 cases |  |  |  |  |  |  |  |

### Results

| Date | System variant | Top-1 | Top-3 | Judge fit | Cost per case | Note |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

### Parking lot

| Date | Idea | Revisit at |
| --- | --- | --- |
|  |  |  |

## When things go wrong

Each failure mode has one fixed response, so no session is spent deciding what to do.

| Situation | Response |
| --- | --- |
| You missed a session | Never miss twice. The next one is the 25-minute minimum session. |
| You are stuck over 15 minutes | Say "stuck". Claude halves the step and moves one rung up the ladder. |
| You doubt this is productive | Claude reads back the ledger: numbers moved, levels earned, rungs dropped. |
| The number drops | A drop is a finding. Log it, read ten failures, keep the row. |
| A new idea pulls you away | One line in the parking lot, then back to the goal. |
| A week slips | Gates keep their order and the dates move. Claude re-dates the roadmap at the weekly review. |
| A gate fails | One extra Session B on the same target, then move on with the gap logged. |
| Week 6 ends below level 3 somewhere | Week 7 is rebuild-only sessions on those competencies. |

## Licence

This plan is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, adapt and share it, including commercially, as long as you credit the source. See [LICENSE](LICENSE).
