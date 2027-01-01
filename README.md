# Buyer Passport

**AAMP 3.0 · Buyer Identity Specification · Working draft towards 1.0-RC1**

**Prove who a buyer is, and which client they can buy for today.**

Buyer Passport is part of [AAMP 3.0](https://github.com/IABTechLab/AAMP), IAB
Tech Lab's Agentic Advertising Management Protocols. It is a specification for
buying and selling agents. The buyer signs each request, the client confirms who
may buy for it, the IAB Tech Lab Agent Registry vouches for both, and the seller
decides what to show.

> **Status: working draft towards 1.0-RC1.** Nothing here has been released or
> reviewed by a working group. Anything may change.

| | |
| :--- | :--- |
| **Specification** | [`spec/buyer-passport-1.0.md`](spec/buyer-passport-1.0.md) |
| **Open questions** | [docs/open-questions.md](docs/open-questions.md) |
| **Changes** | [spec/CHANGELOG.md](spec/CHANGELOG.md) |

## The problem

A seller has one rate for one advertiser and another for the next. When an
agent asks for prices, the seller cannot tell whether it really buys for the
client it names, so it either shows too much or shows nothing.

## How it works

1. A buyer, agency or brand, signs up on the registry and proves its domain with a small file or a DNS record.
2. It adds the clients it buys for. Someone at each client confirms by email. A client can also prove its own domain and name who confirms.
3. The registry signs a proof that says both, for one client, good for up to 24 hours.
4. The person or agent asking shows that it belongs to the buyer. A person signs in at the seller with a code sent to their work email. An agent signs each request with its own key.
5. The seller checks the proof, then decides what to show.

Buyers and sellers connect directly. The registry is not in the middle of the
request, and never sees a price. It does not learn which sellers an agent talks
to. When a person signs in, it learns which seller asked.

## Where it fits

| | Answers |
| :--- | :--- |
| **Buyer Passport** | Who are you, and who do you buy for? |
| **Proposal Store** | What will you be shown? |
| **[OpenProposal](https://github.com/IABTechLab/OpenProposal)** | What are we agreeing? |

## Built on Tech Lab standards

Buyer Passport adds the missing piece to a family that already exists. It does
not replace any of it.

| | Shows |
| :--- | :--- |
| ads.txt, sellers.json, SupplyChain | Who may sell |
| buyers.json, DemandChain | Who is paying |
| ads.cert | Which company is on the other end |
| **Buyer Passport** | **Which client a buyer may buy for** |

A buyer is identified by its ads.cert Call Sign domain, its seats are checked
against buyers.json, and its requests line up with OpenProposal. Signing uses
published IETF standards. [Section 1.4](spec/buyer-passport-1.0.md#14-what-it-builds-on)
has the details.

## What's in here

```
spec/      The specification. The single source of truth.
schema/    JSON Schemas for the two proofs and the cancelled list.
examples/  Worked examples, including a signed request to test against.
docs/      Open questions.
```

There is no software in this repository, so that one licence covers all of it.

## Licence and IPR

The entire Buyer Passport repository is licensed by IAB Tech Lab under the Creative Commons Attribution 3.0 Unported License (CC BY 3.0). See [LICENSE](LICENSE).

By submitting a contribution to the Buyer Passport repository, you agree to the [Contribution Terms in CONTRIBUTING.md](CONTRIBUTING.md#ipr), including the copyright and patent licenses set out there. If you are a member of the IAB Tech Lab, the [IPR Policy](https://iabtechlab.com/ipr-iab-techlab/acknowledge-ipr/) also applies to your contribution and controls in the event of a conflict.

## Disclaimer

THE STANDARDS, THE SPECIFICATIONS, THE MEASUREMENT GUIDELINES, AND ANY OTHER MATERIALS OR SERVICES PROVIDED TO OR USED BY YOU HEREUNDER (THE "PRODUCTS AND SERVICES") ARE PROVIDED "AS IS" AND "AS AVAILABLE," AND IAB TECHNOLOGY LABORATORY, INC. ("TECH LAB") MAKES NO WARRANTY WITH RESPECT TO THE SAME AND HEREBY DISCLAIMS ANY AND ALL EXPRESS, IMPLIED, OR STATUTORY WARRANTIES, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AVAILABILITY, ERROR-FREE OR UNINTERRUPTED OPERATION, AND ANY WARRANTIES ARISING FROM A COURSE OF DEALING, COURSE OF PERFORMANCE, OR USAGE OF TRADE. TO THE EXTENT THAT TECH LAB MAY NOT AS A MATTER OF APPLICABLE LAW DISCLAIM ANY IMPLIED WARRANTY, THE SCOPE AND DURATION OF SUCH WARRANTY WILL BE THE MINIMUM PERMITTED UNDER SUCH LAW. THE PRODUCTS AND SERVICES DO NOT CONSTITUTE BUSINESS OR LEGAL ADVICE. TECH LAB DOES NOT WARRANT THAT THE PRODUCTS AND SERVICES PROVIDED TO OR USED BY YOU HEREUNDER SHALL CAUSE YOU AND/OR YOUR PRODUCTS OR SERVICES TO BE IN COMPLIANCE WITH ANY APPLICABLE LAWS, REGULATIONS, OR SELF-REGULATORY FRAMEWORKS, AND YOU ARE SOLELY RESPONSIBLE FOR COMPLIANCE WITH THE SAME, INCLUDING, BUT NOT LIMITED TO, DATA PROTECTION LAWS, SUCH AS THE PERSONAL INFORMATION PROTECTION AND ELECTRONIC DOCUMENTS ACT (CANADA), THE DATA PROTECTION DIRECTIVE (EU), THE E-PRIVACY DIRECTIVE (EU), THE GENERAL DATA PROTECTION REGULATION (EU), AND THE E-PRIVACY REGULATION (EU) AS AND WHEN THEY BECOME EFFECTIVE.
