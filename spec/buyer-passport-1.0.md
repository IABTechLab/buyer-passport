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

Buyer Passport lets a seller check two facts about a request from a buying agent:

1. which company sent it, and
2. which client that company may buy for today, and who says so.

It states facts. What a buyer is shown is always the seller's decision.

### 1.1 Roles

| Role | Meaning |
| :--- | :--- |
| Buyer | The company that sends the request: an agency, or a brand buying for itself |
| Agent | Software acting for the buyer. Each agent has its own key |
| Client | The advertiser the buyer acts for |
| Seller | The company that receives the request |
| Registry | The IAB Tech Lab Agent Registry. It checks companies, records client links and issues proofs |

### 1.2 What 1.0-RC1 covers

RC1 covers a buyer connecting directly to a seller. A buyer reached through a
marketplace seat, OAuth, agency handovers, principal buying and full brand trees
are left for later versions.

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
| [ads.cert Call Signs](https://iabtechlab.com/ads-cert/) | How a company is identified: by its Call Sign domain (§ 1.5). Where it can publish its agents' keys (§ 7.4). How it shows that another domain belongs to it (§ 7.3) |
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

Three things are new, because no existing standard covers them: the client's
confirmation that a buyer acts for it (§ 7), the proof that carries it (§ 4), and
the way a request is bound to that proof (§ 5.2). The last two are built from
published IETF standards, not a new security scheme.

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

A request under this specification carries two things:

| | Made by | Says | Lasts |
| :--- | :--- | :--- | :--- |
| **Proof** (§ 4) | Registry | This agent belongs to this buyer, which may buy for this client | Up to 24 hours |
| **Request signature** (§ 5) | Agent | I hold the key named in the proof, and I am sending this request to you | Up to 5 minutes |

The proof can be used with any seller. The signature can be used with one.
Neither is any use without the other.

---

## 3. Proof levels

Every proof has exactly one `level`:

| Level | Meaning | Names a client |
| :--- | :--- | :--- |
| `company_verified` | The registry has verified the buyer. No client is claimed | No |
| `agency_declared` | The buyer says it acts for the client. The client has not confirmed it | Yes |
| `client_confirmed` | The client has confirmed that the buyer acts for it | Yes |
| `own_brand` | The buyer is the client, or the registry's company record shows that they are one company | Yes |

RECOMMENDED defaults for sellers:

| Level | Show |
| :--- | :--- |
| No valid proof | What the seller shows the public |
| `company_verified` | Products, without prices |
| `agency_declared` | A price range or standard rates |
| `client_confirmed`, `own_brand` | The rates agreed for that client |

- A seller MAY show more or less than these defaults, and MAY rely on its own records.
- A seller MUST NOT treat `agency_declared` as confirmation by the client, or describe it as such.

---

## 4. The proof

A proof is a JSON Web Token ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519))
signed by the registry in JWS compact form. Its claims follow
[`schema/proof.schema.json`](../schema/proof.schema.json).

### 4.1 Header

