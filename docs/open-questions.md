# Open questions

To settle before 1.0-RC1, unless marked otherwise.

| # | Question | Draft position |
| :--- | :--- | :--- |
| 1 | OpenProposal 1.0 leaves agent authentication and message signing to an "OpenProposal Trust Layer" (§ 4.1.5, § 9.4). Does Buyer Passport become that part of it, or sit beside it? | Buyer Passport defines how a buyer is identified. Who may assent to a deal stays outside it |
| 2 | Which registry address issues proofs? | Examples use `registry.example`. The real address is fixed at RC1 |
| 3 | How is a sub-brand identified, so that a seller matches it reliably? | By name, with a domain where the brand has one (§ 4.3). Full brand trees come later |
| 4 | `EdDSA` or `Ed25519` as the JWS `alg`? RFC 9864 deprecates `EdDSA`, but library support for the new name is uneven | `EdDSA` |
| 5 | Who at IAB Tech Lab handles a dispute between a buyer and a client, and how? | Open. Nobody has to find contacts at clients any more (§ 8.2) |
| 6 | What legal wording does a client agree to when it confirms? | Open |
| 7 | Can a company that is not an IAB Tech Lab member hold a passport or confirm a buyer? | Yes |
| 8 | How does a marketplace pass on who holds a seat? | After RC1. RC1 covers direct connections (§ 1.2) |
| 9 | Should an agent's request also be able to use OAuth? | After RC1. People signing in through an assistant are covered (§ 6) |
| 10 | Should the passport say whether an agency buys as agent or as principal? | After RC1 |
| 11 | During an agency handover, what may the old agency still see? | After RC1 |
| 12 | Does the group that maintains ads.cert agree to the `_passport._adscert` record and its `adcrtp` value (§ 8.6)? | Proposed. Optional for buyers either way |
| 13 | Should an ads.cert authority delegation record be enough on its own to show that two domains are one company (§ 8.3)? | No. It is evidence the registry weighs |
| 14 | Should a client have to prove its domain, not only confirm by email? | Not in RC1. May be added later. Sellers can already treat the two differently (§ 3) |
| 15 | Should a buyer be able to set a spending limit for each agent? | After RC1 |
| 16 | Should an agent that already publishes a Web Bot Auth key be able to use the same key here? | After RC1. Both use Ed25519 |
| 17 | Is 30 days the right length for a sign-in, and 24 hours for approving a deal? | Proposed |
| 18 | What if a client's people use a different email domain from the one the client is known by? | The client proves both domains (§ 8.2, by domain), or the buyer names the client by its email domain |
