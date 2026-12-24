# Context, State, and Memory

[← Agentic Frameworks Guide](../README.md) | [Previous: Tools](04-Tools.md) | [Next: Workflows and Multi-Agent Systems →](06-Workflows-and-Multi-Agent-Systems.md)

> **Level:** intermediate. **Builds on:** [The Agent Loop](02-The-Agent-Loop.md).

These three words are often used as if they meant the same thing. Separating them explains a large part of what a framework does.

| | What it is | Lifetime | Who sees it |
| --- | --- | --- | --- |
| **Context** | The tokens sent in *one* model call | One call | The model |
| **State** | Everything recorded about *one* task or conversation | One session | Your code |
| **Memory** | Information kept *across* sessions | Days to years | Your code, until it is retrieved |

Think of a desk. **Context** is what lies open on it, **state** is the folder for the current case, and **memory** is the filing cabinet. The model can only read the desk. The framework decides what to take out of the folder and the cabinet.

```mermaid
flowchart LR
    M[(Memory<br/>all sessions)] -->|retrieve| C
    S[(State<br/>this session)] -->|select| C
    I[Instructions and<br/>tool definitions] --> C
    C[Context<br/>this call] --> L[[Model]]
    L -->|reply and tool results| S
    S -->|save what matters| M
```

## Why context must be managed

### It costs more than you might expect

The model must be given everything again on every step. Suppose the instructions and tool definitions take 2,000 tokens, and each step adds 500 more:

| Step | Tokens sent in this step | Total so far |
| --- | --- | --- |
| 1 | 2,000 | 2,000 |
| 2 | 2,500 | 4,500 |
| 3 | 3,000 | 7,500 |

Each step costs more than the one before, so the total grows faster than the number of steps:

| Steps | Total input tokens |
| --- | --- |
| 5 | 15,000 |
| 10 | 42,500 |
| 20 | 135,000 |
| 40 | 470,000 |

Going from 20 steps to 40 sends about 3.5 times as many tokens, not twice as many.

Many providers offer **prompt caching**, which charges less for a beginning that is identical to a recent call. This is one reason frameworks keep instructions and tools first and unchanged, and add new content at the end.

<details>
<summary><b>Going deeper:</b> the formula behind the table</summary>

Let $B$ be the fixed tokens in every call (instructions and tool definitions), $g$ the tokens added by each step, and $n$ the number of steps. The total number of input tokens is:

$$
\text{total} = nB + g \cdot \frac{n(n-1)}{2}
$$

The first part grows in proportion to the number of steps. The second grows with its *square*, because step 20 includes what was added by the 19 steps before it.

The table uses $B = 2000$ and $g = 500$. Real steps vary in size, so treat this as a model of the *shape* of the growth, not a way to predict a bill.
</details>

### More isn't always better

Even when everything fits, a model may miss a detail buried in a long context, or be distracted by something irrelevant. The goal is the *smallest set of tokens that lets the model make the next decision well*. Choosing that set is called **context engineering**.

## Ways to manage context

| Technique | How it works | Risk |
| --- | --- | --- |
| **Trimming** | Drop the oldest turns | Loses early facts |
| **Summarizing** (compaction) | Replace old turns with a short summary | The summary may omit something needed later |
| **Clearing tool results** | Remove large results that have already been used | The agent may need to fetch them again |
| **Offloading** | Save data to a file or database and keep only a reference | The agent must know to look it up |
| **Isolating** | Give a subtask to another agent with its own context | Only its report comes back |

One rule catches many people out: **a tool request and its result must stay together.** Providers commonly reject a history containing one without the other. A simple way to be safe is to cut only where a turn begins, which is at a user message:

```csharp
string[] history =
[
    "system: You help customers with orders.",
    "user: Where is order 1042?",
    "assistant: [request get_order]",
    "tool: shipped, TRK-77",
    "assistant: It has shipped.",
    "user: When will it arrive?",
    "assistant: [request track_package]",
    "tool: Friday",
];

foreach (string line in KeepRecentTurns(history, turns: 1))
    Console.WriteLine(line);

// Find where each turn starts, then keep the system message
// and everything from the chosen turn onward.
static IEnumerable<string> KeepRecentTurns(string[] history, int turns)
{
    int[] turnStarts = history.Index()
        .Where(x => x.Item.StartsWith("user:"))
        .Select(x => x.Index)
        .ToArray();
    int start = turnStarts[^Math.Min(turns, turnStarts.Length)];
    return history.Take(1).Concat(history.Skip(start));
}

// Output:
// system: You help customers with orders.
// user: When will it arrive?
// assistant: [request track_package]
// tool: Friday
```

The result is valid, but look at what was lost: the model can no longer tell what "it" refers to. That is the cost of trimming, and the reason many frameworks summarize instead.

**Trimming the context doesn't have to mean deleting the state.** Keep the full history in storage for auditing, and send the model a shorter view.

## State: more than a transcript

For a chat, state may be only the message list. For longer work, it helps to store structured facts as well:

```json
{
  "session_id": "s-831",
  "order_id": 1042,
  "refund_approved": false,
  "steps_used": 4,
  "messages": ["..."]
}
```

Your code can now check `refund_approved` directly, without asking a model to interpret a conversation. **Keep facts that control behavior in structured state, not only in text.**

A session identifier lets one agent definition serve many users. The agent is like a class with no mutable fields, and each session holds the data for one conversation. Mixing up sessions shows one customer's data to another, so take the identifier from the authenticated user, never from the model.

## Long-term memory

Three kinds are worth separating. The names come from psychology:

| Kind | Holds | Example |
| --- | --- | --- |
| **Semantic** | Facts | "Prefers email to phone" |
| **Episodic** | Past events | "Had a late delivery in March" |
| **Procedural** | How to do things | "Check for a refund before offering credit" |

Whatever the kind, the mechanism is the same: *write* to storage, *retrieve* what is relevant later, and *insert* it into the context. The model hasn't learned anything. Its internal weights don't change.

**Retrieval** may be an ordinary database lookup. For free text it often uses **embeddings**: lists of numbers arranged so that texts with similar meanings have similar numbers. Searching by meaning and adding the results to the context is called **retrieval-augmented generation** (RAG). When the *agent* decides when to search and what for, by calling search as a tool, it is often called *agentic RAG*.

Memory brings its own problems. Stored facts go out of date, a wrong conclusion can be saved and repeated, and an attacker may try to plant false "memories." Record where each memory came from and when, and let users see and delete what is stored about them.

## Key ideas

- Context is what the model sees now. State is this session's record. Memory lasts across sessions.
- Long runs get expensive quickly, because earlier content is processed again on every step.
- A model doesn't learn from your conversations. Software stores text and shows it again later.

## Check your understanding

<details>
<summary>1. An agent remembers a customer's name on Monday but not on Friday. What is probably missing?</summary>

Long-term memory. Monday's state belonged to one session. Nothing saved the name for later sessions, or nothing retrieved it.
</details>

<details>
<summary>2. A model accepts one million tokens. Do you still need context management?</summary>

Yes. Cost and delay grow with input size, irrelevant text can distract the model, and long tasks can still fill any fixed limit.
</details>

<details>
<summary>3. Using the numbers in the first table, how many tokens does step 4 send, and what is the new total?</summary>

Step 4 sends 3,500 tokens, for a total of 11,000.
</details>
