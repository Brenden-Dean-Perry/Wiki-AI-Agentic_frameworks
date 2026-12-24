# Durability and Human Approval

[← Agentic Frameworks Guide](../README.md) | [Previous: Workflows and Multi-Agent Systems](06-Workflows-and-Multi-Agent-Systems.md) | [Next: Safety and Control →](08-Safety-and-Control.md)

> **Level:** advanced. **Builds on:** [Anatomy of a Framework](03-Anatomy-of-a-Framework.md) and [How a graph runs](06-Workflows-and-Multi-Agent-Systems.md#going-deeper-how-a-graph-runs).

A web request usually finishes in under a second. An agent may work for minutes, or wait two days for a manager to approve something. Servers restart in that time. **Durable execution** means that a run can stop at any point, for any reason, and continue later without starting again.

Crashing and waiting for approval look like different problems. They have the same solution: save progress, stop, and resume.

## Checkpoints

A **checkpoint** is a saved copy of a run's state at a known point. Saving in a video game is a good comparison: after a mistake, you return to the last save, not to the beginning.

Suppose a run crashes during step 3:

```mermaid
flowchart LR
    A[1. Get order] --> CA[(saved)] --> B[2. Check policy] --> CB[(saved)] --> C[3. Issue refund]
    C -. crash .-> X((stop))
    X -. resume from the last save .-> CB
```

The numbered boxes are steps of a workflow. Progress is saved *between* them, so the run resumes at the start of step 3, not at the line where it crashed. Steps 1 and 2 aren't repeated. Their results are loaded, which saves time and money. It also avoids a subtler problem: a model asked again might decide *differently*.

Checkpoints also allow **time travel**: loading an earlier state to inspect it, or continuing from it along a different path. This is very useful when debugging.

**Where the save-game analogy breaks down:** loading a save restores the whole game world. Loading a checkpoint restores only *your* state. An email that was sent stays sent.

## The hard part: actions that happen twice

Look at step 3 again. What if the refund succeeded and the crash came *just before* the checkpoint was saved?

```text
refund sent  →  CRASH  →  resume at step 3  →  refund sent AGAIN
```

The framework can't tell "never ran" from "ran, but wasn't recorded." This limit applies whenever two separate systems are involved, such as your workflow and a payment service. It isn't a defect in one product.

That leaves a choice. If you retry, the action happens **at least once**, and perhaps twice. If you never retry, it happens **at most once**, and perhaps not at all. Durable frameworks normally run the interrupted step again, so the usual answer is to make repeating it harmless.

An operation is **idempotent** if doing it twice has the same effect as doing it once. Pressing a lift button is idempotent. Adding 10 to a balance isn't.

The usual method is an **idempotency key**, a unique identifier for the *intended* action. The receiving system remembers which keys it has handled:

```csharp
var handled = new Dictionary<string, string>();
decimal totalRefunded = 0;

string IssueRefund(string key, decimal amount)
{
    if (handled.TryGetValue(key, out string? earlier))
        return $"{earlier} (already done)";

    totalRefunded += amount;
    return handled[key] = $"refunded {amount}";
}

// The key comes from the run and the step, so a retry produces the same one.
string key = "run-831/step-3";
Console.WriteLine(IssueRefund(key, 40));
Console.WriteLine(IssueRefund(key, 40));   // retried after a crash
Console.WriteLine($"total: {totalRefunded}");

// Output:
// refunded 40
// refunded 40 (already done)
// total: 40
```

Don't generate a random key inside the step. A retry would create a new key, and the protection would vanish. In a real system, the key and the effect must also be recorded together, usually by the payment service or in one database transaction.

## Pausing for a person

**Human in the loop** means that a person takes part during the run. The most common form is approval before a risky action. Others are correcting a draft, supplying missing information, and choosing between options.

The program must *not* wait by blocking a thread for two days. It saves a checkpoint and exits. When the answer arrives, possibly on another server, the run is loaded and continues.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Paused: checkpoint saved
    Paused --> Running: approved or rejected
    Paused --> Expired: no answer in time
    Running --> Finished
    Finished --> [*]
    Expired --> [*]
```

This runnable LangGraph example pauses and resumes. `interrupt()` pauses the run, and `Command(resume=...)` continues it with the person's answer. A **node** is one step of the graph. Watch how many times `node starts` is printed:

```python
from typing import TypedDict
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt

class State(TypedDict):
    amount: int
    status: str

def refund(state: State):
    print("node starts")
    approved = interrupt(f"Refund ${state['amount']}?")   # pauses here
    return {"status": "refunded" if approved else "declined"}

builder = StateGraph(State)
builder.add_node("refund", refund)
builder.add_edge(START, "refund")
builder.add_edge("refund", END)
graph = builder.compile(checkpointer=InMemorySaver())

config = {"configurable": {"thread_id": "session-831"}}   # which run to resume
paused = graph.invoke({"amount": 40}, config)
print("question:", paused["__interrupt__"][0].value)

done = graph.invoke(Command(resume=True), config)         # the person said yes
print("status:", done["status"])

# Output:
# node starts
# question: Refund $40?
# node starts
# status: refunded
```

It prints twice, for the reason given above: progress is saved between steps, not in the middle of one. LangGraph resumes by running the node **again from its beginning**, and this time `interrupt()` returns the answer instead of pausing. Any code before the `interrupt()` therefore runs twice. Put side effects *after* the pause, or in a separate node.

`InMemorySaver` loses everything when the process ends, so it suits only learning and tests. Real systems save to a database.

Microsoft Agent Framework puts approval on the tool. The run returns a request in place of a final answer, and your code sends back a decision:

```csharp
// Illustrative: needs the Microsoft Agent Framework packages and a model.
AIFunction refund = new ApprovalRequiredAIFunction(AIFunctionFactory.Create(IssueRefund));
// ... create the agent with this tool, and a session ...

AgentResponse response = await agent.RunAsync("Refund order 1042", session);
var request = response.Messages
    .SelectMany(m => m.Contents)
    .OfType<ToolApprovalRequestContent>()
    .First();

bool approved = AskManager(request.ToolCall);   // your own user interface
await agent.RunAsync(new ChatMessage(ChatRole.User, [request.CreateResponse(approved)]), session);
```

The code differs, but the pattern is the same: stop, return a question, resume with an answer.

## Designing approvals people will read

An approval step is only as good as the attention it gets. If people see 50 requests a day, they will approve without reading. This is called **approval fatigue**.

- Ask only for actions that are costly, public, or hard to undo.
- Show the exact action: "Refund $40 to Ana Ruiz for order 1042," not "Allow tool call?"
- Let the person reject *with a reason*, and pass the reason to the model.
- Check the facts again on resuming. After two days, the order may already have been refunded.

## Key ideas

- Crashing and waiting use the same mechanism: save, stop, and resume.
- Resuming usually repeats the interrupted step, so make outside actions idempotent.
- Ask for approval rarely, and show exactly what will happen.

## Check your understanding

<details>
<summary>1. An agent sends an email, crashes, and resumes. The customer receives two emails. Was the checkpoint broken?</summary>

Not necessarily. The crash probably came after the email was sent and before the checkpoint was saved. The email step needs an idempotency key, or a record that is checked before sending.
</details>

<details>
<summary>2. Why can approval and crash recovery share one mechanism?</summary>

Both need the full state saved, the process free to end, and the run able to continue later, perhaps on another machine. They differ only in why the run stopped.
</details>
