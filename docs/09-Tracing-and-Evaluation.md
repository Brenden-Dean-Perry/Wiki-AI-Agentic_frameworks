# Tracing and Evaluation

[← Agentic Frameworks Guide](../README.md) | [Previous: Safety and Control](08-Safety-and-Control.md) | [Next: Choosing an Approach →](10-Choosing-an-Approach.md)

> **Level:** intermediate. **Builds on:** [The Agent Loop](02-The-Agent-Loop.md).

Ordinary programs usually fail loudly, with an exception and a line number. Agents often fail quietly: every call succeeds and the answer is still wrong. Two practices deal with this. **Tracing** shows what happened in one run. **Evaluation** measures how well the agent does over many.

## Tracing

A **trace** is the record of one run. It is made of **spans**, which are timed operations nested inside each other:

```text
invoke_agent order-support                       4.1 s
├── chat                      1,900 tokens in    0.9 s   → request get_order
├── execute_tool get_order    {"id":1042}        0.2 s   → shipped, TRK-77
├── chat                      2,050 tokens in    1.0 s   → request track_package
├── execute_tool track_package {"tracking":...}  0.8 s   → Denver, Friday
└── chat                      2,200 tokens in    1.2 s   → final answer
```

Each `chat` line is one model call. "Tokens in" is the size of its input, which grows at every step.

Reading from top to bottom answers most questions: what did the model see, what did it choose, what came back, and where did the time go?

Many frameworks can export traces through **OpenTelemetry**, a vendor-neutral standard for this kind of data. Its conventions for generative AI are still in development, but already include the operation names used above (`invoke_agent`, `chat`, and `execute_tool`), so agent traces can sit beside those of your web services.

### Debugging with a trace

Find the *first* step that went wrong, not the last one that looks wrong. Then ask one question: **was the information the model needed in its context at that moment?**

| What the trace shows | Likely cause | Where to fix it |
| --- | --- | --- |
| The needed fact was never in context | Missing retrieval, or trimmed away | Context builder |
| The fact was there, but ignored | Too much noise, or a weak model | Context or model |
| The wrong tool was chosen | Vague or overlapping descriptions | Tool definitions |
| The right tool got wrong arguments | Unclear schema | Tool definitions |
| The tool returned bad data | An ordinary bug | The tool's code |

"The model is bad" is a tempting explanation, and often not the correct one.

## Why small errors grow

Suppose a task takes 20 steps, and each is right 95% of the time. If every step must be right, and one step's luck doesn't affect another's, the whole task succeeds only about 36% of the time: 0.95 multiplied by itself 20 times.

In general, if each step succeeds with probability $p$, the chance that all $n$ steps succeed is:

$$
P(\text{success}) = p^n
$$

| Success per step | 5 steps | 10 steps | 20 steps |
| --- | --- | --- | --- |
| 99% | 95% | 90% | 82% |
| 95% | 77% | 60% | 36% |
| 90% | 59% | 35% | 12% |

This calculation is deliberately simple. Real steps aren't independent, and an agent that notices an error can recover, which breaks the assumption that every step must succeed. That points to three ways to improve: **take fewer steps, make each more reliable, and give the agent feedback that lets it recover.**

## Evaluation

An **evaluation** (or *eval*) is a repeatable test of quality. Unit tests expect one exact output. An agent can phrase a correct answer in many ways and reach it by several routes, so you grade differently.

### What to check

| Level | Question | Example |
| --- | --- | --- |
| **Outcome** | Is the end result right? | The refund exists, for $40 |
| **Trajectory** (the path taken) | Were the steps acceptable? | Policy was checked before the refund |
| **Cost** | Was it efficient? | Under 8 steps and 20,000 tokens |

Judge outcomes first. Demanding one exact sequence of tool calls fails agents that found another valid route. Check the path only where it matters, such as for safety rules.

### Who grades

| Grader | Strength | Weakness |
| --- | --- | --- |
| **Code** | Fast, cheap, and consistent | Only for things code can check |
| **Another model** (*LLM as judge*) | Can assess tone and completeness | Has biases, and must be checked against people |
| **Person** | The best judgment | Slow and expensive |

Use code wherever you can, a model for what remains, and people to confirm that the model's grading can be trusted.

### Building a first evaluation

1. Collect 20 to 50 real tasks, including ones that failed.
2. For each, write down what success means so that two people would agree.
3. Include cases where the right behavior is to refuse, ask a question, or do nothing.
4. Run each task several times. One pass proves little when output varies.
5. Run the set again after every change to the prompt, the tools, or the model.
6. When something fails in real use, add it to the set.

Step 5 is where the value lies. Changing one sentence in a prompt can fix one case and break three others, and without an evaluation you wouldn't know.

## Key ideas

- To debug, find the first wrong step and ask what the model could see at that moment.
- Small error rates grow over many steps. Use fewer steps, better ones, and feedback.
- Without a repeatable evaluation, you can't tell whether a change helped.

## Check your understanding

<details>
<summary>1. An agent gives a wrong delivery date. The trace shows that the tracking tool returned the wrong date. Should you improve the prompt?</summary>

No. The model faithfully reported what it was given. Fix the tool or its data source.
</details>

<details>
<summary>2. A task passes 4 times out of 5. Did it pass?</summary>

It depends on the stakes, so set a threshold in advance. 80% may be fine for suggesting a subject line. It isn't for issuing refunds.
</details>
