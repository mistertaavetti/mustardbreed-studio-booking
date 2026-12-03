# Mustard Breed: Studio Booking Platform

> Case study: a studio booking and wallet platform, assembled from three independently built applications.
> Live at [mustardbreed.com](https://www.mustardbreed.com).
> **Code is proprietary; this repo documents the build.** Scope note: **three applications, from three places:** a client site I built, a console rebuilt onto the same records after being built for a different business, and an API from another team that I carried the payment path through end to end. Joining the three is the part that was mine. Contract clarity mattered as much as the UI.

---

## The business

Mustard Breed is a studio business renting recording rooms by the session. A client books a block of hours, pays for it, and holds a balance with the studio that they draw on as sessions are used. Mentoring runs alongside the rooms. Money here moves in small amounts, often, and every movement has to land against the right booking.

## What was broken or missing

Two problems, and they fed each other.

Booking ran on people talking to people. There was no self-service view of which rooms were free, so availability lived in the head of whoever was at the desk. A booking waited on that person being reachable and willing to confirm it. That sets a ceiling on sessions sold in a week: how many conversations one person can hold.

The second problem was money: a balance existed, a transaction history existed, and nothing guaranteed the two agreed. A balance could move without the ledger accounting for every movement, so nobody could tell from the record alone why a balance was the number it was. Staff and clients also read different data models. The admin side kept its own, so a record created by staff might not appear where the client was looking, and the two sides could hold different truths about the same booking.

One failure I saw: a payment completed at the provider and the booking stayed pending. The reference the provider returned had been stored and never checked. The client's money had moved and nothing had been delivered.

## What was built

I built a client app where someone can see studio availability, book a session, pay for it, and read their own wallet with a balance and a transaction history.

The payment path is the part that matters. It runs in two steps: initialize at the provider, then verify the returned reference before anything is credited. Until verification succeeds, the balance is unchanged and no ledger row is written. A forged reference is refused. A reference already used is refused rather than credited a second time. An abandoned checkout leaves the account exactly as it was.

Three applications arrived from three places, each with its own history. I built the client site. The console had been built for a different business. I rebuilt the console against the same records the site reads, so staff and clients now work one set of bookings rather than two. I carried the payment path end to end through an API another team built, so the money side runs the same way on either side. Joining the three was work of its own: a change on one side shows on the others, and sessions and money behave the same across the seams. One truth, both sides.

```mermaid
graph LR
    A[Client books a session] --> B[Initialize at the provider]
    B --> C[Client returns with a reference]
    C --> D{Verify that reference}
    D -->|Fails, forged, replayed or abandoned| E[Nothing changes, no balance, no ledger row]
    D -->|Confirmed| F[Credit the balance]
    F --> G[Write the ledger row]
    G --> H[Mark the booking paid]
```

## What changed

A booking no longer waits for a person to confirm it. A client can see what is free and take it, at any hour, not only when someone is at the desk.

A balance can only move after the provider confirms the money moved. Failed and abandoned attempts change nothing. Forged and replayed references are refused. Every movement that does happen is written to the ledger, so a balance always has a history behind it rather than a number someone has to reconstruct.

Staff and clients read the same booking and studio records. A record created in the console is the record the client sees.

The failure I described no longer happens. The reference is verified before a booking is treated as paid, so money moving and a booking staying pending cannot come apart that way again.

**What is not yet true.** Crediting a wallet saves the balance and writes the ledger row as two separate steps, with no transaction around them and no row lock. At the volumes this platform has carried the two have not diverged, and the code does not claim they cannot. Wrapping both in one transaction with a row lock is the fix, and it has not been applied.

## What it proves

When the money and the record of the money are built as one thing, a business stops reconciling by hand and starts trusting its own balance.

## Evidence

- **Live site:** [mustardbreed.com](https://www.mustardbreed.com)
- **Walkthrough:** the built application and its admin console can be walked through on request.

---

*Case study by David Aloba. [mistertaavetti.davidaloba.com](https://mistertaavetti.davidaloba.com) · [LinkedIn](https://linkedin.com/in/mistertaavetti)*
