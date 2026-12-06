# SOLID in Python: before and after

One worked example per principle, all in one billing domain, for when a SOLID test in `SKILL.md` fails and the repair is not obvious. Each section gives the statement, a violation, the repair, and when to leave the code alone.

- [Single responsibility](#single-responsibility)
- [Open-closed](#open-closed)
- [Liskov substitution](#liskov-substitution)
- [Interface segregation](#interface-segregation)
- [Dependency inversion](#dependency-inversion)
- [How the five fit together](#how-the-five-fit-together)

## Single responsibility

**A module answers to one actor**: one role, or one upstream system, that would ask for it to change. "One reason to change" means one source of change requests. The number of methods is irrelevant.

Violation: three actors share one class, so a schema change can break the invoice layout, and a layout change redeploys the tax rules.

```python
class Invoice:
    def total(self) -> Decimal: ...                        # finance sets tax and rounding
    def to_html(self) -> str: ...                          # marketing sets the layout
    def save(self, conn: sqlite3.Connection) -> None: ...  # platform sets the schema
```

Repair: one module per actor. The rule stays in the domain; layout and storage become details.

```python
# billing/domain/invoice.py
@dataclass(frozen=True, slots=True)
class Invoice:
    id: InvoiceId
    customer_email: str
    due: date
    lines: tuple[Line, ...]
    paid: bool = False

    def total(self) -> Decimal:
        return sum((line.amount for line in self.lines), start=Decimal("0"))

    def is_overdue(self, today: date) -> bool:
        return not self.paid and self.due < today


# billing/adapters/html_invoice.py
def render_invoice(invoice: Invoice) -> str: ...


# billing/adapters/sqlite_invoices.py
class SqliteInvoices:
    def add(self, invoice: Invoice) -> None: ...
```

Leave it alone when the module serves one actor, however many methods it has. Splitting further scatters a single change over several files: code that changes together belongs together. The mirror case also holds: two functions that look alike but serve different actors are separate responsibilities, and merging them couples those actors.

## Open-closed

**Adding a variant means adding code, while code that already works stays untouched.**

Violation: every new customer kind edits this function, and the same branching reappears in `payment_days()` and `reminder_text()`.

```python
def late_fee(invoice: Invoice, customer_kind: str) -> Decimal:
    if customer_kind == "standard":
        return invoice.total() * Decimal("0.05")
    if customer_kind == "nonprofit":
        return Decimal("0")
    raise ValueError(customer_kind)
```

Repair: the operations that vary together move behind one interface. A new kind is a new class plus one line of registration.

```python
class CustomerTerms(Protocol):
    def late_fee(self, invoice: Invoice) -> Decimal: ...
    def payment_days(self) -> int: ...


class StandardTerms:
    def late_fee(self, invoice: Invoice) -> Decimal:
        return invoice.total() * Decimal("0.05")

    def payment_days(self) -> int:
        return 30


class NonprofitTerms:
    def late_fee(self, invoice: Invoice) -> Decimal:
        return Decimal("0")

    def payment_days(self) -> int:
        return 60


def amount_due(invoice: Invoice, terms: CustomerTerms) -> Decimal:
    return invoice.total() + terms.late_fee(invoice)


# composition root
TERMS: dict[str, CustomerTerms] = {"standard": StandardTerms(), "nonprofit": NonprofitTerms()}
```

When a single operation varies, a function is enough:

```python
LateFeeRule = Callable[[Invoice], Decimal]


def amount_due(invoice: Invoice, late_fee: LateFeeRule) -> Decimal:
    return invoice.total() + late_fee(invoice)
```

Leave it alone when the branching lives in one place over a closed set, such as one `match` over an `Enum`. Add the interface when the same branching appears a second time or a second variant is actually requested; guessing the axis of change early builds an abstraction around the wrong thing.

## Liskov substitution

**Every implementation of an interface keeps all of its promises, so a caller never needs to know which one it holds.**

Violation: the fake and the real adapter disagree about a missing invoice. Tests pass against the fake; production raises.

```python
class InvoiceRepository(Protocol):
    def get(self, invoice_id: InvoiceId) -> Invoice:
        """Return the invoice. Raises InvoiceNotFound when the id is unknown."""
        ...


class SqliteInvoices:
    def get(self, invoice_id: InvoiceId) -> Invoice:
        row = self._select(invoice_id)
        if row is None:
            raise InvoiceNotFound(invoice_id)
        return _to_invoice(row)


class InMemoryInvoices:
    def get(self, invoice_id: InvoiceId) -> Invoice | None:
        return self._items.get(invoice_id)    # breaks the port's promise
```

Repair, in two parts. Annotations let the type checker catch the part of the contract that types can express: passing this `InMemoryInvoices` where an `InvoiceRepository` is expected is reported as incompatible. Behaviour that types cannot express (which exception, what ordering, idempotence) is pinned by one contract test suite run against every implementation:

```python
# tests/contract/test_invoice_repository.py
def sqlite_invoices() -> InvoiceRepository:
    return SqliteInvoices(sqlite3.connect(":memory:"))


@pytest.fixture(params=[InMemoryInvoices, sqlite_invoices])
def repository(request: pytest.FixtureRequest) -> InvoiceRepository:
    make: Callable[[], InvoiceRepository] = request.param
    return make()


def test_get_returns_what_was_added(repository: InvoiceRepository) -> None:
    invoice = Invoice(InvoiceId("a1"), "a@example.com", date(2026, 1, 1), (Line("work", Decimal("10.50")),))
    repository.add(invoice)
    assert repository.get(InvoiceId("a1")) == invoice


def test_unknown_id_raises_invoice_not_found(repository: InvoiceRepository) -> None:
    with pytest.raises(InvoiceNotFound):
        repository.get(InvoiceId("missing"))
```

Other Python forms of the same violation:

- A subclass method that raises `NotImplementedError`: the interface is too wide for this implementer (see interface segregation).
- An override that accepts fewer argument types, or returns something wider, than the base.
- `isinstance` checks in the caller to treat one implementation specially.
- Inheritance by real-world taxonomy. A square is a rectangle in geometry, yet a `Square` that inherits a `Rectangle` with independent `width` and `height` breaks every caller that sets one side. Make them siblings under a shared `Shape` interface.

Inherit only from classes designed for it (ABCs, Protocols). To reuse a concrete class, hold an instance and delegate.

## Interface segregation

**A client depends only on what it calls.**

Violation: `send_reminders` needs one query, yet it depends on six methods. Its test fake stubs all six, and a change to `export_csv` touches every implementer and every fake.

```python
class InvoiceStore(Protocol):
    def add(self, invoice: Invoice) -> None: ...
    def get(self, invoice_id: InvoiceId) -> Invoice: ...
    def delete(self, invoice_id: InvoiceId) -> None: ...
    def overdue(self, today: date) -> Sequence[Invoice]: ...
    def export_csv(self, path: Path) -> None: ...
    def vacuum(self) -> None: ...


def send_reminders(store: InvoiceStore, notifier: Notifier, today: date) -> int: ...
```

Repair: a role interface per client, named for what the client needs.

```python
class OverdueInvoices(Protocol):
    def overdue(self, today: date) -> Sequence[Invoice]:
        """Return unpaid invoices due before `today`, oldest due date first."""
        ...


def send_reminders(invoices: OverdueInvoices, notifier: Notifier, today: date) -> int: ...
```

Structural typing makes this free: one `SqliteInvoices` class satisfies `OverdueInvoices`, `InvoiceRepository`, and any other role it has the methods for, with no inheritance and no registration. With ABCs the same split works through several small base classes that an implementation inherits as needed.

The principle also applies to imports. A module that imports `billing.reports` for one date helper now loads, and depends on, everything `reports` imports. Move the helper to a module with lighter dependencies.

Leave it alone when every client uses the whole interface.

## Dependency inversion

**Policy names abstractions; details name policy.** At runtime the use case still calls the database. In the source, the adapter depends on the use case's port, and the use case knows nothing of the adapter.

Violation: the business rule (who gets reminded, and with what) cannot run without a database file, an SMTP server, and today's real date. Changing the mail provider edits the rule's module.

```python
# billing/reminders.py
import smtplib
import sqlite3
from datetime import date


def send_reminders() -> None:
    connection = sqlite3.connect("/var/lib/billing/billing.db")
    rows = connection.execute(
        "SELECT id, email FROM invoices WHERE paid = 0 AND due < ?",
        (date.today().isoformat(),),
    )
    with smtplib.SMTP("smtp.internal") as smtp:
        for invoice_id, email in rows:
            smtp.sendmail("billing@example.com", email, f"Subject: Invoice {invoice_id} is overdue")
```

Repair: policy declares what it needs, adapters provide it, and the composition root connects them.

```python
# billing/application/ports.py                                   (policy)
class OverdueInvoices(Protocol):
    def overdue(self, today: date) -> Sequence[Invoice]:
        """Return unpaid invoices due before `today`, oldest due date first."""
        ...


class Notifier(Protocol):
    def notify(self, to: str, subject: str, body: str) -> None:
        """Deliver one message. Raises NotificationFailed when it cannot."""
        ...


# billing/application/send_reminders.py                          (policy)
def send_reminders(invoices: OverdueInvoices, notifier: Notifier, today: date) -> int:
    """Remind every customer with an overdue invoice. Returns the number sent."""
    overdue = invoices.overdue(today)
    for invoice in overdue:
        notifier.notify(
            to=invoice.customer_email,
            subject="Invoice overdue",
            body=f"Invoice {invoice.id} for {invoice.total()} was due on {invoice.due}.",
        )
    return len(overdue)


# billing/adapters/smtp_notifier.py                              (detail)
class SmtpNotifier:
    def __init__(self, host: str, sender: str) -> None:
        self._host = host
        self._sender = sender

    def notify(self, to: str, subject: str, body: str) -> None:
        message = EmailMessage()
        message["From"], message["To"], message["Subject"] = self._sender, to, subject
        message.set_content(body)
        try:
            with smtplib.SMTP(self._host) as smtp:
                smtp.send_message(message)
        except (smtplib.SMTPException, OSError) as exc:
            raise NotificationFailed(f"could not notify {to}") from exc


# billing/entrypoints/main.py                                    (composition root)
def main() -> None:
    connection = sqlite3.connect(os.environ["BILLING_DB"])
    invoices = SqliteInvoices(connection)
    notifier = SmtpNotifier(os.environ["SMTP_HOST"], sender="billing@example.com")
    sent = send_reminders(invoices, notifier, today=date.today())
    print(f"{sent} reminders sent")
```

The policy test now needs no patching and no infrastructure:

```python
def test_reminds_each_customer_with_an_overdue_invoice() -> None:
    invoices = InMemoryInvoices([
        invoice("late", due=date(2026, 1, 1)),
        invoice("paid", due=date(2026, 1, 1), paid=True),
        invoice("not-yet", due=date(2026, 3, 1)),
    ])
    notifier = RecordingNotifier()

    sent = send_reminders(invoices, notifier, today=date(2026, 2, 1))

    assert sent == 1
    assert notifier.sent == ["late@example.com"]
```

Three things to notice. The clock is a detail too: `today` arrives as an argument, and only the composition root calls `date.today()`. The exception the port promises, `NotificationFailed`, is defined on the policy side, and the adapter translates into it. Dependencies arrive as parameters (for a function) or through `__init__` (for a class); a global registry or a module-level singleton that policy reaches for is the same coupling with an extra hop.

Leave it alone when the concrete thing is stable: `decimal`, `dataclasses`, `pathlib.PurePath`, your own value objects, numpy in numeric code. Inversion is for what is volatile or non-deterministic.

## How the five fit together

Single responsibility decides what belongs in a module. Interface segregation and Liskov substitution shape its interface: small enough that every client uses all of it, strict enough that every implementation honours all of it. Dependency inversion decides where that interface lives and which way the imports point. Open-closed is the result: new behaviour arrives as a new module wired in at the composition root.
