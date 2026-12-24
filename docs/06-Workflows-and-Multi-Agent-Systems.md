# Workflows and Multi-Agent Systems

[← Agentic Frameworks Guide](../README.md) | [Previous: Context, State, and Memory](05-Context-State-and-Memory.md) | [Next: Durability and Human Approval →](07-Durability-and-Human-Approval.md)

> **Level:** intermediate, with one advanced section at the end. **Builds on:** [Anatomy of a Framework](03-Anatomy-of-a-Framework.md).

One loop with a few tools handles a surprising amount. This page covers what to do when you need more structure than that, or more than one agent. Coordinating several steps or agents is called **orchestration**.

## Workflow or agent?

Anthropic's [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) draws a distinction that is now widely used:

- In a **workflow**, your code fixes the paths. Models do work *inside* the steps.
- In an **agent**, the model directs its own steps and tool use.

A workflow is like a train: it can switch tracks, but only where track has been laid. An agent is like a taxi: it can go anywhere, including the wrong place.

Real systems mix them. A common and dependable design is **a workflow on the outside with agents inside the steps that need judgment**.

## Common patterns

| Pattern | Shape | Use it when | Order-support example |
| --- | --- | --- | --- |
| **Chain** | A → B → C | The steps are known and ordered | Draft a reply, then translate it |
| **Routing** | Pick one branch | Inputs fall into clear types | Billing, shipping, or technical |
| **Parallel** | Split, then combine | The parts are independent | Check shipping and policy together |
| **Orchestrator and workers** | A lead splits the work as it goes | The parts aren't known in advance | Investigate an unusual complaint |
| **Evaluator and optimizer** | Produce, critique, repeat | Quality can be judged clearly | Improve a reply until it meets the rules |

The five shapes, side by side:

```mermaid
flowchart TB
    subgraph P3[Parallel]
        direction TB
        c0[Split] --> c1[Part A] --> c3[Combine]
        c0 --> c2[Part B] --> c3
    end
    subgraph P2[Routing]
        direction TB
        b0{Which type?} --> b1[Path A]
        b0 --> b2[Path B]
    end
    subgraph P1[Chain]
        direction TB
        a1[Step 1] --> a2[Step 2] --> a3[Step 3]
    end
```

```mermaid
flowchart TB
    subgraph P5[Evaluator and optimizer]
        direction TB
        e0[Produce] --> e1{Good enough?}
        e1 -->|no, with feedback| e0
        e1 -->|yes| e2[Done]
    end
    subgraph P4[Orchestrator and workers]
        direction TB
        d0[Lead model<br/>decides the parts] -.-> d1[Worker] -.-> d3[Combine]
        d0 -.-> d2[Worker, if needed] -.-> d3
    end
```

**Parallel compared with orchestrator and workers:** they look alike when drawn. In *parallel*, you decide the parts when you write the code. With an *orchestrator*, a model decides them for each request.

An evaluator loop needs a limit on rounds, just as the agent loop does. A critic can always find one more thing to improve.

## Workflows as graphs

Many frameworks represent a workflow as a **graph**:

- A **node** is a unit of work: a function, a model call, or a whole agent.
- An **edge** says what runs next. A **conditional edge** chooses based on the data.
- **State** is the data that the nodes read and update as the graph runs.

For example, "check the shipping status and the refund policy at the same time, then decide on a refund" is a graph with three nodes:

```mermaid
flowchart LR
    S([Start]) --> A[shipping]
    S --> B[policy]
    A --> D[decide]
    B --> D
    D --> E([End])
```

Graphs may also contain **cycles**, meaning edges that lead back to an earlier node, because "try, check, try again" is central to how agents work.

**Why draw a graph instead of writing ordinary `if` statements and loops?** For a short process, ordinary code is fine. A graph helps when the framework needs to know where the boundaries between steps are. It can then save progress between them, run independent steps in parallel, pause for a person, and show you what ran.

## Several agents

A **multi-agent system** has more than one agent, each with its own instructions, tools, and context. There are two main ways to connect them:

```mermaid
flowchart TB
    subgraph A[Agent as a tool]
        U1([User]) <--> L[Lead agent]
        L <-->|task and report| R1[Shipping agent]
        L <-->|task and report| R2[Billing agent]
    end
    subgraph B[Handoff]
        U2([User]) --> T[Triage agent]
        T ==>|passes control| K[Billing agent]
        K --> U2
    end
```

| | Agent as a tool | Handoff |
| --- | --- | --- |
| Who talks to the user | Always the lead | Whichever agent has control |
| What the helper sees | Only the task it is given | Usually the conversation so far |
| Like | A manager asking a specialist for a report | A receptionist transferring a call |

