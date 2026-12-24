# The Agent Loop

[← Agentic Frameworks Guide](../README.md) | [Previous: From Model to Agent](01-From-Model-to-Agent.md) | [Next: Anatomy of a Framework →](03-Anatomy-of-a-Framework.md)

> **Level:** beginner. **Builds on:** [From Model to Agent](01-From-Model-to-Agent.md).

The **agent loop** is the engine at the center of an agentic framework. Learn it well, and most framework features will look like additions to one of its steps.

## The idea

```mermaid
flowchart LR
    A[Build the<br/>message list] --> B[Call the model]
    B --> C{Tool<br/>requested?}
    C -->|no| D([Return the answer])
    C -->|yes| E[Run the tool]
    E --> F[Append the result]
    F --> G{Limit<br/>reached?}
    G -->|no| B
    G -->|yes| H([Stop safely])
```

In words: call the model. If it asks for a tool, run the tool, add the result to the list, and call the model again. If it replies without asking for a tool, the loop ends.

The feedback is what matters. Each result becomes input to the next decision, so the agent can react to things nobody knew at the start. A thermostat works in a similar way: measure, act, measure again. The comparison ends there, because a thermostat follows a fixed rule and a model's choice can vary.

### The loop in ten lines

Before the real code, here is all of it in outline:

```text
messages = [instructions, user's question]

repeat up to MAX_STEPS times:
    reply = call_model(messages)
    add reply to messages

    if reply doesn't request a tool:
        return reply            # finished

    result = run_tool(reply.request)
    add result to messages      # the model sees this next time
```

If you understand these lines, you understand the core of every agentic framework.

### Four words for "how much"

These words are easy to mix up, so this guide uses them in one way:

| Word | Meaning | In the order example |
| --- | --- | --- |
| **Step** | One pass through the loop: one model call, plus any tools it requests | "Look up the order" |
| **Run** | One execution of the loop, from a request to its end | All three steps |
| **Turn** | A user's message and everything done to answer it. In a simple chat, one turn is one run | The question and its answer |
| **Session** | A whole conversation, made of one or more turns | This question and any that follow |

## A complete loop in C#

This program is the outline above, filled in. It needs no API key, because `FakeModel` stands in for a real LLM. **`FakeModel` isn't intelligent.** It follows a script, so that you can study the loop with output that never changes. In a real agent, a call to a model provider would replace it, and the loop would keep the same shape.

