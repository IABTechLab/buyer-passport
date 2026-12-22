# Open questions

To settle before 1.0-RC1, unless marked otherwise.

| # | Question | Draft position |
| :--- | :--- | :--- |
| 1 | OpenProposal 1.0 leaves agent authentication and message signing to an "OpenProposal Trust Layer" (§ 4.1.5, § 9.4). Does Buyer Passport become that part of it, or sit beside it? | Buyer Passport defines how a buyer is identified. Who may assent to a deal stays outside it |
| 2 | Which registry address issues proofs? | Examples use `registry.example`. The real address is fixed at RC1 |
| 3 | How is a sub-brand identified, so that a seller matches it reliably? | By name, with a domain where the brand has one (§ 4.3). Full brand trees come later |
| 4 | `EdDSA` or `Ed25519` as the JWS `alg`? RFC 9864 deprecates `EdDSA`, but library support for the new name is uneven | `EdDSA` |
| 5 | How are the client checks in § 7.2 run, and disputes handled, in practice? | Open |
| 6 | What legal wording does a client agree to when it confirms? | Open |
| 7 | Can a company that is not an IAB Tech Lab member hold a passport or confirm a buyer? | Yes |
| 8 | How does a marketplace pass on who holds a seat? | After RC1. RC1 covers direct connections (§ 1.2) |
| 9 | Should a request also be able to use OAuth? | After RC1. The same key could be used to get a token |
| 10 | Should the passport say whether an agency buys as agent or as principal? | After RC1 |
| 11 | During an agency handover, what may the old agency still see? | After RC1 |
| 12 | Does the group that maintains ads.cert agree to the `_passport._adscert` record and its `adcrtp` value (§ 7.4)? | Proposed. Optional for buyers either way |
| 13 | Should an ads.cert authority delegation record be enough on its own to show that two domains are one company (§ 7.3)? | No. It is evidence the registry weighs |
