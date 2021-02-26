There is no official charge api in EBS and as a result we would want to build a new one. Every new changes to noebs in terms of api must go through a documentation first:

- we want to keep noebs simple and secure
- we believe that an overly complex api design will both affect noebs and our partners; and so we would only add apis that aligns with our partners goals and wouldn't affect the core design goals of noebs
- and of course, any new api should be compatible with PCI and local regulations

## What is charging api

Charging is used to charge users regarding a specific purchase. Currently it it is available via `payment_token` and special payment api. It is feature complete and is already used in production via multiple clients.

### Cash out

The quite opposite of charge api is cash out api. In stores where they employ a notion of reward points and loyalty programs.

In order to secure this model, we will need to maintain the following:

- cash out is a request and it is usually made from the customer
- the merchant needs to accept the cash out request first, or via a some mechanism (whitelist group of ips)
- We will also need to orchestrate with the merchant so that the amount being issued are the same.
- it should also be a one step for the customer: go to checkout.sd enter info (or preferably they are pre-populated), and noebs will check and update with the merchant to confirm the request.