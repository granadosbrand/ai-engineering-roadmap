# Study Methodology

## Weekly capacity
10 hours: Monday–Friday, 06:00–07:00 theory and 20:30–21:30 practice. Saturdays and Sundays off by default.

## Weekly cadence
| Day | 06:00–07:00 | 20:30–21:30 |
|---|---|---|
| Monday | Course / new concept | Guided implementation |
| Tuesday | Book / architecture | Exercise or experiment |
| Wednesday | Course / documentation | Independent implementation |
| Thursday | Design, security, or evaluation | Tests, integration, and measurement |
| Friday | Industry radar / review | Delivery, retrospective, and planning |

Adjust the mix by stage. During an intensive course block, reduce duplicated reading. Practice must remain a substantial share of the time.

## Learning loop
1. Define one concrete question or competency.
2. Study a bounded resource.
3. Explain the concept in your own words.
4. Implement a small experiment.
5. Test normal, boundary, and failure cases.
6. Measure results.
7. Document decisions, limitations, and the next step.

## Deliverable rule
Every week should produce at least one of:
- working code;
- an automated test;
- a benchmark or evaluation;
- an ADR;
- a diagram;
- an experiment report;
- a demo or technical document.

Watching videos alone is not a deliverable.

## Competency scale
1. Familiarity: explains the concept and its limitations.
2. Application: implements with documentation and references.
3. Autonomy: solves a new problem without a step-by-step tutorial.
4. Practical mastery: designs, justifies, evaluates, and maintains a solution.

A level increase requires linked evidence. Completing a course does not automatically increase a competency level.

## Using coding agents
- State the goal, context, constraints, and acceptance criteria.
- Review the plan before allowing broad changes.
- Keep diffs small.
- Run tests and inspect the diff.
- Verify agent claims instead of trusting them.
- Never expose secrets, private data, or unauthorized repositories.
- Record where the agent helped, where it failed, and what human verification occurred.

## Weekly retrospective
Answer:
- What did I build?
- What can I explain or do now that I could not before?
- What failed and why?
- What evidence supports the result?
- What should I repeat or deepen?
- What will I change next week?
