# From Model to Agent

[← Agentic Frameworks Guide](../README.md) | [Next: The Agent Loop →](02-The-Agent-Loop.md)

> **Level:** beginner. **Builds on:** the [README](../README.md).

An agent is built from something that only produces text. This page shows how that is possible.

## What a model call really is

A **large language model** (LLM) is a program trained to continue text. It works in **tokens**, which are chunks of text such as a word or part of a word. Given all the tokens so far, it estimates how likely each possible next token is. One is picked and appended, and the process repeats until the reply is complete.

The models used in agents are trained further, to follow instructions and hold a conversation. That is why they answer a question instead of merely continuing it. Underneath, they still produce one token at a time.

Four properties of a model call shape every agentic framework:

| Property | Meaning | What the framework must do |
| --- | --- | --- |
| **Stateless** | Each call starts fresh. The model keeps nothing from the last one | Store the history and supply it again every time |
| **Bounded** | A call can hold only a limited number of tokens, input and reply together. This limit is the **context window** | Choose what to include |
| **Variable** | The same input can produce different output | Validate results, and never assume an exact reply |
| **Isolated** | It outputs tokens and nothing else | Turn some outputs into real actions |

**Clarification:** chat apps seem to remember what you said earlier. The model doesn't. Something supplies the conversation again with each message: usually the app, or sometimes a provider service that stores it for you. Either way, the memory is in the software around the model.

## Messages and roles

Chat models take a list of **messages**, each labeled with a **role**. Names vary a little between providers.

| Role | Who wrote it | Example |
| --- | --- | --- |
| `system` | The developer | "You help customers with orders." |
| `user` | The person | "Where is order 1042?" |
| `assistant` | The model | "Your order is in Denver," or a request to use a tool |
| `tool` | Your code, reporting a result | `{"status":"shipped"}` |

The model has only two sources of knowledge: this list, and what it learned in training. Your order data was never in its training, so if it isn't in the list, the model doesn't have it.

## Tool calling: how text becomes action

A **tool** is a function that you allow the model to request. **Tool calling** (also called function calling) is the convention that lets it do so:

1. You send the messages, plus a description of each available tool.
2. The model replies with either normal text or a structured request, such as:

   ```json
   { "id": "call_1", "name": "get_order", "arguments": { "id": 1042 } }
   ```

3. **Your code** (or the framework acting for you) reads the request, decides whether to allow it, and runs the function.
4. You append the result as a `tool` message with the same `id`, then call the model again.

```mermaid
sequenceDiagram
    participant App as Your code
    participant LLM as Model
    participant DB as Order system
    App->>LLM: messages + tool descriptions
    LLM-->>App: request get_order(1042)
    Note over App: The model has now stopped.<br/>Nothing has happened yet.
    App->>DB: look up 1042
    DB-->>App: shipped, TRK-77
    App->>LLM: earlier messages + request + result
    LLM-->>App: next request, or final answer
```

**A common misunderstanding** is that the model runs the tool. It never does. It writes a request, like a diner filling in an order slip. The kitchen decides whether and how to cook. (Some providers offer hosted tools, such as web search, that run on their servers. Even there, software around the model runs the tool, not the model.)

The gap between *request* and *execution* is the most valuable place in the system. Validation, permission checks, human approval, and logging all go there.

Why does the model produce such tidy requests? It has been trained on examples of tool use, and many providers can also restrict generation so that the output matches a given format. That makes the *shape* reliable. It doesn't make the *values* correct: `{"id": 1024}` is perfectly formed and still the wrong order.

## Degrees of autonomy

"Agent" isn't a yes-or-no label. What changes is **who decides the next step**.

| Level | Who picks the next step | Example |
| --- | --- | --- |
| Single call | There is no next step | Summarize this email |
| Fixed chain | The code | Summarize, then translate |
| Router | The model, once, from a fixed set of paths | Send to billing or shipping |
| Agent | The model, repeatedly, until it is done | Resolve this customer's problem |

Fixed chains and routers are often called **workflows**, because your code sets out the possible paths. All of the last three can be called *agentic systems*.

Moving down the table gains flexibility and loses predictability. A useful rule is to **stop at the first level that solves the problem**. [Choosing an Approach](10-Choosing-an-Approach.md) covers this decision in more detail.

## Key ideas

- A model turns text into text, and keeps nothing between calls.
- A tool call is a *request*. Code outside the model decides whether to carry it out.
- Autonomy is a scale. Use the least that solves the problem.

## Check your understanding

<details>
<summary>1. A user says "My name is Ana." Two messages later the assistant uses her name. Where was the name stored?</summary>

In the conversation history kept by the software around the model, which was supplied again with each call. The model itself stored nothing.
</details>

<details>
<summary>2. A model replies with a request for <code>delete_account(7)</code>. Is the account deleted?</summary>

No. The reply is only data. The account is deleted only if your code runs the function, which is why the check belongs there.
</details>

<details>
<summary>3. The provider guarantees that tool arguments match your schema. Can you skip validation?</summary>

No. The guarantee covers form, not meaning. The arguments may be well formed and still name the wrong record, or one this user isn't allowed to see.
</details>
