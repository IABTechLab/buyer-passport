# Buyer Passport

**AAMP 3.0**

**Version 1.0** · *Working draft towards 1.0-RC1*

> **Status:** Not released and not yet reviewed by a working group. Any part of
> it may change. Points still to settle are in
> [docs/open-questions.md](../docs/open-questions.md).

**License.** Buyer Passport Specification by IAB Tech Lab is licensed under a
Creative Commons Attribution 3.0 License. To view a copy of this license, visit
[creativecommons.org/licenses/by/3.0/](https://creativecommons.org/licenses/by/3.0/).
See [LICENSE](../LICENSE).

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT, RECOMMENDED, MAY and
OPTIONAL in this document are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

---

## 1. Purpose and scope

Buyer Passport lets a seller check who is asking for its prices:

1. which company it is,
2. which client that company may buy for today, and who says so, and
3. that the person or agent asking belongs to that company.

All three rest on domains. A company is the domain it controls.

It states facts. What a buyer is shown is always the seller's decision.

### 1.1 Roles

| Role | Meaning |
| :--- | :--- |
| Buyer | The company that sends the request: an agency, or a brand buying for itself |
| Agent | Software acting for the buyer. Each agent has its own key |
| Person | Someone who works for the buyer and signs in at a seller, often through an AI assistant |
| Approver | A person the buyer has named as able to approve deals |
| Client | The advertiser the buyer acts for |
| Seller | The company that receives the request |
| Registry | The IAB Tech Lab Agent Registry. It checks companies, records client links and issues proofs |

### 1.2 What 1.0-RC1 covers

RC1 covers a buyer connecting directly to a seller, in one of two ways:

- **An agent** signs every request with its own key (§ 5).
- **A person** signs in at the seller with a code sent to their work email (§ 6).

A buyer reached through a marketplace seat, agency handovers, principal buying
and full brand trees are left for later versions.

### 1.3 What Buyer Passport does not do

- It does not set or reveal rates.
- It does not say whether a buyer is creditworthy or has a contract with the seller.
- It does not agree a deal. A signed request is never, by itself, assent to terms.
- It does not replace buyers.json, sellers.json, ads.txt or the OpenRTB SupplyChain object.

### 1.4 What it builds on

Buyer Passport adds to IAB Tech Lab standards. It reuses them wherever they
already answer a question, and does not redefine them.

| Standard | What Buyer Passport takes from it |
| :--- | :--- |
| [ads.cert Call Signs](https://iabtechlab.com/ads-cert/) | How a company is identified: by its Call Sign domain (§ 1.5). Where it can publish its agents' keys (§ 8.6). How it shows that another domain belongs to it (§ 8.3) |
| [ads.cert Authenticated Connections](https://iabtechlab.com/ads-cert/) | The principle that every request is signed over its address and body, for one receiver |
| [buyers.json 1.0](https://iabtechlab.com/buyers-json/) | The check that a seat belongs to the buyer (§ 4.4) |
| [DemandChain Object 1.0](https://iabtechlab.com/buyers-json/) | How a seat in a proof is matched to a bid once a deal is running (§ 5.5) |
| [sellers.json and ads.txt](https://iabtechlab.com/sellers-json/) | How a buyer checks the seller before showing it a proof (§ 5.4) |
| [OpenProposal 1.0](https://github.com/IABTechLab/OpenProposal) | How companies, seats, channels and periods are written, and what the buyer and client are matched against (§ 5.3) |
| IAB Tech Lab Agent Registry | The record of companies and agents, and the issuer of proofs |

*Non-normative.* ads.txt, sellers.json and the SupplyChain object show who may
sell. buyers.json and the DemandChain object show who is paying. Both buy-side
specifications name the spoofing of agency identity as a further problem outside
their scope, and suggest cryptographic techniques for it. Buyer Passport takes up
that problem.

Four things are new, because no existing standard covers them: the client's
confirmation that a buyer acts for it (§ 8), the proof that carries it (§ 4), the
way a request is bound to that proof (§ 5.2), and the way a person is tied to a
buyer (§ 6). They are built from published IETF standards, not a new security
scheme.

*Non-normative: why requests are not signed with Authenticated Connections
itself.* Its signatures use a secret shared by one sender and one receiver, so
the receiver also needs a published key, and only that receiver can check the
result. A registry's statement has to be checkable by any seller, including one
that has published no keys. Buyer Passport therefore uses public-key signatures.
A company can use both, under the same Call Sign.

### 1.5 Common types

| Type | Shape |
| :--- | :--- |
| Party | `{ domain, legal_name, registry_id? }`, as in OpenProposal 1.0 § 2.4. `domain` is the company's ads.cert Call Sign domain |
| Seat | `{ platform, seat_id }`, as in OpenProposal 1.0 § 4.1.4. `platform` is the domain of the DSP or ad system |
| Interval | `{ start?, end? }`, each an RFC 3339 date-time with offset. It includes its `start` and excludes its `end` |

A Call Sign domain is a public suffix plus one label, under an ICANN-assigned
suffix, in lowercase ASCII, with Punycode for other characters. A company does
not need to publish ads.cert records to have a passport.

---

## 2. Overview

Four pieces work together:

| | Piece | Shows | How often |
| :--- | :--- | :--- | :--- |
| 1 | **Domain check** (§ 8.3) | The buyer controls its domain | Once, then checked every 30 days |
| 2 | **Client confirmation** (§ 8.2) | The client says the buyer acts for it | Once for each client, then every 12 months |
| 3 | **Proof** (§ 4) | Both of these, signed by the registry | Every 24 hours or less |
| 4 | **Sign-in** (§ 6) or **request signature** (§ 5) | The person or agent asking belongs to the buyer | At least every 30 days for a person. Every request for an agent |

A request from an agent carries two things:

| | Made by | Says | Lasts |
| :--- | :--- | :--- | :--- |
| **Proof** (§ 4) | Registry | This agent belongs to this buyer, which may buy for this client | Up to 24 hours |
| **Request signature** (§ 5) | Agent | I hold the key named in the proof, and I am sending this request to you | Up to 5 minutes |

The proof can be used with any seller. The signature can be used with one.
Neither is any use without the other.

A person has no key, so a person never carries a proof. The seller checks the
person's work email, then gets a proof from the registry that only that seller
can use.

---

## 3. Proof levels

Every proof has exactly one `level`:

| Level | Meaning | Names a client |
| :--- | :--- | :--- |
| `company_verified` | The registry has verified the buyer. No client is claimed | No |
| `agency_declared` | The buyer says it acts for the client. The client has not confirmed it | Yes |
| `client_confirmed` | The client has confirmed that the buyer acts for it. `confirmed_by` says how | Yes |
| `own_brand` | The buyer is the client, or the registry's company record shows that they are one company | Yes |

`confirmed_by` has one of two values:

| `confirmed_by` | What the registry checked | What it does not show |
| :--- | :--- | :--- |
| `email` | Someone who can open mail at the client's domain said yes | That this person had the authority to |
| `domain` | The client controls its domain, and a person it named said yes | |

RECOMMENDED defaults for sellers:

| Level | Show |
| :--- | :--- |
| No valid proof | What the seller shows the public |
| `company_verified` | Products, without prices |
| `agency_declared` | A price range or standard rates |
| `client_confirmed`, `own_brand` | The rates agreed for that client |

- A seller decides how much proof it wants. It MAY show more or less than these defaults, treat the two `confirmed_by` values differently, and rely on its own records.
- Software that implements this specification for sellers SHOULD let each seller choose what each level, and each `confirmed_by` value, shows.
- A seller that shows its staff a `client_confirmed` passport SHOULD show how it was confirmed, such as "confirmed by someone at voltmotors.example".
- A seller MUST NOT treat `agency_declared` as confirmation by the client, or describe it as such.

---

## 4. The proof

A proof is a JSON Web Token ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519))
signed by the registry in JWS compact form. Its claims follow
[`schema/proof.schema.json`](../schema/proof.schema.json). §§ 4.1 and 4.2
describe the proof an agent carries. § 4.5 describes the one a seller gets after
a person signs in.

### 4.1 Header

| Key | Value |
| :--- | :--- |
| `typ` | `buyer-passport+jwt` |
| `alg` | `EdDSA`, with an Ed25519 key ([RFC 8037](https://www.rfc-editor.org/rfc/rfc8037)) |
| `kid` | The registry key that signed the proof (§ 7.1) |

### 4.2 Claims

| Claim | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `iss` | String | REQUIRED | The registry's issuer URL |
| `sub` | String | REQUIRED | The buyer's domain. Equal to `buyer.domain` |
| `jti` | String | REQUIRED | The proof's id. Random, and never reused |
| `iat`, `exp` | Integer | REQUIRED | When it was issued and when it expires. `exp` MUST be no more than 24 hours after `iat` |
| `cnf.jwk` | Object | REQUIRED | The agent's public key ([RFC 7800](https://www.rfc-editor.org/rfc/rfc7800)) |
| `version` | String | REQUIRED | `1.0` |
| `buyer` | Party | REQUIRED | The buyer |
| `agent` | `{ id, name? }` | REQUIRED | The agent's registry entry |
| `level` | Enum | REQUIRED | § 3 |
| `client` | Party | REQUIRED unless `level` is `company_verified` | The client. MUST be absent for `company_verified` |
| `scope` | Scope | OPTIONAL | What the link covers (§ 4.3). MUST be absent for `company_verified` |
| `seats[]` | Array[Seat] | OPTIONAL | The buyer's seats that the registry has checked (§ 4.4) |
| `confirmed_on` | String | REQUIRED for `client_confirmed` | The date the client last confirmed, as `YYYY-MM-DD`. MUST be absent otherwise |
| `confirmed_by` | Enum | REQUIRED for `client_confirmed` | `email` or `domain` (§ 3). MUST be absent otherwise |

- A proof names at most one client. A buyer with several clients gets a proof for each.
- A proof MUST NOT show that the buyer has other clients, or name the person who confirmed.
- `exp` MUST NOT be later than `scope.period.end`.
- A receiver MUST identify a buyer and a client by `domain`, never by `legal_name`. The buyer may have supplied the client's name. Where a client's name is shown to a person, its domain SHOULD be shown with it.
- A receiver MUST ignore claims it does not know.

### 4.3 Scope

| Key | Type | Meaning |
| :--- | :--- | :--- |
| `brands[]` | Array[{ `name`, `domain?` }] | The client's brands the link covers |
| `countries[]` | Array[String] | Countries, as ISO 3166-1 alpha-2 codes |
| `channels[]` | Array[String] | Channels, as OpenProposal 1.0 § 5.1.1 `channel` values |
| `period` | Interval | When the link applies |

- Every key is OPTIONAL. An absent key does not limit the link. An array MUST NOT be empty.
- Scope comes from the link as the client confirmed it, or as the buyer declared it.
- A request outside the scope SHOULD be treated as `company_verified`.
- Where a request does not say which brand, country or channel it is for, a seller SHOULD show client rates only for what the scope covers.

### 4.4 Seats and buyers.json

A DSP or other ad system lists its buyers in the buyers.json file on its own
domain. The registry uses that file to check a seat the buyer says it holds. It
MUST include a seat in a proof only if the file at
`https://{platform}/buyers.json` has an entry where:

- `buyer_id` equals `seat_id`,
- `domain` equals `buyer.domain`, and
- `is_confidential` is `0` or absent.

- The registry MUST include a seat only when the buyer asks it to, and MUST check it again at least every 7 days, the expiry buyers.json recommends.
- A missing seat is not a failed check. The entry may be confidential, or the platform may publish no file.
- A seat shows that the buyer has an account. It says nothing about the client, and MUST NOT raise `level`.

*Non-normative.* In buyers.json terms, a buyer at `own_brand` is acting as an
`ADVERTISER`, and one at `agency_declared` or `client_confirmed` as an
`INTERMEDIARY`.

### 4.5 The sign-in proof

After a person signs in, the seller gets a sign-in proof. It is a proof as above,
with these differences. Its claims follow
[`schema/sign-in-proof.schema.json`](../schema/sign-in-proof.schema.json).

| | Sign-in proof |
| :--- | :--- |
| Header `typ` | `buyer-passport-signin+jwt` |
| `aud` | REQUIRED. The seller's domain. No other seller can use the proof |
| `person` | REQUIRED. `{ may_approve }`, a Boolean: whether the buyer has named this person as an approver (§ 8.4) |
| `cnf`, `agent` | MUST be absent |

- A sign-in proof MUST NOT name the person or give their address.
- The seller keeps the proof on its own servers. It MUST NOT send it to the person, the person's AI assistant or anyone else.
- A seller MUST NOT accept a sign-in proof that arrives with a request. It uses only one it got from the registry itself (§ 9.2).

---

## 5. The request

### 5.1 Carrying the proof

The agent sends the proof in the `Buyer-Passport` HTTP header field:

```
Buyer-Passport: eyJ0eXAiOiJidXllci1wYXNzcG9ydCtqd3QiLC...
```

- A request MUST carry exactly one proof, and so names one client or none.
- An agent MUST NOT put a proof in a URL.

### 5.2 Signing the request

The agent signs the request with HTTP Message Signatures
([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)), using the `ed25519`
algorithm and the key in the proof's `cnf.jwk`.

Covered components:

| Component | Required |
| :--- | :--- |
| `@method` | REQUIRED |
| `@target-uri` | REQUIRED. This ties the signature to one seller and one address |
| `buyer-passport` | REQUIRED. This ties the signature to one proof |
| `content-digest` | REQUIRED when the request has a body ([RFC 9530](https://www.rfc-editor.org/rfc/rfc9530), `sha-256`) |

Signature parameters:

| Parameter | Value |
| :--- | :--- |
| `created` | When the request was signed |
| `expires` | No more than 300 seconds after `created` |
| `nonce` | At least 128 random bits, never reused |
| `keyid` | The JWK thumbprint of the agent's key ([RFC 7638](https://www.rfc-editor.org/rfc/rfc7638), SHA-256, base64url) |
| `tag` | `buyer-passport` |

- All five parameters are REQUIRED.
- A request MAY carry other signatures, such as one for Web Bot Auth. A receiver finds this one by its `tag`.

### 5.3 Matching the message

When the request carries an OpenProposal object, or otherwise names its buyer or
advertiser, those MUST agree with the proof:

| OpenProposal | Proof |
| :--- | :--- |
| `issued_to.buyer.domain` | `buyer.domain` |
| `issued_to.advertiser.domain` | `client.domain` |

A seller MUST refuse a request where they differ, with `client_mismatch`.

When the proof has `seats[]`, a seller MAY rely on them for
`issued_to.buyer.seats[]` and `commitment.seats[]`.

### 5.4 Checking the seller

A proof tells the seller which client the buyer is working for. Before sending
one, an agent SHOULD check that it is talking to the seller it means to: that the
seller's domain is the one it expects, over HTTPS, and, where the inventory is
sold programmatically, that ads.txt and sellers.json agree.

### 5.5 Once a deal is running

When a deal made from the request runs programmatically, a seller MAY check that
each bid comes from a seat in the proof: a node of the bid's DemandChain object
whose `asi` equals the seat's `platform` and whose `bsid` equals its `seat_id`.

---

## 6. A person signing in

An AI assistant cannot show who is using it, and a person has no key. So the
seller checks the person itself, with a code sent to their work email.

### 6.1 Steps

1. The person connects their assistant to the seller, or opens the seller's site.
2. The seller shows its own sign-in page. The person gives their work email address.
3. The seller sends a code to that address, and the person enters it on the page.
4. The person names the client they are buying for, by its domain, or no client.
5. The seller gets a sign-in proof from the registry (§ 9.2).
6. The seller answers the person as it would an agent with a proof of that `level`.

- The registry takes no part in steps 1 to 4. The seller sends the code itself.
- The seller MUST NOT offer a list of the buyer's clients. It doesn't have one, and the list is private (§ 10).
- A person MAY change client without a new code. The seller then gets a new proof.

### 6.2 The code

- A code MUST have at least 6 random digits, work once, work only in the browser that asked for it, and expire within 10 minutes.
- The seller MUST refuse a code after 5 wrong attempts, and MUST limit how many codes it sends to one address and from one source.
- The code MUST go to that one address only. The seller MUST refuse an address that mail software could read as another one, such as one with encoded text (`=?`) or a `%` before the @.
- The person MUST enter the code on the seller's page, in a browser, over HTTPS. A seller MUST NOT accept a code through an assistant or an API.
- The email MUST name the seller, and say not to share the code with anyone, including an AI assistant.
- Until the code is entered, the seller MUST NOT reveal whether it or the registry knows the address or its domain.

### 6.3 Staying signed in

- A sign-in lasts no more than 30 days. Then the person enters a new code.
- Before it connects an assistant, the page MUST name the assistant and ask the person to allow it.
- The seller gives the assistant its own access token, as the [MCP authorization](https://modelcontextprotocol.io/specification) rules describe. The token works at that seller only and lasts no more than one hour. It MAY be renewed while the sign-in lasts.
- The seller MUST hold an unexpired sign-in proof, checked as in § 7.2, whenever it shows the person anything that depends on one. It SHOULD get a new one halfway through the old one's life.
- If the registry refuses a new proof, the seller MUST stop relying on the sign-in at once. If the registry cannot be reached, the seller MAY go on until the proof it holds expires.

### 6.4 Approving a deal

An assistant can look and ask. Only a person can approve.

- When an assistant tries to accept a deal, the seller MUST NOT book it. It gives back a link to an approval page on the seller's own site.
- The page MUST show the buyer, the client and its domain, what is being bought, the dates, the price and the terms. It approves that exact version, and no other. If anything it showed has changed by the time the person approves, such as a cancellation fee, the seller MUST NOT go ahead, and shows the page again.
- The link MUST NOT be enough to approve. The assistant has it too. The person MUST be signed in on that page, in the browser, with a code entered in the last 24 hours.
- When the person approves, the seller MUST get a new sign-in proof for that person and the deal's client. It goes ahead only if the proof names the same buyer and client as the deal, and `person.may_approve` is `true`.
- The seller MUST record who approved, when, and which version, and give the buyer a copy.

What the two sides have agreed is set by the proposal's own rules, such as
OpenProposal 1.0 § 4.1.5.

---

## 7. Checking a request

### 7.1 What a seller needs first

A seller is set up with the registry's issuer URL. From it, the seller reads
`/.well-known/buyer-passport`:

```json
{
  "issuer": "https://registry.example",
  "keys_uri": "https://registry.example/passport/keys",
  "cancelled_uri": "https://registry.example/passport/cancelled",
  "sign_in_uri": "https://registry.example/passport/sign-in",
  "stores_uri": "https://registry.example/passport/stores"
}
```

- `keys_uri` returns the registry's public keys as a JWK Set.
- `cancelled_uri` returns the cancelled list (§ 7.3).
- `sign_in_uri` is where a registered seller gets a sign-in proof (§ 9.2).
- `stores_uri`, if present, is the list of stores a buyer can connect to (§ 8.5).
- A seller MUST use only issuers it has been set up with. It MUST NOT fetch keys from an address it learned from a proof.
- The registry MUST publish a new signing key at least 48 hours before using it, and keep an old one published until every proof it signed has expired. If a key is exposed, the registry removes it at once.
- A seller SHOULD refresh the keys daily, and when it sees a `kid` it does not know. It SHOULD limit how often unknown keys make it do so.

### 7.2 Steps

For a request from an agent, a seller MUST do all of the following, and refuse
the request at the first that fails:

| # | Check | Reason code |
| :--- | :--- | :--- |
| 1 | There is exactly one `Buyer-Passport` field, holding a well-formed proof with the `typ` and `alg` of § 4.1 | `proof_invalid` |
| 2 | `iss` is a trusted issuer, and the proof's signature matches that issuer's key `kid` | `proof_invalid` |
| 3 | The claims follow § 4.2, including the 24-hour limit | `proof_invalid` |
| 4 | The current time is between `iat` and `exp` | `proof_expired` |
| 5 | The proof is not on the cancelled list (§ 7.3) | `proof_cancelled` |
| 6 | There is exactly one signature tagged `buyer-passport`, with the components and parameters of § 5.2 | `signature_invalid` |
| 7 | `keyid` is the thumbprint of `cnf.jwk`, and the signature matches that key | `signature_invalid` |
| 8 | `content-digest` matches the body, when there is one | `signature_invalid` |
| 9 | The current time is between `created` and `expires`, which are no more than 300 seconds apart | `signature_expired` |
| 10 | The `nonce` has not been used with this key before | `replayed` |
| 11 | The message agrees with the proof (§ 5.3) | `client_mismatch` |

- For step 6, the seller MUST compare `@target-uri` with an address it knows to be its own. It MUST NOT rely on the `Host` header or a forwarded header alone.
- A seller SHOULD allow up to 60 seconds of clock difference in steps 4 and 9.
- A seller MUST remember each nonce until its signature has expired, allowing for clock difference.
- A seller refuses with HTTP status 401, or 403 for `client_mismatch`, and SHOULD return the reason code as `reason` in a problem document ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)).
- For a sign-in proof, which the seller gets straight from the registry, it does steps 2 to 5 and 11, with the `typ` and claims of § 4.5, and checks that `aud` is its own domain.
- A seller MAY answer an unsigned request as it would answer the public. It MUST NOT treat a request that failed a check as if it had passed at a lower level.

### 7.3 The cancelled list

The cancelled list is a JWT signed by the registry, with `typ`
`buyer-passport-cancelled+jwt`. Its claims follow
[`schema/cancelled.schema.json`](../schema/cancelled.schema.json).

| Claim | Type | Meaning |
| :--- | :--- | :--- |
| `iss`, `iat`, `exp` | | As for a proof. `exp` MUST be no more than 24 hours after `iat` |
| `cancelled[]` | Array[String] | The `jti` of every cancelled proof that has not yet expired |

- The registry MUST update the list within 5 minutes of a proof being cancelled.
- A seller MUST check a proof against a copy no more than one hour old, and SHOULD fetch a new copy before it first shows a buyer a client's rates.
- If the registry cannot be reached, a seller MAY go on using the newest copy it has. A cancelled proof then stops working when it expires, at most 24 hours after it was issued.
- Before it books a deal, a seller MUST check the proof against a copy no more than 5 minutes old. If the registry cannot be reached, the seller decides whether to wait or to go ahead.
- A seller MUST NOT replace its copy with one that has an earlier `iat`.
- The list holds ids only. It MUST NOT name buyers or clients.

---

## 8. Companies, clients and people

The registry MUST follow this section.

### 8.1 Client links

A link records that a buyer acts for a client.

| State | Reached when | Proofs issued |
| :--- | :--- | :--- |
| `declared` | The buyer adds the client | `agency_declared` |
| `confirmed` | The client confirms | `client_confirmed` |
| `disputed` | The client says the link is wrong | None for this client |
| `ended` | Either side ends it, or its period ends | None for this client |
| `lapsed` | Not confirmed, or not reconfirmed, in time | None for this client |

- The registry MUST ask the client when a buyer declares a link to it (§ 8.2). Silence is not confirmation.
- A declared link lapses 90 days after it was declared.
- A confirmed link is confirmed again every 12 months. If it is not, it lapses.
- Either side can end a link at any time, without the other's agreement.
- When a link is disputed, ended or lapsed, or its scope is narrowed, the registry MUST cancel every unexpired proof issued from it.
- A buyer without a usable link can still get a `company_verified` proof.
- The registry MAY suspend a buyer that repeatedly declares clients it does not act for.

### 8.2 How a client confirms

A client confirms in one of two ways. Both rest on its domain. The registry never
has to find a contact at the client.

**By email.** This is the default.

1. The buyer gives the client's name and domain, and the email address of someone there.
2. The registry emails that address, naming the buyer and its domain, and what confirming means.
3. The person opens the link, and presses a button to confirm or reject.

- The part of the address after `@` MUST be exactly the client's domain. The registry MUST refuse an address at the buyer's own domain, and a domain that offers mailboxes to the public.
- Opening the link MUST NOT confirm anything. Mail filters open links by themselves.
- The page MUST show the client's name and domain as the buyer gave them, and let the person correct the name.
- The link in the email MUST work only for that buyer and that client, and MUST stop working once used.
- The person who confirmed can end or dispute the link later. They ask the registry for a new email, and it goes to the same address.
- The proof then says `confirmed_by: email`.

**By domain.** This is OPTIONAL for a client, and stronger.

1. The client proves control of its domain, as a buyer does (§ 8.3).
2. It names one or more people who can confirm its buyers, by addresses at its own domain. It MAY limit a person to some brands or countries.
3. Those people see every buyer that claims to act for the client, and confirm, reject or end each link.

- From then on, only those people can confirm a link. The registry MUST NOT ask a contact the buyer supplied.
- A link confirmed by email before then stays as it is until one of those people decides, or it lapses.
- If the client stops proving its domain, the registry MUST NOT issue proofs that say `domain`.
- The proof then says `confirmed_by: domain`.

### 8.3 Companies and keys

- A buyer MUST prove control of its Call Sign domain before the registry issues it any proof. The registry gives it a random code, and the buyer publishes that code in one of two places:

| Where | Form |
| :--- | :--- |
| A file | `https://{domain}/.well-known/registry-verification.txt`, holding the code and nothing else |
| DNS | A TXT record at `_iab-registry.{domain}`, holding the code |

- The code stays in place. The registry MUST check it again at least every 30 days. If a check fails, the registry MUST tell the company, and try again every day. After 14 days of failed checks it MUST stop issuing proofs that rest on that domain, and cancel the unexpired ones.
- The code only proves control of the domain. It MUST NOT name clients, and sellers have no use for it.
- An agent MAY run on any domain. What ties it to the buyer is its key in the registry, not its address.
- The registry SHOULD accept an ads.cert authority delegation record as evidence that two domains belong to one company, for `own_brand` or for a brand's own domain. The record is `v=adpf a={company domain}`, at `_adscert` under the other domain.
- Each agent MUST have its own Ed25519 key. The registry stores only the public key.
- An agent MUST prove that it holds the private key when the key is added, by signing a challenge from the registry.
- A buyer can switch off an agent or a key at any time. The registry MUST then cancel every unexpired proof that names that key.

### 8.4 People

- A buyer MAY add other domains that its people's email uses. It MUST prove control of each one, as above. A domain belongs to one buyer only.
- Anyone who can receive mail at one of those domains can sign in for the buyer. A buyer MAY instead allow only people it names, or turn sign-in off.
- The registry MUST let only people the company has chosen change its passport: its clients, agents, people, approvers, domains and store. Working at the company, or having an address at its domain, MUST NOT be enough. Others MAY look.
- A buyer names its approvers by email address, at a domain it has proved. Until it does, nobody can approve a deal by signing in.
- When a buyer removes a person or an approver, or turns sign-in off, the registry MUST cancel the unexpired sign-in proofs that the change affects.
- The registry MUST show a buyer which sellers its people signed in to, when, and for which client.

### 8.5 Sellers

A seller needs no account to check proofs from agents. To sign people in, it MUST
be registered, so that the registry knows who is asking.

- A seller MUST prove control of its domain, as a buyer does (§ 8.3).
- It registers the address of its store, which MAY be on another domain, and an Ed25519 public key. It MUST prove that it holds the private key.
- The registry MUST limit how many sign-in proofs a seller can ask for, and SHOULD suspend a seller that asks for people who did not sign in.
- The registry SHOULD let buyers find stores. It lists a store only when the seller asks, with its proved domain, its legal name, what it sells and the address an assistant connects to, which MUST be on the store's own site. It MUST NOT publish prices.
- Proving a domain does not prove a company's name. The registry MUST check a store before it first lists it, and again when its address changes or its domain has stopped being proved. It SHOULD tell a seller why it was turned down.
- The registry MUST remove a store from the list when its domain is no longer proved (§ 8.3), or the store is suspended or switched off.
- The registry publishes the list at `stores_uri`, named in its discovery file.

### 8.6 Publishing a key under a Call Sign

A buyer MAY also publish its agents' keys itself, so that a seller has a second
source besides the registry. It publishes one DNS TXT record for each key, at
`_passport._adscert` under its Call Sign domain, laid out as an ads.cert key
record:

```
_passport._adscert.agencybravo.example. TXT "v=adcrtp k=ed25519 h=sha256 p=<public key>"
```

| Field | Value |
| :--- | :--- |
| `v` | `adcrtp`, for an ads.cert passport key. MUST come first |
| `k` | `ed25519` |
| `h` | `sha256` |
| `p` | The public key, as the `x` value of `cnf.jwk` |

- A seller MAY look for `cnf.jwk` among these records. Where the buyer publishes records and none matches, a seller SHOULD treat the request as having no valid proof.
- A record alone proves nothing about a client. It does not replace the proof.

*This record name and `v` value are proposed here, and need the agreement of the
group that maintains ads.cert.*

---

## 9. Getting a proof

### 9.1 For an agent

The agent asks the registry for a proof with a request signed as in § 5.2, but
without a `Buyer-Passport` field, and so without that covered component. It names
the client's domain, or none.

- The registry MUST check that the key belongs to an active agent of the buyer.
- The registry MUST issue the level that the link's state allows, and no higher.
- An agent SHOULD get a new proof before the old one expires, and SHOULD reuse one until then.

*Non-normative.* An agent that renews halfway through a proof's life can go on
working through a registry outage of up to 12 hours.

### 9.2 After a person signs in

The seller sends the registry's `sign_in_uri` a `POST` with this body:

```json
{ "email": "sam@agencybravo.example", "client": "voltmotors.example" }
```

It signs the request as in § 5.2, with its own registered key, the `tag`
`buyer-passport-seller`, and no `buyer-passport` component. `client` is absent
when the person names no client.

- A seller MUST NOT ask unless the person has just entered a code sent to that address, or is still signed in from one (§ 6.3).
- The registry finds the buyer by the part of the address after `@`, which MUST be exactly one of the buyer's domains.
- The registry MUST issue the level that the link's state allows, and no higher. Where there is no usable link, it issues `company_verified`.

| Refused because | Status | Reason code |
| :--- | :--- | :--- |
| The seller is not registered, or is suspended | 403 | `seller_unknown` |
| No verified buyer uses that email domain | 404 | `buyer_unknown` |
| The buyer does not let this person sign in | 403 | `sign_in_not_allowed` |

---

## 10. Privacy

- A buyer's client list is private. The registry MUST NOT publish it, or let anyone search it, other than the buyer. A client can see the links that name it.
- A seller learns only about the client in the proof it was sent.
- When an agent asks for a proof, the registry learns which client it is for. It does not learn which sellers received it, and a seller MUST NOT be required to report it.
- When a person signs in, the registry learns which seller asked, for which buyer and client, and that person's address. It MUST use the address only to answer, and MUST NOT keep it after the proof it issued has expired. The record a buyer sees (§ 8.4) does not name the person. The registry never learns what the seller showed, or any price.
- A seller MUST use a person's address only to sign them in, to record what they approved, and to contact them about their deals.
- A seller MUST NOT pass a proof to another company, or use it for anything but deciding how to answer the buyer.

---

## 11. Security considerations

**A stolen proof.** A proof is useless without the agent's private key. A stolen
key works until it is switched off and the proofs naming it are cancelled.

**A dishonest seller.** A seller cannot reuse a request with another seller,
because the signature covers `@target-uri`.

**A false client claim.** Anyone can declare a client, so `agency_declared` says
only that the buyer claims it. Confirmation depends on the checks in § 8.2.

**The wrong person says yes.** `confirmed_by: email` shows that someone at the
client agreed, not that they were entitled to. A client closes this gap by proving
its domain and naming who can confirm (§ 8.2). A seller that is unsure can treat
the two differently (§ 3).

**A look-alike client.** A buyer could use a domain it controls that resembles a
client's. The proof then names that domain, not the client's. This is why a seller
matches by domain and shows the domain to its staff (§ 4.2).

**A stolen code.** Whoever has the code can sign in. This is why it goes only into
the seller's own page, and never to an assistant (§ 6.2).

**A dishonest seller, at sign-in.** A registered seller could claim that someone
signed in when nobody did, to learn who a buyer acts for. It can only ask about one
named client at a time, its requests are limited, and the buyer can see them (§ 8.4).

**A lost domain.** Whoever controls a company's domain or its mail can act as that
company. The repeated check in § 8.3 limits how long a lost domain is trusted.

**A registry outage.** Proofs already issued go on working until they expire, at
most 24 hours after they were issued. New sign-ins and new proofs have to wait. The
registry SHOULD run in more than one location.

**The registry's signing key.** Whoever holds it can forge any passport. The
registry MUST keep it in a hardware-backed or managed key service, MUST NOT keep
it in source code or configuration files, and MUST record every use.

**Names are data.** `legal_name`, `agent.name` and `brands[].name` are text
supplied by others. An agent MUST NOT treat them as instructions.

---

## 12. Conformance

A **buyer agent** conforms if it meets §§ 5 and 9.1. A **seller** conforms if it
meets §§ 3, 4.2, 5.3 and 7. A seller that signs people in MUST also meet §§ 4.5, 6
and 9.2. A **registry** conforms if it meets §§ 4, 7.1, 7.3, 8, 9 and 10.
Publishing keys under § 8.6 is optional.

[`examples/signed-request.json`](../examples/signed-request.json) holds a request
with real signatures. A seller's checks SHOULD accept it at the time it gives,
and refuse it if any part is changed.
