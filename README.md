# SOVEREIGN

SOVEREIGN is an experimental TypeScript framework for augmenting AI-agent applications with structured task management, evidence-aware evaluation, decisions, pattern analysis, memory, and outcome traceability. It also includes a prototype workflow for Principle of Recursive Systems Engineering (PRSE).

This repository is a framework prototype and reference implementation—not a hosted service or a complete autonomous-agent runtime. Host applications provide their own models, tools, persistence, and operational safeguards.

## Project status

- Language: TypeScript (ES modules, Node.js `NodeNext`)
- License: Apache License 2.0
- Package version: `0.1.0` (local repository package; no published-registry installation is documented)
- Main entry point: `src/index.ts`
- Build output: `dist/`

## Current capabilities

The core library contains:

- **Task management:** task requirements, lifecycle states, child tasks, traces, and resource-budget checks.
- **Execution components:** tool contracts, a tool registry, evidence collection, execution traces, and an in-memory authorization manager.
- **Evaluation:** configurable criteria, evidence-based evaluation results, completion verdicts, and quality dimensions.
- **Structured decisions:** CHOICE, SCORE, and NOUL judgments, with deterministic default provider and routing policy.
- **Pattern analysis:** observations and recurring-pattern discovery.
- **Memory:** categorized records, retrieval, conflict detection, and memory import/export.
- **Outcome graph:** links objectives, requirements, artifacts, tests, judgments, and outcomes for traceability.
- **PRSE prototype:** 12 named engineering phases, phase criteria, iteration history, stopping-condition checks, pattern analysis, and session reports.

The default components are intentionally lightweight and mostly in-memory. In particular, PRSE phase execution currently produces placeholder phase outputs; it does not perform research, write code, run tests, or deploy a solution on its own.

## Repository layout

```text
.
├── .eslintrc.cjs
├── demo.ts
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── src/
│   ├── index.ts
│   ├── types.ts
│   ├── task-manager.ts
│   ├── execution-engine.ts
│   ├── evaluation-engine.ts
│   ├── decision-engine.ts
│   ├── pattern-analysis.ts
│   ├── memory.ts
│   ├── outcome-graph.ts
│   └── prse/
│       ├── engine.ts
│       ├── index.ts
│       └── types.ts
├── tests/
│   └── unit/
│       ├── core.test.ts
│       └── prse.test.ts
└── LICENSE
```

## Requirements

- Node.js with npm

## Install and build

Clone the repository, then from its root run:

```bash
npm install
npm run build
```

The TypeScript compiler writes JavaScript and declaration files to `dist/`. The package metadata points to `dist/index.js` and `dist/index.d.ts`.

## Quick start

The main `Sovereign` class assembles the default in-memory components. This example creates a task and reads the aggregate status:

```ts
import { Sovereign } from "./src/index.js";

const sovereign = new Sovereign({
  initialPermissions: ["READ_FILE"],
  resourceBudget: {
    maxRepairIterations: 3,
    timeBudgetMs: 60_000,
    toolCallLimit: 20
  }
});

const task = sovereign.taskManager.createTask("Review a utility module", [
  {
    id: "req-1",
    type: "MANDATORY",
    description: "Identify whether the module exports the required function",
    acceptanceCriteria: ["The function is exported"],
    priority: 10,
    source: "user",
    dependencies: []
  }
]);

console.log(task.id, task.state);
console.log(sovereign.getStatus());
```

This creates and tracks a task; it does not connect an AI model or perform the requested work automatically.

### Registering and invoking a tool

Tools are supplied by the host application. A contract describes a tool; the handler implements it. For example:

```ts
sovereign.registerTool(
  "lookup",
  {
    name: "lookup",
    description: "Return a placeholder lookup result",
    acceptedInputs: { type: "object", properties: { query: { type: "string" } } },
    outputSchema: { type: "object", properties: { result: { type: "string" } } },
    preconditions: [],
    permissions: ["READ_FILE"],
    sideEffects: [],
    errors: [],
    resourceLimits: {
      maxExecutionTimeMs: 5_000,
      maxMemoryMb: 32,
      maxRetries: 0,
      maxConcurrentCalls: 1
    },
    validationRequirements: [],
    applicableConstraints: []
  },
  async ({ query }) => ({ result: `Received: ${String(query)}` })
);

const task = sovereign.taskManager.createTask("Run a lookup");
const authorized = await sovereign.executionEngine.checkAuthorization(["READ_FILE"]);
if (!authorized) throw new Error("Permission not granted");

const result = await sovereign.executionEngine.executeToolCall(task.id, "lookup", {
  query: "example"
});
console.log(result);
```

**Security note:** permissions and tool-contract fields are not a complete security boundary. The current tool-call method does not automatically enforce the contract's permission list before invoking a handler. The example explicitly checks permission first, but production hosts must implement and enforce their own authorization, input validation, isolation, and side-effect controls. Do not register tools with sensitive capabilities unless those controls are in place.

## Demo

`demo.ts` exercises the framework APIs using simulated tools and sample evidence; its handlers do not access the filesystem or run a real test process. Run it from the repository root with:

```bash
npx tsx demo.ts
```

## Development

```bash
npm test          # Run the Vitest suite once
npm run test:watch
npm run typecheck # Type-check without emitting build output
npm run lint      # Lint TypeScript source files
npm run build     # Compile and emit declarations to dist/
```

Tests are in `tests/unit/` and cover the core modules and PRSE prototype.

## Design principles

- **Evidence before confidence:** keep observations and judgments distinguishable and traceable.
- **Outcome over output:** assess work against requirements and acceptance criteria.
- **Explicit uncertainty:** represent unsupported or inconclusive results rather than treating them as verified.
- **Bounded autonomy:** model permissions, resource budgets, and stopping conditions explicitly.
- **Traceability:** connect requirements, evidence, artifacts, and decisions in the outcome graph.

## Limitations

SOVEREIGN is an early-stage engineering substrate, not a production-ready agent platform. Default decision-making is deterministic; storage and authorization are in-memory; no model provider, durable database, scheduler, server, or deployment runtime is included. Some APIs are scaffolding or prototypes, and callers should review their behavior and security properties before relying on them.

## License

Licensed under the Apache License 2.0. See [`LICENSE`](LICENSE) for the full text.