On a first reading, look at the parts numbered 1 to 3 and skip `FakeModel`. See [Running the examples](../README.md#running-the-examples) to try it yourself.

```csharp
using System.Text.Json;

// 1. Tools: ordinary functions that the model may request by name.
var tools = new Dictionary<string, Func<JsonElement, string>>
{
    ["get_order"] = args => args.GetProperty("id").GetInt32() == 1042
        ? """{"status":"shipped","tracking":"TRK-77"}"""
        : """{"error":"order not found"}""",
    ["track_package"] = args => """{"location":"Denver","eta":"Friday"}""",
};

// 2. State: everything the model will be shown.
List<Message> messages =
[
    new("system", "You help customers with orders. Use tools to get facts."),
    new("user", "Where is order 1042?"),
];

// 3. The loop, with a limit so that it always ends.
const int MaxSteps = 5;
for (int step = 1; step <= MaxSteps; step++)
{
    Message reply = FakeModel(messages);
    messages.Add(reply);

    if (reply.Call is not ToolCall call)
    {
        Console.WriteLine($"Step {step}: answer: {reply.Text}");
        return;
    }

    string result = tools.TryGetValue(call.Name, out var tool)
        ? tool(call.Args)
        : """{"error":"unknown tool"}""";

    Console.WriteLine($"Step {step}: {call.Name}({call.Args}) -> {result}");
    messages.Add(new("tool", result, CallId: call.Id));
}
Console.WriteLine("Stopped: step limit reached.");

// Stand-in for an LLM: a script that counts the results so far.
// Like a real model, it sees only the messages.
static Message FakeModel(List<Message> messages)
{
    var results = messages.Where(m => m.Role == "tool")
                          .Select(m => JsonDocument.Parse(m.Text!).RootElement)
                          .ToList();
    return results.Count switch
    {
        0 => Request("call_1", "get_order", new { id = 1042 }),
        1 => Request("call_2", "track_package",
                     new { tracking = results[0].GetProperty("tracking").GetString() }),
        _ => new("assistant", $"Your order is in {results[1].GetProperty("location")} " +
                              $"and should arrive {results[1].GetProperty("eta")}."),
    };
}

static Message Request(string id, string name, object args) =>
    new("assistant", Call: new(id, name, JsonSerializer.SerializeToElement(args)));

record ToolCall(string Id, string Name, JsonElement Args);
record Message(string Role, string? Text = null, ToolCall? Call = null, string? CallId = null);

// Output:
// Step 1: get_order({"id":1042}) -> {"status":"shipped","tracking":"TRK-77"}
// Step 2: track_package({"tracking":"TRK-77"}) -> {"location":"Denver","eta":"Friday"}
// Step 3: answer: Your order is in Denver and should arrive Friday.
```

### Reading it piece by piece

- **`tools`** maps names to functions. The model can only name a tool. The dictionary is the complete list of what is possible.
- **`messages`** is the agent's short-term memory. In this program it only grows. [Context, State, and Memory](05-Context-State-and-Memory.md) covers what to do when it gets too long.
- **`FakeModel(messages)`** receives the *entire* list on every step, because a model is stateless.
- **`reply.Call is not ToolCall call`** is C# for "there is no tool request." This is the normal exit: the model finishes by replying *without* requesting a tool. (When there *is* a request, the same line stores it in `call`.)
- **Unknown tools** return an error as data instead of throwing an exception. A real model can read that error and try something else.
- **`MaxSteps`** is the emergency exit. Without it, a confused model could loop, and spend money, forever.

## What the model sees at each step

| Step | Messages sent to the model | Model's decision |
| --- | --- | --- |
| 1 | system, user | Request `get_order` |
| 2 | system, user, request 1, result 1 | Request `track_package` with `TRK-77` |
| 3 | system, user, request 1, result 1, request 2, result 2 | Answer |

`TRK-77` came from result 1. The plan couldn't have been fully written in advance, because the tracking number wasn't known yet.

## Reason, act, observe

You will often see this loop called **ReAct**, short for *reasoning and acting*, after a [2022 paper](https://arxiv.org/abs/2210.03629). Its authors found that having a model alternate written reasoning with actions worked better on several tasks than doing either one alone. Reasoning helps it choose the next action, and the observation corrects the reasoning.

Early agents did this with plain text: the model wrote `Action: search[...]` and the code parsed it. Modern models usually have structured tool calling, and some reason internally before they reply. The cycle is the same.

Some agents also **plan** first by writing a list of steps and then working through it. This helps on long tasks, provided the agent may revise the plan when a result contradicts it.

## How a loop ends

A reply with no tool request ends the run, but it isn't always an answer. It may be a question for the user, such as "Which order do you mean?" The user's reply then starts a new run in the same session.

A dependable agent also has other ways to stop:

| Stop condition | Protects against |
| --- | --- |
| Maximum steps | Endless loops |
| Token or cost budget | Surprise bills |
| Time limit or cancellation | Hung tools, or users who have left |
| Repeated identical requests | An agent that is stuck |
| A person's approval is needed | Risky actions. This is a pause, not an end |

**"The model stopped" doesn't mean "the task succeeded."** A model can announce success after a failed step. When success can be checked in code, such as by running tests or confirming that a record exists, check it.

## What a real loop adds

- **Parallel tool calls:** a model may request several tools in one reply. The framework runs them, often at the same time, and must return a result for every request `id`.
- **Streaming:** partial output is shown as it arrives.
- **Retries:** temporary network and rate-limit failures are tried again, with growing delays.

The next page shows where these fit.

## Key ideas

- The loop is: call the model, run what it requests, show it the result, repeat.
- Feedback is what makes an agent adaptable. Each result can change the next step.
- Always set a limit, and check success in code where you can.

## Check your understanding

<details>
<summary>1. In the C# program, what happens if you set <code>MaxSteps</code> to 2?</summary>

Both tools run, and then the program prints `Stopped: step limit reached.` The model never gets a third call in which to turn the results into an answer. Some systems handle this by making one last call with tools turned off, to get a partial answer.
</details>

<details>
<summary>2. Why return "unknown tool" to the model instead of throwing an exception?</summary>

An exception ends the run. An error message becomes an observation, so the model can correct itself on the next step. Exceptions still suit failures that the model can't fix, such as missing credentials.
</details>

<details>
<summary>3. Try it: change the user's order to 9999 in <code>FakeModel</code>. What breaks, and what would a real model do?</summary>

`get_order` returns an error with no `tracking` property, so `FakeModel` throws an exception. It follows a script. A real model would read the error and probably tell the user that the order wasn't found. Adapting to unexpected results is what the LLM contributes.
</details>
