---
name: python-architecture
description: Python architecture guide for modules with small, well-defined interfaces, built on SOLID and Clean Architecture. Use when laying out a Python project or package, designing or refactoring a module, class or interface (Protocol/ABC), deciding where code or a dependency belongs, choosing a design pattern, or reviewing Python code for coupling, even when the user only says "structure this" or "clean this up".
---

# Python Architecture

Architecture keeps the cost of change low. Judge every design by one question: **when a requirement changes, how many modules must be edited, and can each be tested alone?**

Five words carry this skill:

- **Policy**: the business rules, the reason the program exists.
- **Detail**: whatever policy needs but should stay ignorant of: databases, HTTP, files, frameworks, vendor SDKs, the CLI, the clock.
- **Port**: an interface declared on the policy side, in policy's vocabulary, saying what policy needs from a detail.
- **Adapter**: a class on the detail side that satisfies a port by translating to one concrete technology.
- **Composition root**: the one place (`main`) that names concrete classes and hands adapters to policy.

**The dependency rule:** `import` statements point from detail toward policy. Adapters import ports, ports import domain types, and policy imports only other policy.

## Design a module

Run these steps for every new module, package, or class with collaborators. Size the result with "How much structure" before adding rings or ports.

1. **Name the responsibility and its actor.** One sentence: what the module decides, and the one actor (a role or an upstream system) whose requests would change it. Done when the sentence names a single actor and the module carries a domain name (`invoice_pricing`, `reminder_schedule`).
2. **Write the caller first.** Write the client code, a use case or a test, the way it should read. Done when the call site makes sense to a reader who knows nothing about what sits behind it.
3. **Lift the interface out of the caller.** The names and arguments the caller used are the interface; choose its form from "Interfaces". When the caller is policy and the module is a detail, the interface is a port and lives beside the caller. Done when every member of the interface is used by that caller.
4. **State the contract.** Parameters and return values are domain types, failures are domain exceptions, and each docstring says what every implementation guarantees. Done when a second implementation could be written from the interface alone.
5. **Implement behind the interface.** Whatever the caller did not ask for stays private: storage format, vendor, caching, retries. Done when the implementation can be replaced without editing the caller.
6. **Wire and test.** Construct the implementation in the composition root and pass it in. Test policy against an in-memory fake; test each adapter with the port's contract tests. Done when the policy tests run with no network, no database, and no `mock.patch`.
7. **Run the SOLID tests** on the result. Done when every test passes, or each failure is reported with the reason it is accepted.
8. **Hand back the design** when the request was for a design and not for code: the package tree with one line per module (responsibility, ring), each port as code, the composition-root wiring, and every trade-off accepted (a SOLID test left failing, a boundary deferred).

## Review existing code

1. **Map the imports.** List each package, the ring it acts as, and the packages it imports (`grep -rnE "^\s*(from|import) " src/`, or `lint-imports` when the project has contracts). Done when every package has a ring.
2. **List every import that points outward**: policy importing an adapter, a framework, or a vendor SDK, including imports under `TYPE_CHECKING` and inside functions. Done when the list is complete.
3. **Run the SOLID tests on the modules that change most** (`git log --format= --name-only | sort | uniq -c | sort -rn | head -20`). Structure pays where change happens, so that is where a violation costs.
4. **Report findings, costliest first.** Each finding: location, the rule or principle broken, the change it makes expensive, the smallest repair. Code that passes gets "no findings". Propose new structure only where a named change is being made expensive.

## Interfaces

**Choose the lightest form that states the contract.**

| The caller needs | Form |
|---|---|
| One operation that varies | A function type, `Callable[[Invoice], Decimal]` |
| A port to a detail, or several operations that vary together | `typing.Protocol`, declared beside the caller |
| Shared behaviour across implementations you own | `abc.ABC` with `@abstractmethod` |
| A stable collaborator: stdlib, a value object, a pure function | The concrete thing, imported directly |

Protocol is the default for ports. Conformance is structural, so the adapter never imports the port and the dependency stays one-way; the type checker verifies the match in the composition root, where the adapter is passed in. Choose ABC when the base class carries real behaviour for its subclasses; it fails at instantiation when a method is missing.

**Small, named for a role.** A port has one to three methods and is named for what it does for its client: `OverdueInvoices`, `Notifier`, `Clock`. One adapter may satisfy several ports at once.

**The package root is the public surface.** `__init__.py` re-exports the few names other packages need and lists them in `__all__`. Other packages import from the root (`from billing import send_reminders`); implementation modules carry a leading underscore (`_tax_tables.py`).

**Domain types cross; technology stays behind.** Parameters and results are frozen dataclasses, enums, and primitives. ORM rows, request objects, vendor responses, and untyped dicts are converted by the adapter. Failures cross as domain exceptions defined on the policy side.

**Narrow in front, deep behind.** A good interface is much smaller than what it hides. A module whose interface is as wide as its implementation only passes complexity through: merge it into its caller or give it more to hide.

## SOLID tests

Ask each question of the module and its interface.

