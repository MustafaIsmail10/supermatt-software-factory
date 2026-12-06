# Clean Architecture in Python

How the rings in `SKILL.md` become packages, use cases, wiring, and CI checks. The ring table and the dependency rule live in `SKILL.md`; this file adds what is needed to apply them.

- [Layout](#layout)
- [What each ring contains](#what-each-ring-contains)
- [Crossing a boundary](#crossing-a-boundary)
- [Composition root](#composition-root)
- [Frameworks and databases are details](#frameworks-and-databases-are-details)
- [Project kinds](#project-kinds)
- [Components: grouping modules into packages](#components-grouping-modules-into-packages)
- [Enforcing the rule](#enforcing-the-rule)
- [Tests](#tests)
- [Partial boundaries](#partial-boundaries)

## Layout

One component, four rings:

```
src/billing/
├── __init__.py              # public surface of the component
├── domain/
│   ├── invoice.py           # entities and value objects
│   └── errors.py            # BillingError and its subclasses
├── application/
│   ├── ports.py             # ports shared by several use cases
│   ├── send_reminders.py    # one use case per module
│   └── charge_invoice.py
├── adapters/
│   ├── sqlite_invoices.py   # one module per technology
│   ├── smtp_notifier.py
│   └── memory.py            # in-memory adapters for tests and local runs
└── entrypoints/
    ├── main.py              # composition root
    ├── cli.py
    └── http.py
tests/
├── unit/                    # domain and application, in-memory adapters only
├── contract/                # one suite per port, run against every adapter
└── e2e/                     # a few paths through a real entrypoint
```

A port used by one use case is declared in that use case's module. It moves to `application/ports.py` when a second use case needs the same role.

## What each ring contains

**Domain.** Rules that would exist if the software did not: how an invoice total is computed, when it counts as overdue. Entities and value objects are dataclasses, frozen wherever the concept is a value. Identifiers are `NewType`s, money is `Decimal`. Rules are methods on the entity or pure functions beside it. All failures derive from one base exception per component. The domain does no I/O.

**Application.** One use case per user intent, named as a verb phrase: `send_reminders`, `charge_invoice`. A use case orchestrates: fetch through a port, ask the domain to decide, store or notify through a port. It is a function when it is stateless, and a class taking its ports in `__init__` when it has several collaborators. Rules about the flow of this application (who is notified, in what order, inside which transaction) live here; rules about the business itself live in the domain.

**Adapters.** One module per technology. An adapter translates in both directions, data and errors, and holds no business decisions. An `if` about business meaning inside an adapter belongs one ring inward. In-memory adapters are real adapters: they satisfy the same ports and pass the same contract tests.

**Entrypoints.** HTTP routes, CLI commands, queue workers, scheduled jobs. Each one parses its input, calls one use case, and formats the result. The composition root lives here.

## Crossing a boundary

At runtime, control flows outward: the use case calls the database. In the source, the import points inward: the adapter conforms to a port that the use case owns. That opposition is the inversion.

- **Data going in.** The entrypoint validates raw input and converts it to domain types before calling the use case. Wire-format schemas (pydantic models, serializers) stay in the entrypoint.
- **Data coming out.** The use case returns plain data shaped for its caller: a frozen dataclass or domain value objects. The entrypoint converts it to JSON, HTML, or exit codes.
- **Errors.** Adapters catch technology exceptions and raise domain ones: `raise NotificationFailed(...) from exc`. Entrypoints map domain exceptions to status codes or exit codes. An `sqlite3.Error` or `httpx.HTTPError` reaching a use case means an adapter is leaking.

## Composition root

The composition root reads configuration, builds adapters, hands them to use cases, and starts the program. It is the only module that mentions both a use case and a concrete adapter.

```python
# billing/entrypoints/main.py
def main() -> None:
    connection = sqlite3.connect(os.environ["BILLING_DB"])
    invoices = SqliteInvoices(connection)
    notifier = SmtpNotifier(os.environ["SMTP_HOST"], sender="billing@example.com")
    sent = send_reminders(invoices, notifier, today=date.today())
    print(f"{sent} reminders sent")
```

- Environment variables, config files, and the system clock are read here and passed inward as values.
- Constructor injection written by hand is enough for most projects. A dependency-injection container is itself a detail: add one when the wiring has become hard to read, and keep it in this ring.
- Framework injection (FastAPI's `Depends`, Django settings) is used in entrypoints only.
- Each executable (API server, worker, CLI) has its own `main`; they share a `bootstrap()` function that builds the adapters.

## Frameworks and databases are details

- **Web frameworks (FastAPI, Flask).** A route function is an adapter: parse, call the use case, render. Request and response schemas describe the wire format and are separate classes from domain entities.
- **ORMs (SQLAlchemy, Django ORM).** ORM models describe the storage format. The repository adapter maps rows to entities and back; sessions and querysets stay inside it.
- **Django.** The framework owns models, views, and settings, so a full split is expensive. Put policy in plain modules (`billing/pricing.py`) that take and return plain data, and call them from views and tasks. Treat the ORM as a partial boundary: the application ring may accept models, while business rules stay free of queries.
- **Task queues and schedulers.** A Celery task or cron job is an entrypoint: unpack the message, call the use case.
- **Hard-to-test edges.** Where something resists testing (a template, a SQL query, a GPU job submission), keep that piece as thin as possible and move every decision into policy that can be tested without it.

## Project kinds

| Project | Policy | Details | Composition root |
|---|---|---|---|
| Web service | Entities and use cases | Web framework, ORM, external APIs, message broker | App factory or `main` |
| CLI tool | The operations the tool performs | Argument parser, filesystem, terminal output | The `main()` behind the console script |
| Data or ML pipeline | Transformations, feature logic, metrics, as pure functions | Readers and writers, the Spark session, model registry, experiment tracker | The pipeline script or DAG definition |
| Library | The public functions and types | Optional integrations, as extras behind ports | The user's code |

In numeric code, arrays, data frames, and tensors are the domain's own vocabulary. Use them directly in policy; put the I/O that produces and consumes them behind ports.

## Components: grouping modules into packages

A component is a package that could be released and depended on by itself: `billing/`, `catalog/`, `shipping/`. Each has its own rings and exposes a public surface in `__init__.py`. Components call each other through that surface or through a port.

What belongs in one component:

- **Common closure.** Modules that change for the same reason at the same time live together. This is single responsibility for packages, and it keeps a requirement change inside one component.
- **Common reuse.** Modules that are not used together stay apart, so a client does not inherit dependencies it never calls. This is interface segregation for packages.
- **Release equivalence.** Whatever a client depends on as a unit is versioned and released as a unit.

Common closure pulls components larger; common reuse pulls them smaller. Early in a project favour closure. Split when a second client appears that needs only part of a component.

How components depend on each other:

- **Acyclic dependencies.** The package import graph has no cycles. Python often reports a cycle as an `ImportError` on a partially initialized module. Break it by inverting one edge with a port, or by extracting what both sides need into a third package. Moving the import inside a function hides the cycle and leaves it in place.
- **Stable dependencies.** Depend in the direction of stability. A package many others import is expensive to change, so it should be one that rarely needs to. Volatile packages (UI, reports, integrations) sit at the top of the graph, imported by nothing.
- **Stable abstractions.** The most imported packages consist mostly of ports and plain data, which is what makes them safe to depend on. A heavily imported package full of concrete, changing code is the costliest spot in a codebase; ports are the way out.

## Enforcing the rule

`import-linter` checks the dependency rule from `pyproject.toml`. Layers are listed from outermost to innermost, and each may import only the ones below it. Imports under `TYPE_CHECKING` count.

```toml
[tool.importlinter]
root_packages = ["billing", "catalog"]

[[tool.importlinter.contracts]]
name = "Imports point from detail toward policy"
type = "layers"
layers = [
    "billing.entrypoints",
    "billing.adapters",
    "billing.application",
    "billing.domain",
]

[[tool.importlinter.contracts]]
name = "Components stay independent"
type = "independence"
modules = ["billing", "catalog"]
```

Run `lint-imports` in CI beside the type checker. A broken contract names the offending import and its line.

## Tests

- **Unit.** Domain and use cases, run against in-memory adapters. Fast, deterministic, no patching. Most tests live here.
- **Contract.** One suite per port, parametrized over every adapter including the in-memory one. This is what makes a fake trustworthy, and it is Liskov substitution made executable (see `solid.md`).
- **End to end.** A few paths through a real entrypoint with real adapters, to prove the wiring.

Tests are the outermost ring: they import everything and nothing imports them. Write them against public surfaces and ports, so that reshaping internals leaves them green.

## Partial boundaries

A full boundary is a port, an adapter in its own ring, wiring, and contract tests. When that is not yet paid for, use a cheaper form and note it as deferred:

- **Seam only.** The collaborator arrives as a parameter with its concrete type. A Protocol can be lifted out later.
- **One-sided port.** A Protocol with a single adapter in the same package: the inversion exists, the separate ring does not.
- **Facade.** Plain functions in front of a subsystem, with no inversion.

Upgrade to a full boundary when the detail turns volatile, a test needs a substitute, or a second implementation arrives.