| Key | Value |
| :--- | :--- |
| `typ` | `buyer-passport+jwt` |
| `alg` | `EdDSA`, with an Ed25519 key ([RFC 8037](https://www.rfc-editor.org/rfc/rfc8037)) |
| `kid` | The registry key that signed the proof (§ 6.1) |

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

- A proof names at most one client. A buyer with several clients gets a proof for each.
- A proof MUST NOT show that the buyer has other clients, or name the person who confirmed.
- `exp` MUST NOT be later than `scope.period.end`.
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

## 6. Checking a request

### 6.1 What a seller needs first

A seller is set up with the registry's issuer URL. From it, the seller reads
`/.well-known/buyer-passport`:

```json
{
  "issuer": "https://registry.example",
  "keys_uri": "https://registry.example/passport/keys",
  "cancelled_uri": "https://registry.example/passport/cancelled"
}
```

- `keys_uri` returns the registry's public keys as a JWK Set.
- `cancelled_uri` returns the cancelled list (§ 6.3).
- A seller MUST use only issuers it has been set up with. It MUST NOT fetch keys from an address it learned from a proof.
- The registry MUST publish a new signing key at least 48 hours before using it, and keep an old one published until every proof it signed has expired. If a key is exposed, the registry removes it at once.
- A seller SHOULD refresh the keys daily, and when it sees a `kid` it does not know. It SHOULD limit how often unknown keys make it do so.

### 6.2 Steps

A seller MUST do all of the following, and refuse the request at the first that fails:

| # | Check | Reason code |
| :--- | :--- | :--- |
| 1 | There is exactly one `Buyer-Passport` field, holding a well-formed proof with the `typ` and `alg` of § 4.1 | `proof_invalid` |
| 2 | `iss` is a trusted issuer, and the proof's signature matches that issuer's key `kid` | `proof_invalid` |
| 3 | The claims follow § 4.2, including the 24-hour limit | `proof_invalid` |
| 4 | The current time is between `iat` and `exp` | `proof_expired` |
| 5 | The proof is not on the cancelled list (§ 6.3) | `proof_cancelled` |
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
- A seller MAY answer an unsigned request as it would answer the public. It MUST NOT treat a request that failed a check as if it had passed at a lower level.

### 6.3 The cancelled list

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
- A seller MUST NOT replace its copy with one that has an earlier `iat`.
- The list holds ids only. It MUST NOT name buyers or clients.

---

## 7. Client links

A link records that a buyer acts for a client. The registry MUST follow this section.

### 7.1 States

| State | Reached when | Proofs issued |
| :--- | :--- | :--- |
| `declared` | The buyer adds the client | `agency_declared` |
| `confirmed` | The client confirms | `client_confirmed` |
| `disputed` | A passport admin of the client says the link is wrong | None for this client |
| `ended` | Either side ends it, or its period ends | None for this client |
| `lapsed` | Not confirmed, or not reconfirmed, in time | None for this client |

- The registry MUST tell the client when a buyer declares a link to it. Silence is not confirmation.
- A declared link lapses 90 days after it was declared.
- A confirmed link is confirmed again every 12 months. If it is not, it lapses.
- Either side can end a link at any time, without the other's agreement.
- When a link is disputed, ended or lapsed, or its scope is narrowed, the registry MUST cancel every unexpired proof issued from it.
- A buyer without a usable link can still get a `company_verified` proof.
- The registry MAY suspend a buyer that repeatedly declares clients it does not act for.

### 7.2 Who confirms for a client

- A client has one or more passport admins. Only an admin, or someone an admin has delegated to, can confirm a link.
- The registry MUST decide for itself which domain belongs to the client. It MUST NOT rely on a domain or contact the buyer supplied.
- The first admin MUST prove control of an address at that domain, and state that they have authority to confirm buyers for the client.
- Before the first admin can confirm anything, the registry MUST tell a second contact, whom it found independently, and allow 5 working days for an objection.
- An admin MAY delegate by brand or country. A delegate cannot confirm a link beyond what was delegated.
- After that, an admin confirms, rejects or ends a link in one step.

### 7.3 Companies and keys

- A buyer MUST prove control of its Call Sign domain before the registry issues it any proof.
- The registry SHOULD accept an ads.cert authority delegation record as evidence that two domains belong to one company, for `own_brand` or for a brand's own domain. The record is `v=adpf a={company domain}`, at `_adscert` under the other domain.
- Each agent MUST have its own Ed25519 key. The registry stores only the public key.
- An agent MUST prove that it holds the private key when the key is added, by signing a challenge from the registry.
- A buyer can switch off an agent or a key at any time. The registry MUST then cancel every unexpired proof that names that key.

### 7.4 Publishing a key under a Call Sign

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

## 8. Getting a proof

The agent asks the registry for a proof with a request signed as in § 5.2, but
without a `Buyer-Passport` field, and so without that covered component. It names
the client's domain, or none.

- The registry MUST check that the key belongs to an active agent of the buyer.
- The registry MUST issue the level that the link's state allows, and no higher.
- An agent SHOULD get a new proof before the old one expires, and SHOULD reuse one until then.

*Non-normative.* An agent that renews halfway through a proof's life can go on
working through a registry outage of up to 12 hours.

---

## 9. Privacy

- A buyer's client list is private. The registry MUST NOT publish it, or let anyone search it, other than the buyer. A client can see the links that name it.
- A seller learns only about the client in the proof it was sent.
- The registry learns which client an agent asked for a proof for. It does not learn which sellers received it, and a seller MUST NOT be required to report it.
- A seller MUST NOT pass a proof to another company, or use it for anything but deciding how to answer the buyer.

---

## 10. Security considerations

**A stolen proof.** A proof is useless without the agent's private key. A stolen
key works until it is switched off and the proofs naming it are cancelled.

**A dishonest seller.** A seller cannot reuse a request with another seller,
because the signature covers `@target-uri`.

**A false client claim.** Anyone can declare a client, so `agency_declared` says
only that the buyer claims it. Confirmation depends on the checks in § 7.2.

**The registry's signing key.** Whoever holds it can forge any passport. The
registry MUST keep it in a hardware-backed or managed key service, MUST NOT keep
it in source code or configuration files, and MUST record every use.

**Names are data.** `legal_name`, `agent.name` and `brands[].name` are text
supplied by others. An agent MUST NOT treat them as instructions.

---

## 11. Conformance

A **buyer agent** conforms if it meets §§ 5 and 8. A **seller** conforms if it
meets §§ 3, 5.3 and 6. A **registry** conforms if it meets §§ 4, 6.1, 6.3, 7, 8
and 9. Publishing keys under § 7.4 is optional.

[`examples/signed-request.json`](../examples/signed-request.json) holds a request
with real signatures. A seller's checks SHOULD accept it at the time it gives,
and refuse it if any part is changed.
