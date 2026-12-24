# Glossary

[← Agentic Frameworks Guide](../README.md) | [Previous: Choosing an Approach](10-Choosing-an-Approach.md)

Short definitions for quick reference. Each link goes to the page with the full explanation.

| Term | Meaning | More |
| --- | --- | --- |
| **A2A** | Agent2Agent, a protocol for agents to communicate with each other | [Tools](04-Tools.md#mcp-a-common-plug-for-tools) |
| **Agent** | A model with instructions and tools, run in a loop, that influences its own next step | [From Model to Agent](01-From-Model-to-Agent.md#degrees-of-autonomy) |
| **Agent loop** | Call the model, run the requested tools, add the results, repeat | [The Agent Loop](02-The-Agent-Loop.md) |
| **Agentic framework** | A library for building programs in which a model helps decide what to do next | [Overview](../README.md) |
| **Checkpoint** | A saved copy of a run's state, used to resume it | [Durability](07-Durability-and-Human-Approval.md#checkpoints) |
| **Compaction** | Replacing old context with a summary | [Context](05-Context-State-and-Memory.md#ways-to-manage-context) |
| **Confused deputy** | A trusted program tricked into misusing its authority | [Safety](08-Safety-and-Control.md#permissions-whose-authority-is-it) |
| **Context** | The tokens sent in one model call | [Context](05-Context-State-and-Memory.md) |
| **Context engineering** | Choosing the best content for each model call | [Context](05-Context-State-and-Memory.md#more-isnt-always-better) |
| **Context window** | The most tokens one call can hold, input and reply together | [From Model to Agent](01-From-Model-to-Agent.md#what-a-model-call-really-is) |
| **Durable execution** | Being able to stop at any point and continue later | [Durability](07-Durability-and-Human-Approval.md) |
| **Edge** | A connection in a graph that says what runs next | [Workflows](06-Workflows-and-Multi-Agent-Systems.md#workflows-as-graphs) |
| **Embedding** | A list of numbers representing the meaning of a text | [Context](05-Context-State-and-Memory.md#long-term-memory) |
| **Evaluation** | A repeatable test of an agent's quality | [Evaluation](09-Tracing-and-Evaluation.md#evaluation) |
| **Guardrail** | A check on what goes into or comes out of an agent | [Safety](08-Safety-and-Control.md#controls-roughly-from-strongest-to-weakest) |
| **Handoff** | One agent passing control of the conversation to another | [Multi-agent](06-Workflows-and-Multi-Agent-Systems.md#several-agents) |
| **Human in the loop** | A person approving, correcting, or informing a run in progress | [Approval](07-Durability-and-Human-Approval.md#pausing-for-a-person) |
| **Idempotent** | Having the same effect whether done once or several times | [Durability](07-Durability-and-Human-Approval.md#the-hard-part-actions-that-happen-twice) |
| **JSON Schema** | A standard way to describe the shape of JSON data | [Tools](04-Tools.md#what-the-model-sees) |
| **LLM** | Large language model: a program trained to continue text | [From Model to Agent](01-From-Model-to-Agent.md#what-a-model-call-really-is) |
| **MCP** | Model Context Protocol, a standard for connecting agents to tools and data | [Tools](04-Tools.md#mcp-a-common-plug-for-tools) |
| **Memory** | Information kept across sessions | [Context](05-Context-State-and-Memory.md#long-term-memory) |
| **Middleware** | Code that wraps a step to act before, after, or instead of it | [Anatomy](03-Anatomy-of-a-Framework.md#middleware-wrapping-a-step) |
| **Node** | One unit of work in a graph | [Workflows](06-Workflows-and-Multi-Agent-Systems.md#workflows-as-graphs) |
| **Orchestration** | Coordinating several steps or agents | [Workflows](06-Workflows-and-Multi-Agent-Systems.md) |
| **Prompt caching** | Paying less for a beginning identical to a recent call | [Context](05-Context-State-and-Memory.md#it-costs-more-than-you-might-expect) |
| **Prompt injection** | Text crafted so that a model follows it as an instruction | [Safety](08-Safety-and-Control.md) |
| **RAG** | Retrieval-augmented generation: finding relevant text and adding it to the context | [Context](05-Context-State-and-Memory.md#long-term-memory) |
| **ReAct** | Alternating reasoning with actions | [The Agent Loop](02-The-Agent-Loop.md#reason-act-observe) |
| **Reducer** | A rule for combining updates to the same state value | [Workflows](06-Workflows-and-Multi-Agent-Systems.md#combining-parallel-updates) |
| **Run** | One execution of the agent loop, from a request to its end | [The Agent Loop](02-The-Agent-Loop.md#four-words-for-how-much) |
| **Runtime** | The part of a framework that runs the loop | [Anatomy](03-Anatomy-of-a-Framework.md#four-jobs) |
| **Sandbox** | An isolated environment for running untrusted code | [Safety](08-Safety-and-Control.md#controls-roughly-from-strongest-to-weakest) |
| **Session** | A whole conversation or task and its state, made of one or more turns. LangGraph calls it a *thread* | [Context](05-Context-State-and-Memory.md#state-more-than-a-transcript) |
| **Span** | One timed operation within a trace | [Tracing](09-Tracing-and-Evaluation.md#tracing) |
| **State** | Everything recorded about one session | [Context](05-Context-State-and-Memory.md#state-more-than-a-transcript) |
| **Step** | One pass through the loop, or one unit of work in a workflow | [The Agent Loop](02-The-Agent-Loop.md#four-words-for-how-much) |
| **Superstep** | One round of graph execution, in which all ready nodes run | [Workflows](06-Workflows-and-Multi-Agent-Systems.md#going-deeper-how-a-graph-runs) |
| **Token** | A chunk of text, such as a word or part of one | [From Model to Agent](01-From-Model-to-Agent.md#what-a-model-call-really-is) |
| **Tool** | A function that the model may request | [Tools](04-Tools.md) |
| **Tool calling** | The convention by which a model requests a tool in structured form | [From Model to Agent](01-From-Model-to-Agent.md#tool-calling-how-text-becomes-action) |
| **Trace** | The record of one run, made of nested spans | [Tracing](09-Tracing-and-Evaluation.md#tracing) |
| **Turn** | A user's message and everything done to answer it | [The Agent Loop](02-The-Agent-Loop.md#four-words-for-how-much) |
| **Workflow** | Steps whose possible paths are fixed by code | [Workflows](06-Workflows-and-Multi-Agent-Systems.md#workflow-or-agent) |
