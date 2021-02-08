# Recurring bills

Recurring bills are very essential apis to be availed via noebs. We noticed an ever increasing demand to implement them. This document discusses various ways to implement recurring bills as well as practical considerations.


### What is recurring bills really


Recurring bills essentially means we want to charge card holder monthly for a specific amount of money. This is usually works for subscription based services where the card holder must pay for their subscription.

We essentially have:

- card holder
- merchant
- interval (monthly, annually, etc)
- amount

A simple scenario would be like this:

- Ahmed offers an online magazine
- Sara wants to subscripe to the magazine
- (supposedly they have a demo inteval)
- Ahmed wants Sara to enjoy the magazine as long as she pays for the monthly subscriptions
- So, Ahmed can use noebs to support their business and charge Sara for their subscription fees.

We want to allow this scenario and similar ones.

### Technical description

Recurring bill is really just a transaction that occurs multiple times. Let's consider the simple scenario where we only want to make a single transaction.

- a card holder authorizes a transaction
- noebs processes the transaction
- a respond is sent to the card holder regarding their transaction

It is quite straightforward and simple and it is what we have been doing.