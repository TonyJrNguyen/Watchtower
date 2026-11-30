# Watchtower stays the provider's product; the client uses it as a service

> Supersedes [ADR 0026](0026-provider-keeps-the-code-client-holds-a-perpetual-licence.md).

ADR 0026 gave the client a perpetual licence to each phase once it was paid, and the source code if maintenance ended. On 2026-11-08 Tony changed the model: Watchtower is his own product, one codebase that every client runs ([ADR 0034](0034-data-is-tenant-ready.md)), upgraded continuously through CI/CD ([ADR 0035](0035-releases-ship-outside-opening-hours.md)), with an implementation fee for each phase and a monthly fee for the service. A copy licensed to each client for ever does not fit that model. Tony decided the terms below on 2026-11-16. The contract clause still needs a lawyer's review.

- **Ownership.** The provider owns the code, the design, the documentation and every enhancement, whoever asked for it and paid for its development.
- **Use.** The client may use the system for its own shop while the service agreement runs, with no limit on users, staff accounts or devices. The agreement runs for a minimum of 12 months, then renews each year. The client may not resell the system or provide it to another business.
- **Leaving.** When the client ends the service, use stops at the end of the term. The client then has 30 days of read-only access and receives a full export of its data.
- **If the provider stops the service.** Only if the provider stops providing the service altogether does the client receive a copy of the source code, with a perpetual right to use it, and to have it modified and maintained, for its own shop. This is a right of use, not ownership, and it carries no right to resell.
- **Enhancements.** A feature built at one client's request belongs to the product, may be switched on for other clients, and is paid for by the client who asked for it. It is built only when other shops could use it too ([ADR 0034](0034-data-is-tenant-ready.md)).

## Considered options

- **Keep ADR 0026:** a perpetual licence to each paid phase, kept after the maintenance contract ends. Rejected: it does not fit a product sold as a service, since the client could stop the service and keep running a copy that no longer gets upgrades.
- **Also hand over the code when maintenance fails,** ADR 0026's second trigger (a failure not remedied within 30 days of written notice). Not kept: Tony's decision names only a full stop of the service. To be raised in the lawyer's review.

## Consequences

- Section 9 of the proposal (`docs/client/04-solution-proposal-and-cost.md` and its Vietnamese copy) is rewritten to these terms and stays a draft until the lawyer's review. The fees in sections 6 and 7 wait until the monthly fee is set.
- The client's data stays the client's whatever happens to the service: stored in Vietnam ([ADR 0027](0027-hosted-in-vietnam.md)), kept apart from other shops' data (NFR-12) and exportable at any time.
- What a handover contains is unchanged from ADR 0026: the source code at its latest version in use, the instructions to build and deploy it, and the database structure and data-migration scripts.
- [ADR 0025](0025-third-party-code-is-permissively-licensed.md) still applies: the code is closed, so copyleft code can't be part of it.
