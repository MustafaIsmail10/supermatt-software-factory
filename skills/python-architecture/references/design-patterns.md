# Design patterns in Python

The 23 GoF patterns, indexed by the force that calls for them. Patterns are a shared vocabulary for designs that recur; each one costs extra classes and indirection, so each needs a force that is present in the code today.

- [How to use this file](#how-to-use-this-file)
- [Force to pattern](#force-to-pattern)
- [Costs and cautions](#costs-and-cautions)
- [Sketches](#sketches)
- [Patterns and SOLID](#patterns-and-solid)

## How to use this file

1. Name the force: what varies, what is repeated, or what a test cannot replace.
2. Find its row in the table.
3. Start with the Python-first form. Move to the full class form when the variant carries state, when several operations vary together, or when the object must be stored, inspected, or serialized.
4. Read the pattern's caution before committing.
5. Name the pattern in a class name or docstring where the name tells the reader what to expect (`LoggingNotifier` wraps a `Notifier`). Skip the suffix where it adds nothing (`late_fee`, not `LateFeeStrategy`).

## Force to pattern

### Behaviour varies

| Force | Pattern | Python-first form |
|---|---|---|
| An algorithm varies by caller or configuration | Strategy | Pass a function; a Protocol when several operations vary together |
| Behaviour depends on which state the object is in | State | `Enum` plus one `match`; a class per state when each state has its own behaviour and transitions |
| A fixed skeleton with steps that vary | Template Method | An ABC with abstract hook methods; or a function that takes the steps as arguments |
| An action must be queued, logged, or undone | Command | A function or `functools.partial`; a frozen dataclass plus a handler when it must be stored or inspected |
| A request goes to the first handler able to take it | Chain of Responsibility | Iterate a list of handlers; framework middleware |
| Many objects react to one event | Observer | A list of callbacks keyed by event type |
| Many objects talk to each other directly | Mediator | A use case or event bus that coordinates them |

### Structure and wrapping

| Force | Pattern | Python-first form |
|---|---|---|
| A third-party interface does not match the port | Adapter | A class in the adapters ring that holds the third-party object |
| Behaviour is added around a port: logging, caching, metrics | Decorator | A wrapper class satisfying the same port, stacked in the composition root; `@decorator` for plain functions |
| Access is controlled or deferred: lazy loading, remote calls, permissions | Proxy | A wrapper with the same port; `functools.cached_property` for lazy values |
| Two dimensions vary independently | Bridge | The abstraction holds a port for the other dimension |
| A subsystem needs one simple entry point | Facade | The package `__init__.py`, or a few functions over the subsystem |
| Tree-shaped data is handled uniformly | Composite | Recursive frozen dataclasses |
| Huge numbers of equal immutable values | Flyweight | `functools.cache` on the function that builds them; `__slots__` |

### Creation

| Force | Pattern | Python-first form |
|---|---|---|
| Policy must create objects without naming the concrete class | Factory Method | A factory callable passed in; a registry dict; `@classmethod` named constructors |
| Whole families of related objects are swapped together | Abstract Factory | One Protocol with a method per product; or a second composition root |
| Construction has many optional parts | Builder | Keyword arguments with defaults; a named constructor |
| New objects are variations of a configured one | Prototype | `dataclasses.replace`, `copy.deepcopy` |
| Exactly one instance is shared | Singleton | Build it once in the composition root and inject it |

### Data and traversal

| Force | Pattern | Python-first form |
|---|---|---|
| Sequential access without exposing storage | Iterator | A generator function; `__iter__` on the collection |
| New operations over a stable set of node types | Visitor | `match` over a union of dataclasses; `functools.singledispatch` |
| A small language is evaluated | Interpreter | A dataclass syntax tree and a recursive `evaluate` |
| State is saved and restored | Memento | Keep the previous frozen value |

## Costs and cautions

**Creational.** A factory earns its place when creation has logic: a choice driven by configuration, validation, a pooled resource. In Python a class is already a callable, so `SqliteInvoices` or a small function fits anywhere a `Callable[[], InvoiceRepository]` is expected. A Singleton is shared mutable state: it hides a dependency, makes tests depend on order, and needs care across threads; an instance built once and injected gives the same sharing with the dependency visible. A Builder is mostly overhead beside keyword arguments; it pays when construction is staged with validation between stages. With Prototype, decide between a shallow and a deep copy on purpose; frozen dataclasses make shallow copies safe.

**Structural.** Adapter and Bridge look alike: an Adapter is fitted afterwards to code you cannot change, a Bridge is planned before either side exists. Decorator and Proxy share a shape (wrap, same interface) and differ in purpose: a Decorator adds behaviour, a Proxy controls access. Python's `@` syntax applies to every use of a function or class; a wrapper object is chosen per instance at wiring time. Subsystem modules should stay unaware of their Facade, which keeps the imports acyclic. Composite trees need a recursion limit in mind and caching for expensive aggregates. Flyweight is for measured memory pressure only, and shared instances must be immutable.

**Behavioural.** Strategy and State have the same structure: a Strategy is chosen by the client and stays, a State replaces itself as the object lives. State classes remove long conditionals at the price of more classes and transition logic spread among them. Template Method fixes the skeleton through inheritance, which is rigid, and base classes tend to grow; prefer Strategy unless the is-a relationship is stable. Observers should assume nothing about notification order, and events should carry their data so handlers need not query back. A Mediator can grow into a god object; split it by use case. Command objects are needed only once an action must carry data, be stored, or be undone; before that a callback is enough. Mementos cost memory: store changes when snapshots are large. Visitor suits a stable set of node types with changing operations, since a new node type edits every operation; `assert_never` makes the type checker list them. Give a Chain of Responsibility a defined outcome for a request nobody handles. Write iterators as generators. Interpreter is for small grammars; reach for a parser library beyond that.

## Sketches

Strategy as a function:

```python
LateFeeRule = Callable[[Invoice], Decimal]


def five_percent(invoice: Invoice) -> Decimal:
    return invoice.total() * Decimal("0.05")


def no_fee(invoice: Invoice) -> Decimal:
    return Decimal("0")


def amount_due(invoice: Invoice, late_fee: LateFeeRule) -> Decimal:
    return invoice.total() + late_fee(invoice)
```

Decorator around a port. The use case is untouched; the composition root stacks the wrappers: `LoggingNotifier(SmtpNotifier(host, sender), log)`.

```python
class LoggingNotifier:
    def __init__(self, inner: Notifier, log: logging.Logger) -> None:
        self._inner = inner
        self._log = log

    def notify(self, to: str, subject: str, body: str) -> None:
        self._log.info("notifying %s: %s", to, subject)
        self._inner.notify(to, subject, body)
```

Observer as callbacks:

```python
@dataclass(frozen=True, slots=True)
class InvoicePaid:
    invoice_id: InvoiceId


Handler = Callable[[InvoicePaid], None]


class Events:
    def __init__(self) -> None:
        self._handlers: list[Handler] = []

    def subscribe(self, handler: Handler) -> None:
        self._handlers.append(handler)

    def publish(self, event: InvoicePaid) -> None:
        for handler in self._handlers:
            handler(event)
```

Composite, Interpreter, and Visitor as data plus `match`. Each new operation is one more function; `assert_never` turns a forgotten node type into a type error.

```python
@dataclass(frozen=True, slots=True)
class Num:
    value: int


@dataclass(frozen=True, slots=True)
class Add:
    left: "Expr"
    right: "Expr"


@dataclass(frozen=True, slots=True)
class Mul:
    left: "Expr"
    right: "Expr"


Expr = Num | Add | Mul


def evaluate(expr: Expr) -> int:
    match expr:
        case Num(value):
            return value
        case Add(left, right):
            return evaluate(left) + evaluate(right)
        case Mul(left, right):
            return evaluate(left) * evaluate(right)
        case _:
            assert_never(expr)
```

Template Method with an ABC:

```python
class Exporter(ABC):
    def export(self, invoices: Sequence[Invoice]) -> str:
        rows = [self._row(invoice) for invoice in sorted(invoices, key=lambda i: i.due)]
        return self._join(rows)

    @abstractmethod
    def _row(self, invoice: Invoice) -> str: ...

    @abstractmethod
    def _join(self, rows: Sequence[str]) -> str: ...


class CsvExporter(Exporter):
    def _row(self, invoice: Invoice) -> str:
        return f"{invoice.id},{invoice.total()}"

    def _join(self, rows: Sequence[str]) -> str:
        return "\n".join(rows)
```

State as an `Enum` and one `match`:

```python
class Status(Enum):
    DRAFT = "draft"
    SENT = "sent"
    PAID = "paid"


def next_status(status: Status) -> Status:
    match status:
        case Status.DRAFT:
            return Status.SENT
        case Status.SENT:
            return Status.PAID
        case Status.PAID:
            return Status.PAID
        case _:
            assert_never(status)
```

## Patterns and SOLID

| Principle | Patterns that serve it |
|---|---|
| Open-closed | Strategy, State, Template Method, Decorator, Observer, Chain of Responsibility |
| Liskov substitution | Composite, Decorator, and Proxy all rely on the wrapper being substitutable for what it wraps |
| Interface segregation | Facade, and role interfaces in front of a wide class |
| Dependency inversion | Adapter, Bridge, Factory Method, Abstract Factory |
