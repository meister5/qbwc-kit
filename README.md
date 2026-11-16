# qbwc-kit

[![CI](https://github.com/meister5/qbwc-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/meister5/qbwc-kit/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/qbwc-kit?style=flat-square)](https://pypi.org/project/qbwc-kit/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Talk to QuickBooks Desktop over the Web Connector: SOAP callbacks, qbXML builders and parsers, and test doubles.

## Features

- The eight Web Connector SOAP callbacks, served through a framework-agnostic `dispatch(soap_body) -> soap_body`
- Sync jobs written as generators: each `yield` waits for the next QuickBooks response, so pagination stays in a plain loop
- qbXML builders (`query`, `add`, `mod`) that emit elements in the order QuickBooks requires
- Status-aware response parsing, with `raise_for_status()` for refused requests
- Ticket-based sessions with a TTL, and progress reporting that never ends a session early
- WSDL and `.qwc` file generation
- Optional FastAPI adapter; the core uses only the standard library
- `FakeWebConnector` and `FakeQuickBooks` for testing without Windows or QuickBooks

## Install

```bash
pip install qbwc-kit                # core, standard library only
pip install 'qbwc-kit[server]'      # adds the FastAPI adapter
```

## Usage

```python
from qbwc_kit import QBWCService, StaticAuthenticator, qbxml
from qbwc_kit.qbxml import QBXMLRequest
from qbwc_kit.server import create_app


class SyncCustomers:
    name = "customers"

    def run(self, ctx):
        request = qbxml.query("Customer", max_returned=100, iterator="Start")
        while True:
            result = yield QBXMLRequest([request])
            page = result.first().raise_for_status()
            save(page.records)
            if not page.has_more:
                return
            request.iterator = "Continue"
            request.iterator_id = page.iterator_id


service = QBWCService(
    authenticator=StaticAuthenticator("qbwc", "s3cret", [SyncCustomers()])
)
app = create_app(service, endpoint_url="https://books.example.com/qbwc")
```

Test it without QuickBooks:

```python
from qbwc_kit.testing import FakeQuickBooks, FakeWebConnector, service_transport

connector = FakeWebConnector(transport=service_transport(service),
                             username="qbwc", password="s3cret")
quickbooks = FakeQuickBooks(entities={"Customer": [{"ListID": "1", "Name": "Acme"}]})

result = connector.run_update(quickbooks)
assert result.progress[-1] == 100
```

[`examples/sync_to_sqlite.py`](examples/sync_to_sqlite.py) is a complete integration that mirrors customers and invoices into SQLite and writes the `.qwc` file. Background on why the Web Connector exists is in [`docs/why-web-connector.md`](docs/why-web-connector.md); protocol gotchas and deployment notes are in [`docs/REFERENCE.md`](docs/REFERENCE.md).

QuickBooks Online, qbposXML and the direct COM `QBFC` interface are out of scope.

## Development

```bash
pip install -e '.[dev]'
pytest -q
ruff check . && ruff format --check .
```

## License

MIT. See [LICENSE](LICENSE).
