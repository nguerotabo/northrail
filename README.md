# Northrail

A small money ledger for two pretend banks, written in Kotlin with Spring Boot and PostgreSQL.

**Status: work in progress.** The ledger core works and is covered by tests. There is no API or web page yet.

## What works today

- **Every transfer is two entries**, one out and one in, saved together or not at all.
- **Entries can't be changed.** A database trigger rejects edits and deletes, so history stays intact.
- **Settlement.** A job groups a day's transfers, works out what each bank owes, and writes a settlement file.
- **Reconciliation.** A job compares what each bank recorded and flags three kinds of mismatch: missing, wrong amount, and unmatched.
- **Personal data is kept apart.** Names live in a separate schema that the ledger's database user can't read.
- **Library check.** CI fails if a dependency has a known vulnerability.

## Not built yet

- Sending a transfer to the other bank. The outbox worker only marks it as done.
- An API and a web page.
- A CI check that flags code changes that could affect money.

The full design and status are in [plan.md](plan.md).