A third style, **group chat**, has agents take turns in a shared conversation, with a manager choosing the next speaker. It suits debate and review, and its cost grows quickly because everyone reads everything.

### When several agents help

- **Separate contexts:** a research agent can read 50 pages and return one paragraph, which keeps the lead's context clean.
- **Separate permissions:** only the billing agent holds the refund tool.
- **Real parallel work:** independent questions are explored at the same time.

### When they hurt

Each boundary between agents is a place where information gets lost. The helper knows only what it was told, as in a game of telephone. More agents also means more model calls, more delay, and failures that are harder to trace.

A weak reason to split is that a company has separate departments. Agents don't need an org chart. **Start with one agent, and split only when you can name the problem that splitting solves.**

When you do delegate, write the task like a brief for someone who has just walked in: the goal, the facts already known, the limits, and the form the answer should take.

## Going deeper: how a graph runs

This section explains what happens inside a graph engine. You need it for the next page and for debugging parallel steps. Otherwise, it can wait.

Both LangGraph and Microsoft Agent Framework run graphs in **supersteps**, an idea from large-scale graph processing (Google's *Pregel* system):

1. Find every node that is ready to run.
2. Run them, in parallel where possible.
3. Wait for all of them, then combine their updates.
4. Repeat until no node is ready.

It is like a board game played in rounds. Everyone moves, the board is updated, and the next round begins. The pause between rounds is a clean point at which to save progress, which the [next page](07-Durability-and-Human-Approval.md) relies on.

In the three-node refund graph from [earlier on this page](#workflows-as-graphs), `shipping` and `policy` run together in superstep 1, and `decide` runs in superstep 2.

### Combining parallel updates

If two nodes in one superstep update the same value, which one wins? One answer is a **reducer**: a rule for combining the updates. LangGraph uses this approach.

Here is that refund graph in LangGraph. If you don't read Python, these points are enough to follow it:

- `State` lists the data the graph carries. Each node is a function that receives the state and returns only the values it wants to change.
- `Annotated[list[str], operator.add]` attaches a reducer to `findings`. For lists, `operator.add` joins them end to end.
- `add_edge` connects two nodes. A list of sources means "wait for all of these."

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import END, START, StateGraph

class State(TypedDict):
    order_id: int
    findings: Annotated[list[str], operator.add]   # reducer: join the lists
    decision: str

def check_shipping(state: State):
    return {"findings": ["9 days late"]}

def check_policy(state: State):
    return {"findings": ["refunds allowed after 7 days"]}

def decide(state: State):
    return {"decision": f"refund, based on {len(state['findings'])} findings"}

builder = StateGraph(State)
builder.add_node("shipping", check_shipping)
builder.add_node("policy", check_policy)
builder.add_node("decide", decide)
builder.add_edge(START, "shipping")               # both start together
builder.add_edge(START, "policy")
builder.add_edge(["shipping", "policy"], "decide") # wait for both
builder.add_edge("decide", END)

result = builder.compile().invoke({"order_id": 1042, "findings": []})
print(sorted(result["findings"]))
print(result["decision"])

# Output:
# ['9 days late', 'refunds allowed after 7 days']
# refund, based on 2 findings
```

Both findings survive, because the reducer joined them. Without the reducer, LangGraph raises an error instead of silently losing one result. The output is sorted because parallel updates may not be combined in the order you added the nodes, so **never rely on the order of parallel results**. No model is involved here, which makes the point: **orchestration is ordinary program control flow**. Models are something that you place inside it.

## Key ideas

- In a workflow, code sets the possible paths. In an agent, the model chooses as it goes. Good systems often combine them.
- A graph makes the boundaries between steps visible, so a framework can save, pause, and run steps in parallel there.
- Start with one agent. Add another only to solve a problem that you can name.

## Check your understanding

<details>
<summary>1. Every refund request must be checked against policy, then logged, then answered. Workflow or agent?</summary>

A workflow. The order is known and mandatory. A model may write the answer or interpret the request, but it shouldn't decide whether the check happens.
</details>

<details>
<summary>2. In the LangGraph example, why does the graph need a reducer for <code>findings</code> but not for <code>decision</code>?</summary>

Two nodes update `findings` in the same superstep, so the updates must be combined. Only one node ever writes `decision`.
</details>

<details>
<summary>3. A lead agent asks a helper to "look into the problem" and gets a useless answer. Why?</summary>

The helper has its own context and can't see the conversation. "The problem" means nothing to it. The task must include the needed facts and the expected result.
</details>
