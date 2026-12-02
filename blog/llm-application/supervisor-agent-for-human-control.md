# The Worker–Supervisor Pattern: Dual Agents for Human Control

## Contact Me

- Blog: <https://cugtyt.github.io/blog/llm-application/index>
- Email: <cugtyt@qq.com>
- GitHub: [Cugtyt@GitHub](https://github.com/Cugtyt)

---

## The Task Was Running, but I Was Losing Track

Recently, I have been giving Codex long, complex tasks. The worker can keep moving through investigation, implementation, and verification, but following that movement is a task of its own.

In my recent use of GPT models, I have also found their responses less natural and harder to understand. Even when the worker explains its progress, I often have to reread the wording to work out what it means and why the step matters. That adds to the effort of following an already complex task.

I want to understand whether the worker is following my instructions, staying within scope, and making progress toward the outcome I asked for. That includes checking whether it is taking a reasonably direct path and avoiding unnecessary work. Answering those questions means reconstructing intent from messages, tool calls, intermediate results, and changing plans. A plausible explanation of the latest step does not tell me whether the overall direction still makes sense.

My earlier post on [process supervision for AI coding](./ai-coding-process.md) focused on agreeing on the design before implementation. That remains useful, but agreement at the beginning does not remove the need to follow a long execution. The worker can make many decisions after that agreement.

I found myself doing a second job: monitoring the work I had delegated. The issue was not simply a lack of progress updates. It was the effort of interpreting them.

## Subagents Did Not Remove the Human's Monitoring Burden

A main or router agent can coordinate work, delegate subtasks, offload context, integrate results, and own task completion. That is an execution responsibility. [Context offloading through subagents](./context-offload-via-subagent.md) can help the main agent avoid carrying every detail itself.

DeepSeek's [SuperAgent research prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) provides a concrete example of a router–worker design. Its [execution documentation](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md) describes a main routing session and a separate executor session for each task. Its [design philosophy](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md) emphasizes minimizing human attention: the agent stays quiet while working and speaks when it has a result, needs a decision, or cannot finish.

That approach keeps routine progress out of the main conversation. Details are still available: the prototype has a [supervision panel](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/005-panel.md) with execution records, and people can interact directly with executor sessions. My concern is the effort needed to use that evidence to judge whether the work is following my intent. Moving details out of the conversation reduces messages; it does not by itself make the process easier to verify.

For complex tasks, I still need to observe the process. An agent can complete work according to its own interpretation and report success while producing something different from what I expected. For example, it might report that its tests pass after making a broader change than I requested, or validate a behavior that misses an important constraint. Those are possible failure modes of delegated work, not findings about this particular prototype. A success report alone cannot establish that the task, scope, and checks matched my request. Discovering the mismatch at the end can require reconstructing a long execution and reviewing substantial work. This is the verification burden I want the supervisor to help with while the task is still running.

From my perspective as the human, however, that entire hierarchy is still the worker. It is the system doing the task I assigned. Splitting the work among several agents may help execution without making the overall trajectory easier for me to follow. I still have to understand how the pieces relate to my request and whether their combined direction is justified.

The supervisor addresses that remaining monitoring and control burden. Its responsibility is not to divide the implementation more efficiently or assemble the final result. It is to help me judge whether the worker's activity remains aligned with what I want.

**In this pattern, I start the two agents separately.** I give the task directly to the worker, which remains responsible for execution and any subagents it uses. I separately start the supervisor to observe that work and help me steer it. The supervisor does not receive the task and delegate it to the worker.

## Starting a Separate Supervisor Alongside the Worker

After starting the worker and giving it the task, I started a separate supervisor to read the worker's progress and ask the questions I was struggling to keep answering: is it following the request, staying in scope, proceeding directly, and avoiding unnecessary work? The supervisor observes an existing work session; it does not create or manage the worker as its subagent.

I found it useful as a human proxy for those checks. I did not need another retelling of every tool call. I wanted an explanation of alignment, supported by evidence relevant to a decision.

```text
Human <---- task, progress, direct steering --------> Worker
Human <---- assessment, questions, approval --------> Supervisor

Worker ----- progress and evidence ----------------> Supervisor
Supervisor -- human-approved steering -------------> Worker

Worker
  +-- Optional subagents
  +-- Nested workers
```

I continue talking directly to the worker throughout the task and can steer it myself at any time. The separately started supervisor adds another conversation where I can ask about alignment and approve steering messages.

The observation can include both the main worker and its nested workers. Otherwise, a reassuring top-level summary could hide scope expansion below it. The useful output is something I can act on: what is happening, how it relates to my instructions, and what needs my attention.

## Steering Through the Supervisor

Observation alone helps me follow the task. Control requires a way to turn that understanding into a specific correction.

The sequence I want is straightforward. The supervisor observes the work, assesses it against my intent, and proposes a correction with evidence and a reason. I approve or adjust that proposal. The supervisor can then send the worker a specific message on my behalf and check whether the worker's response and subsequent actions reflect it.

Approval concerns the proposed change in direction; it is not required for every status update. The worker should continue routine work already authorized by the task.

### Illustrative Example: A Small Fix Expands into a Refactor

For an illustrative example, suppose I requested a small validation fix and a focused regression test, explicitly excluding a broader refactor:

- **Evidence:** The diff touches several unrelated modules, and the worker's plan now includes reorganizing shared validation code.
- **Proposed correction:** Keep the fix and regression test within the requested boundary. Separate the broader cleanup because the observed changes exceed the agreed scope.
- **Human approval:** I approve that correction, or adjust it if the worker has shown a genuine dependency that makes a wider change necessary.
- **Steer message:** “Keep this task limited to the validation fix and its regression test. Do not continue the shared-validation refactor. Separate your unrelated edits without disturbing existing user changes. If a broader change is required for correctness, explain the dependency before proceeding.”

After sending an approved message, the supervisor should inspect the next actions and diff, not treat “understood” as proof of compliance.

I need not read the full technical trace to decide whether to approve that proposal. But I should be able to inspect the supporting evidence. A concise assessment is useful only if it preserves that path back to the work.

## How Capable Does the Supervisor Need to Be?

My observation suggests that a simpler model may be enough for some supervision tasks, provided it can understand the request and the evidence. Checking whether a worker edited an excluded area or repeated an investigation may require less capability than solving the underlying engineering problem.

That is a hypothesis about the role, not a benchmark result. Scope alignment and technical correctness are different judgments. A change can stay perfectly within scope and still be wrong. Conversely, an apparently indirect investigation may be necessary to uncover a subtle dependency. Harder cases need enough expertise to distinguish justified work from drift.

I would test usefulness through ordinary review: what drift did the supervisor miss, which warnings were false alarms, and how much trace reading did I still need? A shorter summary alone would not establish that the supervision was reliable.

## The Supervisor Also Needs Boundaries

The reference should be my original instructions together with later decisions I have made. The supervisor should not silently replace them with its own preference for a cleaner design or a shorter route.

It also needs to observe actual actions and artifacts, not rely only on the worker's self-summary. Missing evidence should remain visible: “I have not inspected the nested worker's changes” is more useful than unwarranted reassurance.

This connects to [observability and manipulability](./observability-manipulability-for-self-improving-harness.md): the supervisor needs access to evidence about the current task and a way to deliver a human-approved correction. Those interfaces make its assessment actionable.

The supervisor should avoid interrupting justified exploration or producing a second overwhelming stream. It should surface consequential drift and decisions, with enough context for me to judge them.

I still own the request and the decision to change it. What I want from the supervisor is help keeping that authority practical while the worker handles a complex task.
