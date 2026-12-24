# Anatomy of a Framework

[← Agentic Frameworks Guide](../README.md) | [Previous: The Agent Loop](02-The-Agent-Loop.md) | [Next: Tools →](04-Tools.md)

> **Level:** beginner to intermediate. **Builds on:** [The Agent Loop](02-The-Agent-Loop.md).

The last page built a bare loop. A framework is that loop plus the parts needed to depend on it. This page is a map: it names each part and shows how they cooperate. Later pages explain them one at a time, so you don't need to memorize anything here.

## Four jobs

Every part of a framework helps with one of four jobs:

```mermaid
flowchart TB
    R[RUN<br/>the loop itself] --> K[REMEMBER<br/>what happened,<br/>what to show the model]
    R --> A[ACT<br/>describe, check,<br/>and run tools]
    R --> C[CONTROL<br/>limit, approve,<br/>and record]
```

| Job | Part | What it does | Without it |
| --- | --- | --- | --- |
| **Run** | **Runtime** | Runs the loop and enforces its limits | You write and debug the loop yourself |
| | **Model client** | Gives different model providers one interface | Provider details spread through your code |
| | **Orchestrator** | Coordinates several steps or agents | Control flow becomes tangled `if` statements |
| **Act** | **Tool layer** | Describes, checks, and runs tools | Bad arguments reach real systems |
| **Remember** | **Session store** | Keeps each conversation's history | Every request starts from nothing |
| | **Context builder** | Chooses what goes into each model call | The model gets too much, or the wrong things |
| | **Checkpointer** | Saves progress partway, so that work can resume | A crash loses the whole run |
| **Control** | **Middleware** | Runs shared checks around each step | The same checks are copied everywhere |
| | **Tracing** | Records what happened | Failures can't be explained |

A framework is useful in the way an operating system is useful. Programs could each manage memory and files by themselves, but it is better solved once.

## The life of one request

Here is "Where is order 1042?" passing through the main parts. The loop is drawn for a step in which the model asks for a tool:

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant R as Runtime
    participant S as Session store
    participant M as Model
    participant T as Tool layer

    U->>R: Where is order 1042?
    R->>S: load this conversation
    S-->>R: earlier messages
    loop until the model answers or a limit is reached
        Note over R: Choose what to send
        R->>M: instructions, messages, tool descriptions
        M-->>R: request get_order(1042)
        Note over R,T: Checks and approval
        R->>T: run it
        T-->>R: shipped, TRK-77
        R->>S: save progress
    end
    R->>S: save the final answer
    R-->>U: final answer
```

- **Steps 2 and 3** exist because the model remembers nothing. The framework supplies the memory.
- **"Choose what to send"** happens on *every* step, not once at the start.
- **"Checks and approval"** is the gap between request and execution from [page 1](01-From-Model-to-Agent.md#tool-calling-how-text-becomes-action). All control over actions lives here.
- **Step 8** is what makes it possible to continue after a failure.

When the model replies with an answer instead of a request, the loop ends and steps 9 and 10 follow.

## Middleware: wrapping a step

How does a framework add checks to every tool call without complicating the loop? The usual answer is **middleware**: code that wraps an operation, so that it can act before, after, or instead of it. ASP.NET Core handles web requests in the same way.

Think of a parcel passing through a mail room. Each desk may inspect it, stamp it, or refuse to pass it on. The sender doesn't need to know how many desks there are.

In code, a layer is a function that takes the next function and returns a new one with the same shape. Below, `ToolHandler` is that shape: any function that takes a tool name and arguments, and returns text.

```csharp
ToolHandler run = (tool, args) => $"{tool} done";       // the real work

run = WithApproval(run, needsApproval: ["issue_refund"]);
run = WithLogging(run);                                  // outermost layer

run("get_order", "1042");
run("issue_refund", "1042");

static ToolHandler WithLogging(ToolHandler next) => (tool, args) =>
{
    Console.WriteLine($"-> {tool}({args})");
    string result = next(tool, args);
    Console.WriteLine($"<- {result}");
    return result;
};

