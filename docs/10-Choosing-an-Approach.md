# Choosing an Approach

[← Agentic Frameworks Guide](../README.md) | [Previous: Tracing and Evaluation](09-Tracing-and-Evaluation.md) | [Next: Glossary →](11-Glossary.md)

> **Level:** beginner. **Builds on:** pages 1 to 3.

The earlier pages explained how agents work. This one is about judgment: whether you need an agent, whether you need a framework, and what to look for in one.

## Do you need an agent?

```mermaid
flowchart TB
    A{Can ordinary code<br/>do it reliably?} -->|yes| A1([Write the code])
    A -->|no| B{Is one model call<br/>enough?}
    B -->|yes| B1([Single call,<br/>with data added if needed])
    B -->|no| C{Are the steps<br/>known in advance?}
    C -->|yes| C1([Workflow])
    C -->|no| D{Can results be checked<br/>and mistakes undone?}
    D -->|yes| D1([Agent])
    D -->|no| D2([Agent with approval,<br/>or keep a person in charge])
```

Microsoft's own documentation for its agent framework makes the first point too: if a function can handle the task, write the function.

An agent fits when the path can't be predicted, the task is worth the extra cost and delay, and there is feedback from the world to steer by. Coding agents do well partly because compilers and tests supply constant, honest feedback.

| Task | Suitable approach | Reason |
| --- | --- | --- |
| Calculate sales tax | Code | The rules are exact |
| Classify an email | Single call | One judgment |
| Extract, validate, and save an invoice | Workflow | The steps are fixed |
| Find out why a build fails | Agent | Each clue decides the next step |
| Approve a loan | Workflow with a person deciding | High stakes, and accountability is required |

## Do you need a framework?

You have seen a [complete loop](02-The-Agent-Loop.md) in about 50 lines. For a small tool, that and a provider's client library may be enough.

| Without a framework | With a framework |
| --- | --- |
| Everything is visible | Common problems are already solved |
| Few dependencies | Integrations and tracing are included |
| You build state, retries, and approval | You learn its concepts and its limits |
| Best for learning and simple agents | Best for long-running or team systems |

**The cost of abstraction:** a framework hides prompts and control flow, and a bug may lie in the part you can't see. Before adopting one, make sure you can view the exact messages sent to the model.

It is reasonable to begin without one, and adopt one when you notice yourself building checkpoints, approvals, or tracing by hand.

## How to compare frameworks

Feature lists look alike and go out of date quickly. These questions last longer, and each comes from an earlier page:

1. **Loop:** can I see and limit each step? ([The Agent Loop](02-The-Agent-Loop.md))
2. **Interception:** can my code run before every tool call? ([Anatomy](03-Anatomy-of-a-Framework.md))
3. **Tools:** can I use ordinary functions, and does it support MCP? ([Tools](04-Tools.md))
4. **Context:** can I control exactly what is sent? ([Context, State, and Memory](05-Context-State-and-Memory.md))
5. **Control flow:** can I mix fixed steps with agents? ([Workflows](06-Workflows-and-Multi-Agent-Systems.md))
6. **Durability:** can it pause for days, and what runs again on resuming? ([Durability](07-Durability-and-Human-Approval.md))
7. **Visibility:** does it export standard traces? ([Tracing](09-Tracing-and-Evaluation.md))
8. **Leaving:** how much of my code would survive a change of framework?

For the last one, keep your tools as plain functions and your business rules outside the framework. Then the framework is a layer you can replace.

## Common misconceptions

| Belief | Reality |
| --- | --- |
| "The model runs the tools." | It requests them. Code runs them |
| "Agents learn from each conversation." | The weights don't change. Memory is stored text that is retrieved later |
| "More agents means more intelligence." | It means more coordination, cost, and places to lose information |
| "A better prompt will make it safe." | Safety comes from permissions and limits |
| "A framework makes an agent reliable." | It supplies the tools for reliability. You still have to test |
| "Agents replace workflows." | They answer different needs and work well together |

## A path for practice

Each step adds one idea to the last:

1. Run the [C# loop](02-The-Agent-Loop.md#a-complete-loop-in-c). Add a third tool and extend `FakeModel` to use it.
2. Replace `FakeModel` with a real model. Compare the steps it chooses with your script.
3. Break things on purpose: return errors from a tool, set `MaxSteps` to 1, make a description vague. Watch what the model does.
4. Add logging and approval as [middleware](03-Anatomy-of-a-Framework.md#middleware-wrapping-a-step).
5. Save `messages` to a file after each step. Stop the program halfway, then resume it.
6. Write ten test tasks and measure the success rate.
7. Rebuild the agent in a framework. You will recognize each part, and know what it is doing for you.

## Further reading

- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic): workflow patterns, and advice on staying simple
- [ReAct](https://arxiv.org/abs/2210.03629) (Yao et al., 2022): the paper behind the reason-and-act loop
- [Model Context Protocol](https://modelcontextprotocol.io/specification/latest): the specification
- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/) and [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview): official documentation
