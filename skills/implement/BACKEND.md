# Backend and application behavior

Use this guide for business and data behavior, whether it runs on a server, in a worker, or locally in an app. Apply the sections relevant to the change using the repository's existing architecture.

## Locate ownership

- Keep business decisions, invariants, and calculations in the existing domain or business logic layer. Keep application flows focused on coordinating those rules, persistence, and external effects.
- Keep workflow sequencing explicit in the owning use case. Do not pass use-case methods or business operations as callbacks into modules or other use cases. Expose operations through module APIs and let the workflow coordinate them.
- Keep transport handling and storage details at their existing boundaries. Reuse the project's service, repository, port, or adapter patterns where present; introduce abstractions only when the change needs them.
- Route state changes through the established application entry point. UI triggers, API handlers, and background jobs should call the same business behavior when they perform the same operation.
- When adding a command or use case, follow nearby request, result, error, and dependency conventions. Register it where callers obtain application services and update affected service contracts, factories, and mocks.

## Preserve contracts and access rules

- Validate request shape at the entry boundary and enforce business invariants where the state change is decided. Preserve distinctions between missing input, invalid input, missing resources, conflicts, and dependency failures according to the existing error contract.
- For authenticated operations, resolve the actor and enforce resource and tenant access before returning protected data or changing state. Follow the existing identity and authorization model.
- Keep API, event, and stored-data contracts compatible with their consumers. Include serialization, defaults, dates, timezones, and monetary units when those are affected; follow the project's compatibility process for intentional changes.
- Shape read results at the existing query or service boundary so consumers receive the data they need without duplicating business decisions. Follow current query patterns rather than requiring a particular read/write architecture.

## Make state changes consistent

- Identify which changes must succeed or fail together. Use the existing transaction or unit-of-work mechanism for those changes, with domain outcomes and persisted state kept consistent.
- When a change adds or alters an invariant under concurrent writes, enforce it using the storage and concurrency mechanisms already supported by the app. An earlier read alone may not protect the later write.
- When changing stored data, account for existing records, migration and backfill behavior, defaults, and supported application versions. Follow the repository's migration process rather than relying on a fresh database.
- For operations that can be retried, define how duplicate requests or deliveries affect state. Reuse existing idempotency or deduplication mechanisms where the operation needs them.

## Handle asynchronous and external effects

- For affected jobs or integrations, distinguish committed application state from pending, completed, or failed external effects. Coordinate database changes and external delivery using the project's established mechanism.
- Reuse existing timeout, retry, and failure-reporting behavior. Retry only when the operation can tolerate repetition, and keep terminal failures observable through the existing operational tools.

## Verify the changed behavior

- Exercise the application entry point and assert returned outcomes, persisted state, and intended effects. Use scenarios that describe the business rule and helpers that keep setup readable.
- Cover the risks introduced by the change: for example, an unauthorized write, a rejected transition leaving state unchanged, an atomic operation failing partway through, or duplicate delivery producing one effect.
- Use integration checks where correctness depends on real storage behavior, constraints, serialization, or migrations. Isolated mocks cannot establish those guarantees; use the repository's isolated integration environment where needed.