static ToolHandler WithApproval(ToolHandler next, string[] needsApproval) => (tool, args) =>
    needsApproval.Contains(tool)
        ? "blocked: a person must approve this"          // next is never called
        : next(tool, args);

delegate string ToolHandler(string tool, string args);

// Output:
// -> get_order(1042)
// <- get_order done
// -> issue_refund(1042)
// <- blocked: a person must approve this
```

Follow the refund: logging prints the first line and calls `next`, which is approval. Approval returns "blocked" without calling *its* `next`, so the real work never runs. Logging then prints the result.

Order matters. Because logging is outermost, it records the blocked call too. If approval were outermost, blocked calls would leave no trace.

Middleware can wrap a tool call, as here, or a model call, or a whole run.

## Two styles of framework

Frameworks tend to start from one of two ideas. Many now support both.

| | Agent-first | Graph-first |
| --- | --- | --- |
| You describe | An agent and its tools | Steps, and the connections between them |
| Next step chosen by | Mostly the model | Mostly your code |
| Feels like | Briefing a colleague | Drawing a flowchart |
| Good for | Open-ended tasks | Processes with known stages |

The two aren't rivals. The agent loop itself can be drawn as a tiny graph, and a step in a larger graph can contain a whole agent:

```mermaid
flowchart LR
    S([Start]) --> M[model]
    M -->|tool requested| T[tools]
    T --> M
    M -->|no tool requested| E([End])
```

[Workflows and Multi-Agent Systems](06-Workflows-and-Multi-Agent-Systems.md) covers graphs in detail.

## What it looks like in a real framework

Here is an order-support agent in Microsoft Agent Framework:

```csharp
// Illustrative: needs the Microsoft.Agents.AI.Foundry package and a model deployment.
AIAgent agent = new AIProjectClient(new Uri(endpoint), new AzureCliCredential())
    .AsAIAgent(
        model: "your-model",
        instructions: "You help customers with orders. Use tools to get facts.",
        tools: [AIFunctionFactory.Create(GetOrder), AIFunctionFactory.Create(TrackPackage)]);

AgentSession session = await agent.CreateSessionAsync();
Console.WriteLine(await agent.RunAsync("Where is order 1042?", session));
```

| Code | Part |
| --- | --- |
| `AIProjectClient` | Model client |
| `AsAIAgent(...)` | The agent: a model, instructions, and tools |
| `AIFunctionFactory.Create(...)` | Tool layer |
| `AgentSession` | Session |
| `RunAsync` | Runtime. The whole loop from the last page is inside this call |

The convenience is real, and so is the cost: the loop is now hidden. When something goes wrong, knowing what happens inside `RunAsync` is what lets you fix it.

### The same ideas under different names

Come back to this table when you read framework documentation. Names change over time. The concepts change much more slowly.

| Concept | Microsoft Agent Framework (.NET) | LangGraph (Python) |
| --- | --- | --- |
| Agent | `AIAgent` | A graph with a model node and a tools node |
| Tool | `AIFunction`, created from a method | A function, often marked `@tool` |
| One conversation | `AgentSession` | A *thread*, identified by `thread_id` |
| Workflow | *Executors* joined by *edges* | *Nodes* joined by *edges* (`StateGraph`) |
| Saved progress | Workflow checkpoints | Checkpoints, saved by a *checkpointer* |
| Pause for approval | `ApprovalRequiredAIFunction` | `interrupt()` |
| Long-term memory | Context providers | A *store* |

## Key ideas

- A framework is the agent loop plus parts that run, act, remember, and control.
- Checks belong between the model's request and the tool's execution, often as middleware.
- Product names differ, but the parts underneath are largely the same.

## Check your understanding

<details>
<summary>1. You want every tool call to be limited to 10 seconds. Which part should do it?</summary>

Middleware around tool calls. It applies to every tool without changing the tools or the loop.
</details>

<details>
<summary>2. In the middleware example, how is the refund prevented from running?</summary>

The approval layer returns its own result and never calls `next`. Because the layers are nested, nothing further in can run.
</details>

<details>
<summary>3. Which two parts would you suspect first if an agent forgets what the user said a moment ago?</summary>

The session store, which may not have saved or loaded the message, and the context builder, which may have left it out of the model call.
</details>