| Principle | Test | Python smell | Repair |
|---|---|---|---|
| **S**ingle responsibility | Which one actor asks for changes here? | A class that computes, formats, and persists; one module importing both an ORM and a template engine; `utils.py` | Split by actor: one module per source of change |
| **O**pen-closed | Can the next variant be added by writing new code only? | The same `if kind == ...` or `match` on a type tag in several functions; a core function edited for every new format | Put the variation behind an interface; register variants in the composition root |
| **L**iskov substitution | Does every implementation keep all the port's promises? | An implementation that raises `NotImplementedError`, returns `None` where the others raise, or accepts less; `isinstance` ladders in the caller; a fake that behaves differently from the real adapter | Narrow the interface to what all can honour; run one contract test suite against every implementation, fakes included |
| **I**nterface segregation | Does each client use everything it depends on? | A ten-method `Storage` protocol; fakes full of stub methods; importing a heavy module for one helper | Split into role interfaces owned by their clients |
| **D**ependency inversion | Does policy name a volatile detail? | A use case importing `requests`, `boto3`, an ORM session, or `os.environ`, or calling `datetime.now()`; a business rule that needs `mock.patch` to test | Policy declares a port, an adapter satisfies it, the composition root injects it |

Depending on a concrete thing is fine when it is stable: stdlib types, your own value objects, numpy arrays in numeric code. Invert when the thing is volatile (still changing, or outside your control) or non-deterministic (network, clock, randomness, filesystem).

Read `references/solid.md` when a test fails and the repair is not obvious, or when explaining a violation: it holds a before and after for each principle.

## Rings

```
entrypoints ──▶ adapters ──▶ application ──▶ domain        (──▶ = "may import")
   detail                                    policy
```

| Ring | Holds | May import |
|---|---|---|
| `domain` | Entities, value objects, business rules, domain exceptions | Standard library, plus libraries that are the domain's own vocabulary (numpy in numeric code) |
| `application` | Use cases, one per user intent, and the ports they need | `domain` |
| `adapters` | Port implementations: repositories, API clients, notifiers, in-memory fakes | `application`, `domain`, third-party libraries |
| `entrypoints` | Composition root, HTTP routes, CLI commands, workers, settings | Everything |

Name top-level packages for what the system does (`billing/`, `catalog/`), with rings inside each. A tree of `models/`, `views/`, `services/` describes the framework and hides the business.

Read `references/clean-architecture.md` when creating a project layout, placing code in a ring, shaping a use case, working inside a framework (FastAPI, Django, a data or ML pipeline), splitting a codebase into components, or enforcing the dependency rule in CI.

## How much structure

A boundary costs a port, an adapter, wiring, and tests. Pay for it where change or testing needs it.

| Project | Structure |
|---|---|
| Script, notebook, one-off job | Pure functions for the logic, I/O in `main()` |
| Library or CLI tool | One package with a small public surface and private modules; a port only where a test must replace I/O |
| Service or application expected to live and change | The four rings, a port for each volatile detail, one composition root |
| Several domains or teams | One package per component, each with its own rings and public surface |

Introduce a port when the detail is volatile, when a test needs a substitute, or when a second implementation exists. Until then, take the concrete collaborator as a parameter: the seam is already there, and lifting a Protocol out of it later adds the Protocol and changes one annotation.

## Patterns

A pattern is a named answer to a force already present in the code: a second variant, a conditional repeated across functions, a test that needs a substitute. Start with the Python-native form: a function for Strategy or Command, a generator for Iterator, an injected instance for Singleton.

Read `references/design-patterns.md` before introducing a pattern or naming one in a review: it maps each force to one of the 23 GoF patterns, its Python form, and its cost.

## Code-level rules

- **Guard clauses first.** Return or raise early; keep nesting to three levels.
- **Size is a signal.** Aim for functions under 50 lines and modules under 200. Decompose a function past 80 lines; split a module past 200 along its responsibilities. A helper with one user stays private in the same module.
- **`def` for anything with a name.** Lambdas are for short inline arguments.
- **Specific exceptions.** Catch the narrowest type. Give each package one base exception with meaningful subclasses. Adapters translate third-party errors with `raise NotificationFailed(...) from exc`.
- **Extract duplication that changes for one reason.** Look-alike code serving different actors stays separate; merging it couples those actors.
- **Domain names.** `invoice_pricing.py`, `OrderCalculator`, `UserAuthenticator`. A module named `utils`, `helpers`, `common`, `shared`, or `misc` has no responsibility holding it together and collects unrelated code; give each function a home named for what it does.

## Library first

Search before writing: the standard library, then PyPI, then a hosted service. Hand-written retries, validation, auth, and argument parsing are liabilities that need maintenance, tests, and documentation; an established library (`tenacity` for retries, `pydantic` for validation at the edges) carries that cost.

Write custom code for business logic unique to the domain, performance-critical paths with special requirements, security-sensitive code that needs full control, cases where a dependency outweighs the few lines it replaces, and cases where nothing fits after a real evaluation.

A library is a detail. Put a volatile or vendor-specific one behind a port, so replacing it edits one adapter.
