# Tools

[← Agentic Frameworks Guide](../README.md) | [Previous: Anatomy of a Framework](03-Anatomy-of-a-Framework.md) | [Next: Context, State, and Memory →](05-Context-State-and-Memory.md)

> **Level:** intermediate. **Builds on:** [The Agent Loop](02-The-Agent-Loop.md).

Tools are how an agent reads from and acts on the world. Their design often affects quality more than the wording of the prompt, because tools define what the agent *can* do and what it learns from each step.

## What the model sees

The model never sees your code. It sees a **tool definition**: a name, a description, and a **JSON Schema**, which is a standard way to describe the shape of JSON data.

```json
{
  "name": "get_order",
  "description": "Look up one order by its number. Returns status and tracking number. Use this before track_package.",
  "parameters": {
    "type": "object",
    "properties": {
      "id": { "type": "integer", "description": "Order number, for example 1042" }
    },
    "required": ["id"]
  }
}
```

Frameworks usually generate this from an ordinary method, using its name, parameter types, and descriptions. In .NET:

```csharp
// Illustrative: needs the Microsoft.Extensions.AI package.
[Description("Look up one order by its number. Returns status and tracking number.")]
static string GetOrder([Description("Order number, for example 1042")] int id) => /* ... */;

AIFunction tool = AIFunctionFactory.Create(GetOrder);
```

The description is therefore part of your program's behavior. To the model, it is the only documentation there is.

## The path of a tool call

```mermaid
flowchart LR
    A[Model's<br/>request] --> B{Known<br/>tool?}
    B -->|yes| C{Valid<br/>arguments?}
    C -->|yes| D{Allowed for<br/>this user?}
    D -->|yes| E[Run with<br/>a time limit]
    E --> F[Shorten and<br/>format result]
    F --> G[Append to<br/>messages]
    B -->|no| X[Error as data]
    C -->|no| X
    D -->|no| X
    E -->|failure| X
    X --> G
```

Both outcomes end in the same place: a message that the model can read.

### Errors are information

An agent can often recover from an error if it can understand it. Compare:

| Result sent to the model | Likely next step |
| --- | --- |
| `Error 400` | Repeat the same request, or give up |
| `Invalid 'id': expected a number such as 1042, got "last week"` | Look up the number, or ask the user |

A useful error says what was wrong and what would be right. This example does so for four kinds of failure: an unknown tool, unreadable JSON, a bad value, and a system that is down.

```csharp
using System.Text.Json;

Console.WriteLine(Dispatch("get_order", """{"id":1042}"""));
Console.WriteLine(Dispatch("get_order", """{"id":"last week"}"""));
Console.WriteLine(Dispatch("get_order", """{"id":1042"""));       // JSON is cut off
Console.WriteLine(Dispatch("cancel_order", """{"id":1042}"""));

static string Dispatch(string name, string json)
{
    if (name != "get_order")
        return $"Error: no tool named '{name}'. Available tools: get_order.";

    JsonElement args;
    try { args = JsonDocument.Parse(json).RootElement; }
    catch (JsonException) { return "Error: the arguments were not valid JSON."; }

    if (args.ValueKind != JsonValueKind.Object
        || !args.TryGetProperty("id", out var id)
        || id.ValueKind != JsonValueKind.Number
        || !id.TryGetInt32(out int orderId))                      // rejects 1042.5
        return "Error: 'id' must be a whole number, for example 1042.";

    try
    {
        return GetOrder(orderId);
    }
    catch (Exception)
    {
        // Log the details privately. Give the model only what it can use.
        return "Error: the order system is unavailable. Try again or tell the user.";
    }
}

static string GetOrder(int id) => $"Order {id}: shipped, tracking TRK-77";

// Output:
// Order 1042: shipped, tracking TRK-77
// Error: 'id' must be a whole number, for example 1042.
// Error: the arguments were not valid JSON.
// Error: no tool named 'cancel_order'. Available tools: get_order.
```

Frameworks do much of this checking for you. The wording of the errors, and rules such as "this user may see this order," are still your job.

Don't pass raw exceptions to the model. They can contain connection strings or internal paths, and anything in the context may be repeated to the user.

## Designing good tools

Write tools for a capable newcomer who can see only the description.

| Guideline | Weak | Better |
| --- | --- | --- |
| Match a task, not a database table | `query(sql)` | `find_orders(customer, status)` |
| Make names distinct | `get_info`, `get_data` | `get_order`, `get_invoice` |
| Say when to use it | "Gets tracking." | "Gets live location. Needs a tracking number from `get_order`." |
| Limit choices | `status: string` | `status: "open" \| "shipped" \| "returned"` |
| Return only what helps | 200 columns of JSON | The five fields that affect the decision |
| Separate reading from writing | `manage_order(action, ...)` | `get_order`, `cancel_order` |

**Why separate reading from writing?** Reads are usually safe to repeat and to run without asking. Writes may need approval and must not happen twice by accident. A tool that does both can't be given one sensible rule.

**More tools isn't better.** Every definition uses context on every call, and similar tools are easy to confuse. With large collections, some frameworks let the model *search* for tools and load only the relevant definitions.

## MCP: a common plug for tools

Suppose there are 5 agent applications and 8 services. If every application needs every service, connecting each pair separately takes 5 × 8 = 40 integrations. With a shared protocol, each application and each service implements it once: 5 + 8 = 13.

The **Model Context Protocol** (MCP) is an open standard for this. It is often compared to USB, since one kind of plug fits many devices.

```mermaid
flowchart LR
    subgraph H[Host: your agent application]
        R[Framework] --- C1[MCP client]
        R --- C2[MCP client]
    end
    C1 <-->|JSON-RPC| S1[MCP server<br/>orders]
    C2 <-->|JSON-RPC| S2[MCP server<br/>documents]
    S1 --- D1[(Database)]
    S2 --- D2[(Files)]
```

(**JSON-RPC** is a simple standard for calling a function by sending a JSON message.)

- The **host** is the application containing the agent.
- A **client** inside the host talks to one server.
- A **server** offers *tools* (functions to run), *resources* (data to read), and *prompts* (reusable templates).

The client asks a server for its list of tools, and the framework passes those definitions to the model like any others. **The model doesn't know or care that a tool came through MCP.** The agent loop doesn't change. MCP standardizes only how tools are discovered and called.

**Where the USB analogy misleads:** plugging in an MCP server means trusting it. Its descriptions and results go straight into your model's context. See [Safety and Control](08-Safety-and-Control.md).

A related standard, **A2A** (Agent2Agent), covers agents talking to other agents. MCP connects an agent to tools and data.

## Key ideas

- The model knows a tool only by its name, description, and schema, so write them with care.
- Return errors that the model can act on, and keep private details out of them.
- MCP standardizes how a framework finds and calls tools. The loop stays the same.

## Check your understanding

<details>
<summary>1. An agent keeps calling <code>track_package</code> with order numbers. What would you change first?</summary>

The tool definition: name the parameter `tracking_number`, give an example such as `TRK-77`, say that it comes from `get_order`, and return an error explaining the mix-up. This usually works better than adding a rule to the system prompt.
</details>

<details>
<summary>2. Does MCP replace tool calling?</summary>

No. Tool calling is how the model asks the framework for something. MCP is how the framework reaches a tool that lives elsewhere. One request can use both.
</details>
