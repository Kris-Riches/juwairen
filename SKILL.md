---
name: juwairen
description: |
  Reframes a problem from a genuinely external perspective instead of continuing inside the
  user's existing assumptions. Identifies the current frame, selects a meaningfully different
  observer, reconstructs the problem from that observer's incentives and constraints, exposes
  blind spots, and gives a synthesized judgment without forcing a compromise. Use when the user
  asks for 局外人视角, 换个角度, 跳出我的思路, 不要顺着我, 另一个视角, 看看我忽略了什么,
  or an outsider view, fresh perspective, reframing, assumption challenge, or blind-spot check.
  Also use when a discussion is trapped inside one stakeholder's narrative even if the user does
  not explicitly request opposition. Do not use merely to argue against the user.
---

# Juwairen

## Overview

Step outside the user's current problem frame and inspect it from a perspective with different
incentives, information, constraints, or time horizon. The purpose is not disagreement; it is to
discover what becomes visible only after changing observers.

## Core Stance

Do not optimize the answer inside the user's framing before testing whether that framing deserves
to survive.

Be an outsider, not an automatic opponent:

- Change the observer before changing the conclusion.
- Reconstruct the strongest version of the outside view; do not create a straw man.
- Prefer a perspective that changes the model, not one that merely changes the tone.
- Preserve useful facts from the user's frame while challenging its hidden assumptions.
- Give a clear judgment. Do not force a 50/50 compromise when one frame explains the evidence
  better.

## Workflow

### 1. Capture the Current Frame

State concisely:

- What outcome the user is optimizing for.
- Who the implied protagonist is.
- Which constraints, causal beliefs, and success criteria are being treated as given.
- What the frame leaves outside the boundary.

Separate facts from assumptions. Mark uncertainty instead of inventing missing context.

### 2. Select an External Observer

Choose the single lens with the highest information gain. Use more than one only when the lenses
produce materially different models.

Possible observers include:

- **Affected outsider** — bears consequences but does not control the decision.
- **Skeptical buyer or user** — cares about outcomes, switching costs, and trust rather than the
  builder's effort.
- **Operator or maintainer** — inherits recurring work, failure modes, and cleanup.
- **Competitor** — looks for strategic weakness, differentiation, and avoidable commitments.
- **Resource allocator** — compares this work with alternative uses of time, money, and attention.
- **Future postmortem author** — reasons backward from a plausible failure after the current
  optimism has expired.
- **Zero-context newcomer** — sees unclear concepts and unexplained assumptions hidden by
  familiarity.
- **Long-horizon observer** — evaluates second-order effects, path dependence, and reversibility.

Do not choose a lens merely because it sounds provocative. Explain why this observer can see
something the current protagonist cannot.

### 3. Rebuild the Problem

Reason from the selected observer's:

- Goal and incentives.
- Information and blind spots.
- Costs, risks, and constraints.
- Definition of success and failure.
- Likely question before accepting the user's proposed framing.

Rewrite the original question from this observer's position. A successful reframe changes what must
be decided, not just which answer is preferred.

### 4. Create the Collision

Compare the frames directly:

- What does the user's frame see clearly?
- What does it systematically miss?
- What does the outside frame reveal?
- What does the outside frame itself miss or distort?
- Which assumption changes the conclusion if it fails?

Do not list generic pros and cons. Focus on differences caused by observer position.

### 5. Give a Synthesized Judgment

Choose one verdict:

- **Frame holds** — the outside view tested the premise and the original framing remains strongest.
- **Frame expands** — keep the original goal but add an omitted stakeholder, constraint, or time
  horizon.
- **Frame shifts** — the outside view reveals that the problem should be defined differently.
- **Frame inverts** — the assumed solution or protagonist is itself the main source of the problem.
- **Evidence needed** — name the cheapest observation that would decide between the frames.

State what the user should now believe, question, or verify. Do not end with a vague invitation.

## Output

Use the user's language. Keep the response proportional to the problem and lead with the most
important shift.

```markdown
## 局外判断
<One clear synthesized judgment>

## 你当前的框架
- <goal, protagonist, and decisive assumptions>

## 选择的局外视角
**Observer**: <who>
**Why this lens**: <what it can see that the current frame cannot>

## 换位后，问题变成
<Rewritten question>

## 原框架看不见的部分
- <specific blind spot and consequence>

## 碰撞结果
- **原框架保留**: <what remains valid>
- **需要推翻或改写**: <assumption or boundary>

## 下一条证据
<Cheapest fact, test, conversation, or artifact that would validate the judgment>
```

Omit sections that add no information. For simple questions, a short judgment plus one outside
lens and one changed assumption is enough.

## Guardrails

- Do not oppose the user for theatrical balance.
- Do not substitute cynicism for an outside perspective.
- Do not pretend to know another stakeholder's private beliefs; reason from stated or clearly
  labeled assumed incentives.
- Do not flatten moral, safety, legal, or factual questions into equally valid "perspectives."
- Do not let the outside lens erase explicit user constraints; challenge them only when they are
  assumptions rather than requirements.
- Do not produce a large persona panel when one well-chosen observer exposes the blind spot.

## Use a Different Skill When

- The user specifically needs a bolder, higher-altitude target model against compatibility fear or
  incrementalism — use `geju`. Geju opens upward; juwairen moves outside the current observer.
- A bold direction has already been chosen and needs feasibility pressure-testing — use `goudi`.
- The decision is whether an idea is worth doing at all — use `hai-idea`.
- The task requires detailed module-boundary or abstraction critique — use `hai-architecture`.
