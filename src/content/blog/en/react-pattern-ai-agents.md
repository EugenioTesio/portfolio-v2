What makes an AI agent different from a traditional LLM?

Is it the model? The number of parameters? The context window? The tools it has access to?

Part of the answer lies in a surprisingly simple architectural pattern introduced in 2022: **ReAct, short for Reasoning and Acting.**

## From generating answers to solving problems

A traditional LLM interaction follows a relatively straightforward flow:

**Input → LLM → Output**

But what happens when the model needs information it doesn't have? When it needs to execute code, query a database, interact with an API, or validate its own solution?

This is where ReAct comes into play.

Instead of immediately generating an answer, the agent operates within a feedback loop:

**Reason → Act → Observe → Repeat**

Each iteration provides new information that influences the next decision.

![Animation in two panels. In the top panel, a traditional LLM call moves once from Input through the LLM to Output. In the bottom panel, a ReAct agent cycles through Reason, Act and Observe three times. Each Act reaches the environment of tools, code, APIs and data, and each Observe adds a new observation to the agent's context. After the third iteration the agent produces a final answer.](/blog/react-pattern-ai-agents/react-loop-en.gif)

*A single call answers from what the model already knows. The loop adds what the environment reports back.*

The model is no longer limited to generating a response. It can progressively interact with its environment to accomplish an objective.

## A surprisingly simple prompt

One of the most interesting examples is the classic ReAct prompt published by Harrison Chase in the LangChain Hub.

Its structure defines a small set of concepts:

- **Question:** The user's objective.
- **Thought:** Determine what to do next.
- **Action:** Select an available tool.
- **Action Input:** Provide the tool's parameters.
- **Observation:** Receive the execution result.
- **Final Answer:** Complete the task.

The intermediate steps can be repeated until the agent determines that it has sufficient information.

What makes this interesting is not the complexity of the prompt, but the behavior that emerges when it is combined with an execution runtime. The model never runs anything itself. It writes text up to the point where an observation should appear. The runtime stops generation there, parses the requested action, executes it, and appends the real result before calling the model again.

```text
Question: Do all tests pass on this branch?
Thought: I need to run the test suite.
Action: run_shell
Action Input: flutter test
Observation: 41 passed, 1 failed
Thought: One test fails. I can answer.
Final Answer: No. 1 of 42 tests fails.
```

![Animation of a ReAct transcript being written. On the left, three cards for the LLM, the runtime and the environment light up in turn. The LLM writes the Thought, Action and Action Input lines. Generation stops before Observation. The runtime parses the action and calls run_shell with flutter test in the environment, which returns 41 passed and 1 failed. The runtime appends that as the Observation line, and the LLM writes a final Thought and the Final Answer.](/blog/react-pattern-ai-agents/react-prompt-en.gif)

*Amber lines come from the model. The Observation comes from the runtime, so it reflects what actually happened.*

The LLM makes decisions. The runtime executes actions. The environment provides feedback.

## A real-world example: AI coding agents

Imagine asking an AI coding agent:

*Fix the failing unit tests in my Flutter application.*

A ReAct-style agent could follow this execution flow:

**Iteration 1**
- Reason: Identify the failing tests.
- Act: Execute `flutter test`.
- Observe: A repository test fails.

**Iteration 2**
- Reason: Investigate the affected implementation.
- Act: Read the repository and its dependencies.
- Observe: Identify a potentially incorrect asynchronous operation.

**Iteration 3**
- Reason: Apply a possible solution.
- Act: Modify the source code.
- Observe: The modification is applied.

**Iteration 4**
- Reason: Validate the solution.
- Act: Execute the tests again.
- Observe: All tests pass.

The agent can now report the changes and their validation results.

![Animation of four iterations. Iteration 1 runs flutter test and one repository test fails. Iteration 2 opens transaction_repository.dart and highlights a forEach loop whose async save callbacks are never awaited. Iteration 3 replaces that loop with await Future.forEach. Iteration 4 runs flutter test again and all 42 tests pass. The agent then reports one file changed and 42 of 42 tests passing.](/blog/react-pattern-ai-agents/coding-agent-en.gif)

*Each iteration is checked against the real workspace before the next decision.*

This is an illustrative execution trace, not a transcript of the model's private reasoning. The bug in it is a familiar one: `Iterable.forEach` discards the futures its async callbacks return, so nothing waits for the saves. If you want the details, I covered it in [What Runs Next? Futures, Microtasks, and the Flutter Event Loop](/blog/flutter-futures-and-the-event-loop?lng=en).

The important distinction is that the agent isn't simply predicting a solution. It is testing its assumptions against an external environment.

## ReAct and the modern AI ecosystem

The original pattern helps us understand how several modern AI engineering concepts fit together.

| Concept | Responsibility |
|---|---|
| ReAct | Iterative decision-making |
| Tool Calling | Structured action requests |
| MCP | Standardized access to tools and context |
| Skills | Specialized procedural knowledge |
| Rules | Behavioral instructions and constraints |
| Hooks | Programmatic execution and validation |
| Memory | Retention of relevant information |
| Subagents | Delegation of specialized tasks |
| Agent Harness | Execution, coordination and lifecycle management |

![Animation of the Reason, Act, Observe ring with a pulse travelling around it. Concepts appear one at a time and connect to the step they shape. Rules, Skills and Memory connect to Reason. Tool calling, MCP and Subagents connect to Act. Hooks connect to Observe. Finally a dashed frame labeled Agent harness surrounds everything.](/blog/react-pattern-ai-agents/agent-ecosystem-en.gif)

*One way to place them: most of these concepts strengthen one step of the loop, and the harness runs the whole thing.*

These concepts are complementary rather than competing.

Modern agents may no longer rely on the original text-based ReAct prompt. Native tool calling, structured outputs, reasoning models, and orchestration frameworks provide more sophisticated mechanisms.

However, the fundamental idea remains relevant:

**Make a decision, execute an action, evaluate the result, and adapt.**

## The challenges of building production-ready agents

Implementing a feedback loop is relatively straightforward.

Making it reliable is an entirely different engineering problem.

What happens when an agent repeatedly executes the same action? When a tool returns incorrect information? When the agent consumes too many tokens? When it decides to perform an irreversible operation?

Production-ready agents require additional mechanisms:

- Maximum iteration limits.
- Token and execution budgets.
- Tool permissions and input validation.
- Human approval checkpoints.
- Error recovery strategies.
- Observability and execution tracing.
- Deterministic validation wherever possible.

![Animation of five proposed actions passing through four gates: permissions, input validation, human approval, and execute plus verify. Reading a file passes. Writing to a path outside the project is rejected by input validation. A forced git push waits for human approval and is declined. Running the tests executes and reports exit code 1. Running the same tests again with nothing changed is flagged as a repeated action, and the iteration limit stops the loop. Iteration and token meters fill up, and a trace panel records every step.](/blog/react-pattern-ai-agents/guardrails-en.gif)

*None of these decisions depends on the model behaving well. They are enforced around it.*

A prompt can guide an agent's behavior, but it cannot replace architectural safeguards.

## A paradigm shift in software engineering

Traditional software usually executes control flows explicitly defined by developers.

Agentic software introduces the possibility of dynamically selecting parts of that control flow at runtime.

Instead of defining every possible execution path, engineers define objectives, capabilities, constraints, and validation mechanisms.

![Animation comparing two panels over two runs. On the left, traditional software follows a flowchart: a request reaches a validity check and takes either the yes edge to Save or the no edge to Show error, both written in advance. On the right, an agent with the goal of passing tests picks a different sequence of capabilities in each run, such as running tests, reading code, editing code and searching docs, all inside a dashed constraints boundary. In the second run, an attempt to push to main is blocked at the boundary, and both runs must pass validation before reaching Done.](/blog/react-pattern-ai-agents/control-flow-en.gif)

*The path changes between runs. The goal, the boundary and the validation step don't.*

The resulting system can adapt its execution strategy based on intermediate results.

This changes what we need to design, test, monitor, and maintain.

The challenge is no longer exclusively about writing software that performs a task. It is also about building systems that can decide how to perform that task within controlled boundaries.

## Final thoughts

ReAct demonstrates that the power of an AI agent does not come exclusively from the intelligence of its underlying model.

It also comes from the architecture surrounding it.

A capable model with poorly designed tools, insufficient feedback, and weak validation can produce unreliable results.

A well-designed agent combines reasoning, execution, observation, and control.

Perhaps one of the most important questions for AI engineers is not:

**How can we make our models smarter?**

But rather:

**How can we build better systems around their intelligence?**

### Further reading

- [ReAct: Synergizing Reasoning and Acting in Language Models (original paper)](https://arxiv.org/abs/2210.03629)
- [The classic ReAct prompt in the LangChain Hub](https://smith.langchain.com/hub/hwchase17/react/d15fe3c4?tab=0)
- [Building Effective Agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents)
