# Agentic Frameworks: A Conceptual Guide

An **agentic framework** is a software library for building programs in which a language model helps decide what to do next. The framework lets the model request actions, carries them out, and shows it the results. This guide explains what these frameworks are, why they exist, and how they work inside.

It is about the ideas, not any one product. [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/) and [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) appear as examples of how real frameworks express those ideas.

**Who it is for:** programmers. You don't need any experience with AI.

## Start with something familiar

Imagine an expert consultant who can only communicate by letter. The consultant has read a great deal, but:

- can't look anything up in your systems
- can't do anything except write back
- forgets you completely after each letter

A **large language model** (LLM) is much like this. It receives text and produces text. By itself it can't open your database, issue a refund, or remember yesterday.

Now give the consultant an assistant. The consultant writes, "Please look up order 1042." The assistant does it, adds the result to the file, and sends the whole file back. This repeats until the consultant writes a final answer.

The assistant is the job an agentic framework does. **The model decides. The framework carries out, records, and controls.**

> **Where the analogy breaks down:** a human consultant understands your business and can be held responsible. A model produces likely text from what is in front of it, and it can be confidently wrong. Much of a framework exists because of that difference.

## The problem it solves

A customer asks, "Where is order 1042?"

**Before: the model on its own**

```text
User:   Where is order 1042?
Model:  I don't have access to your order information. Please check your account.
```

At best, the model admits it can't know. At worst, it invents a plausible answer.

**After: the model with a framework around it**

```text
User:       Where is order 1042?
Model:      Please run get_order(1042)
Framework:  Result: shipped, tracking number TRK-77
Model:      Please run track_package("TRK-77")
Framework:  Result: in Denver, arriving Friday
Model:      Your order is in Denver and should arrive Friday.
```

Nobody programmed the sequence "look up the order, then track the package." The model chose the second step after reading the result of the first. That is what makes the system **agentic**: the model influences which steps happen, and in what order.

## The idea in one picture

```mermaid
flowchart LR
    U([User]) <--> F[Framework]
    F -->|the text so far| M[[Model]]
    M -->|an answer, or a<br/>request for an action| F
    F <-->|runs approved<br/>actions| T[(Your systems)]
```

Notice that no arrow joins the model to your systems. Everything it wants to do passes through the framework, where your code can check it, limit it, or refuse it. If you remember one idea from this guide, make it that one.

## Three terms to separate

| Term | Meaning | Example |
| --- | --- | --- |
| **Model** | Produces text. Takes no actions by itself | GPT, Claude, Llama |
| **Agent** | A model plus instructions and a set of actions it may request, run repeatedly until a task is done | An order-support assistant |
| **Framework** | Reusable code for building and running agents | Microsoft Agent Framework, LangGraph |

## Why frameworks were created

The basic back-and-forth takes about 50 lines of code. The difficulty is everything around it:

| Question | Explained in |
| --- | --- |
| How does the model know what it may request? | [Tools](docs/04-Tools.md) |
| What if it asks for something that doesn't exist? | [Tools](docs/04-Tools.md) |
| What if it never stops? | [The Agent Loop](docs/02-The-Agent-Loop.md) |
| What if the conversation gets too long for the model to read? | [Context, State, and Memory](docs/05-Context-State-and-Memory.md) |
| What if the server restarts halfway through? | [Durability and Human Approval](docs/07-Durability-and-Human-Approval.md) |
| What if a person must approve an action? | [Durability and Human Approval](docs/07-Durability-and-Human-Approval.md) |
| What if someone tricks the model? | [Safety and Control](docs/08-Safety-and-Control.md) |
| How do you find out why it did that? | [Tracing and Evaluation](docs/09-Tracing-and-Evaluation.md) |

Developers kept solving these same problems for each project. Frameworks collect the solutions into reusable pieces, much as web frameworks collected routing, sessions, and authentication.

## Contents

**New to the topic?** Read this page and then pages 1 to 3 in order. They hold the core ideas, and everything else builds on them. After that, read what you need.

| Page | What it covers | Level |
| --- | --- | --- |
| **Core** | | |
| 1. [From Model to Agent](docs/01-From-Model-to-Agent.md) | How something that only writes text can trigger an action | Beginner |
| 2. [The Agent Loop](docs/02-The-Agent-Loop.md) | The engine at the center, with a small program to run | Beginner |
| 3. [Anatomy of a Framework](docs/03-Anatomy-of-a-Framework.md) | The parts, and how one request travels through them | Beginner to intermediate |
| **The parts in depth** | | |
| 4. [Tools](docs/04-Tools.md) | Describing, checking, and designing actions, and the MCP standard | Intermediate |
| 5. [Context, State, and Memory](docs/05-Context-State-and-Memory.md) | What the model sees, and what gets remembered | Intermediate |
| 6. [Workflows and Multi-Agent Systems](docs/06-Workflows-and-Multi-Agent-Systems.md) | Combining several steps or several agents | Intermediate to advanced |
| 7. [Durability and Human Approval](docs/07-Durability-and-Human-Approval.md) | Pausing, crashing, and resuming safely | Advanced |
| **Running agents responsibly** | | |
| 8. [Safety and Control](docs/08-Safety-and-Control.md) | Attacks, permissions, and limits | Intermediate |
| 9. [Tracing and Evaluation](docs/09-Tracing-and-Evaluation.md) | Seeing what happened, and measuring whether it is good | Intermediate |
| 10. [Choosing an Approach](docs/10-Choosing-an-Approach.md) | Whether you need an agent or a framework at all | Beginner |
| **Reference** | | |
| 11. [Glossary](docs/11-Glossary.md) | Short definitions to look up as you read | Any |

Sections marked **Going deeper** are optional on a first reading. Pages 1 to 9 end with questions and hidden answers. Try to answer before you open them, because recalling an idea fixes it in memory better than rereading it.

## Running the examples

You can follow the guide without running anything. If you want to experiment, no example needs an API key or a real model, except the short ones marked *Illustrative*, which show what framework code looks like.

**C#** (most examples) needs the [.NET 10 SDK](https://dotnet.microsoft.com/download) or later:

```bash
dotnet new console -o agent-demo
cd agent-demo
# Replace everything in Program.cs with the example, then:
dotnet run
```

**Python** is used for the two LangGraph examples, because LangGraph has no C# version. Each is explained in words as well:

```bash
pip install langgraph
python example.py
```
