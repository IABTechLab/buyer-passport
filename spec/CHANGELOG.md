# Changelog

## [Unreleased] — towards 1.0-RC1

- First working draft.
- Built on existing IAB Tech Lab standards: companies are identified by ads.cert Call Sign (§ 1.5), seats are checked against buyers.json (§ 4.4) and can be matched to DemandChain (§ 5.5), agents check sellers with ads.txt and sellers.json (§ 5.4), and keys can be published under a Call Sign (§ 8.6). § 1.4 lists what is reused and what is new.
- A client confirms by email at its own domain, or by proving its domain and naming who can confirm (§ 8.2). The registry no longer looks for contacts at the client, and the second contact and the 5-day wait are gone. A proof says which way was used, in `confirmed_by`.
- A person can sign in at a seller with a code sent to their work email, and approve a deal on the seller's page (§ 6). The seller gets a sign-in proof from the registry (§§ 4.5, 9.2), and has to be registered (§ 8.5).
- Domain checks are repeated every 30 days (§ 8.3). A buyer can add email domains and name its approvers (§ 8.4).
- Buyers can find stores in the registry. A store is listed only if the seller asks, and only after the registry has checked it (§ 8.5).
- Each seller chooses what each level of proof shows (§ 3).
- A seller checks for cancelled proofs again just before it books a deal (§ 7.3).
