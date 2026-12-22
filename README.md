# Buyer Passport

**Prove who a buyer is, and which client they can buy for today.**

Buyer Passport is a specification for buying and selling agents. The buyer
signs each request, the client confirms who may buy for it, the IAB Tech Lab
Agent Registry vouches for both, and the seller decides what to show.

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

1. A buyer, agency or brand, signs up on the registry and proves its domain.
2. It adds the clients it buys for. Each client is asked to confirm.
3. The registry gives the buyer's agent a signed proof for one client, good for up to 24 hours.
4. The agent sends the proof with a request it signs for that one seller.
5. The seller checks both without calling the registry, then decides what to show.

Buyers and sellers connect directly. The registry is not in the middle of the
request, and never learns which sellers a buyer talks to.

## Where it fits

| | Answers |
| :--- | :--- |
| **Buyer Passport** | Who are you, and who do you buy for? |
| **Proposal Store** | What will you be shown? |
| **[OpenProposal](https://github.com/IABTechLab/OpenProposal)** | What are we agreeing? |

## What's in here

```
spec/      The specification. The single source of truth.
schema/    JSON Schemas for the proof and the cancelled list.
examples/  Worked examples, including a signed request to test against.
docs/      Open questions.
```

There is no software in this repository, so that one licence covers all of it.

## License

[CC BY 3.0](LICENSE).
