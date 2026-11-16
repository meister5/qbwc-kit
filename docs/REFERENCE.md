# Reference

## Things that caught me out

**Status codes ride on successful envelopes.** A request QuickBooks refused (status 3100,
"not available in this edition") comes back as a perfectly well-formed response document with
no records in it. If you parse for rows and ignore the status, an unsupported request is
indistinguishable from an empty table, and a cache built on top of it degrades into empty
results without anything logging an error. Every `Response` here carries its status, `ok`
distinguishes "nothing found" (status 1, genuinely fine) from "never ran", and
`raise_for_status()` is one call away.

**Element order is part of the schema.** qbXML is a sequence, not a bag. `MaxReturned` before
the filters, `EditSequence` before the fields being changed. The builders emit the right order,
so you pass a dict and do not have to track it.

**Writes use optimistic concurrency.** Every `Mod` request must carry the `EditSequence` from
the last read, and a stale one is rejected rather than silently clobbering another user's
edit. `qbxml.mod()` requires it as a keyword argument for that reason.

**Iterators only exist on some entities.** Asking for one on an entity that doesn't support it
is an opaque parse error from QuickBooks, so I raise at build time instead.

**Returning 100 ends the session.** `receiveResponseXML` returns percent complete, and a
progress calculation that rounds up too early silently truncates the sync. `Session.progress()`
caps at 99 until the work is genuinely done. `100` is reserved for a session that ran out of
tasks with nothing retired; a task that raises is retired and the session continues with the
next task, with the error available from `getLastError`; a session that ended through a
retirement reports `99`, never `100`.

**A failing task retires itself and the session continues.** One broken job must not cancel
the queue behind it; `-1` from `receiveResponseXML` is reserved for QuickBooks itself failing.

**An unknown ticket is normal.** Restart the server mid-update and the next callback arrives
with a ticket that no longer exists. Faulting makes the Web Connector retry forever, so I tell it
the session is over instead.

## Deployment notes

- QBWC will not accept an endpoint on plain HTTP unless it is `localhost`. Use TLS.
- `soap:address` in the WSDL has to be the URL the connector actually posts to. Behind a
  reverse proxy, that is the public URL, not `http://localhost:8000`.
- `OwnerID` and `FileID` in the `.qwc` file identify your integration to QuickBooks.
  Generate them once and keep them; changing them forces every user to re-authorise.
- The connector authenticates with a password stored in Windows' credential store. Treat the
  `authenticate` callback as a real auth boundary. `StaticAuthenticator` compares with
  `secrets.compare_digest`, and anything you write should too.

