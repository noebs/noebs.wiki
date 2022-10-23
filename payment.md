This document highlights the current status of payment in Sudan from a
technical and a business perspective. It is intended to draw attention
to the inherent limitations of EBS's API's and business models and the
workarounds we and others are using.

> [[EBS APIs]{.underline}](#ebs-apis)
>
> [[Other important payment
> facilities]{.underline}](#other-important-payment-facilities)
>
> [[Merchant services]{.underline}](#merchant-services)
>
> [[Consumer services]{.underline}](#consumer-services)
>
> [[The authorization process]{.underline}](#the-authorization-process)
>
> [[QR service]{.underline}](#qr-service)

[[Business case study]{.underline}](#business-case-study)

EBS APIs
--------

EBS and the national switch is built and powered on top of TranzWare
Switching System. You can find more on TranzWare and the company behind
it, Compass, [[on their website]{.underline}](https://compassplus.com/).
The main thing to note is that TranzWare is following [[the standard
ISO8583 protocol]{.underline}](https://en.wikipedia.org/wiki/ISO_8583).
And it is the same protocol that is used by all payment processors such
as Visa, and MasterCard. Each payment processor (or payment network) has
their own flavor of ISO8583, but the differences are merely in the
fields and are mostly trivial. I highly recommend you read our
[[presentation at
CBoS]{.underline}](https://box.soluspay.net/cloud/index.php/s/YaDcBGP6CqRwW2f)
regarding our new switch system proposal. The reason behind our new
Switch proposal is that we believe the current system is not suitable
for the new payment boom and a new system is required. Needless to say,
this system is also a proprietary of Compass Plus and beyond simple
fixes, all support is delegated to Compass. New features are costly and
that contributed to delay of supporting new features or fully migrating
to EMV chip based cards. It is important to note Banking Industry *has
always been lacking behind in technology adoption* and that possesses
great business opportunities for startups in fintech and technology.

EBS has two interfaces, and they are roughly speaking:

-   TIC TranzWare InterConnect

-   TCI TranzWare Core Banking Interface

TIC is the interface to the online channel; POS, mobile, ATM, etc. TCI
is the Switch interface to the core banking systems. In essence, EBS
provides an interface for us that connects our payment clients to the
core bankings systems.

Other important payment facilities
----------------------------------

It is important to note that both TCI and TIC are merely routing
systems. They translate our message, like this:

{\"terminalId\": \"18000377\", \"systemTraceAuditNumber\": 91,
\"tranDateTime\": \"200520144300\", \"clientId\": \"ACTS\", \"PIN\":
\"d847a693f44b1a3a\", \"PAN\":\"6392560017580081\", \"expDate\":
\"2212\", \"toCard\": \"6392560001709290\", \"tranAmount\": 30000,
\"tranCurrencyCode\": \"SDG\"}

Into something that the switch can understand, like this:

22 10 00 11 02 C0 48 04

And the payment has more than that.

EBS also has the following components, which accounts to its dominance
and popularity:

-   Card management system (CMS). It is the module that issues the cards and validate them

-   Virtual Accounts

-   Online settlement through all channels

And indeed for any of these facilities there lies in a business
opportunity. For example, cards issuance is used widely by different
companies in the US and Europe and has many flavors such as Gift cards,
Prepaid cards, etc.

Having all of these components tied in tightly to a one body leads to a
monopoly and decreases competition which decreases the quality of the
system as a whole.

## EBS ONLINE APIs

We discussed some internal apis and characteristics regarding ebs
services, but the most important part is the ONLINE services. These are
the public facing APIs that we and others are using to complete our
payments.

### Merchant services

Merchant services or POS are the most mature and bullet proof part of
EBS APIs. They are closely maintained from Compass and quite stable
compared to the other parts. These services are accessed and used
through POS. They have many restrictions, and they are more payment-ish
(the closest to following PCI standards and regulations).

Features

-   It is vendor neutral. It works on every channel and supports Bank of Khartoum and all private switches banks

-   It is mature enough and closely follows PCI standards

-   Very regulated and only a handful of vendors have their certifications. And fewer of them have a middleware


### Consumer services

Consumer services are the ones that connect users through mobile and web
interfaces. They are meant to be used for online purchases (ecommerce).
In order to be PCI compliant, EBS has introduced a new authorization
mechanism called IPIN (or internet-PIN). It is meant to be used only for
online transactions. The reason is that PIN should be used when a card
is present, and other means of authorization should be used when card is
not present. In other words, the card itself is a part of the
authorization process we do when we process transactions.

The authorization process
-------------------------

![](media/image1.png){width="5.84375in" height="4.177083333333333in"}

What happens here is the following:

-   We send a request to ebs

-   Ebs process the request / transaction

    -   If the card is ebs hosted card (from ebs), EBS HANDLES THE AUTHORIZATION

    -   If the card is from ebs affiliated bank, EBS DELEGATES the authorization to the bank. Affiliated EBS banks support IPIN encryption

    -   If the card is from other banks, EBS delegates the authorization to the bank. Private banks DON'T support IPIN encryption

-   EBS completes the settlement

The point to takeaway is IPIN is *not compatible* with all banks, while
PIN is *compatible* across all channel's providers.

### QR service

When we say QR, we mean technical terminology and a specific payment
service from EBS. QR is a particular service from EBS that allows for
transactions between EBS banks and private banks. It can be used in
mobile and web to purchase from private banks and all entities

QR is meant to solve that. It allows for seamless transactions between
providers and across banks. But, QR is only limited for online
purchases, fund transfer is still limited to merchants (POS
transactions).

Business case study
===================

There are potentially many case studies and the market is still in need
for innovations. Currently, we have:

-   Merchant certification

-   Linux POS Software and devices

-   Android POS Software

-   Microfinance Software

-   Mobile certification (Cashq)

-   Ecommerce platform
    > ([[store.soluspay.net]{.underline}](http://store.soluspay.net))

-   Web payment
    > ([[web.soluspay.net]{.underline}](http://web.soluspay.net))

-   Telegram bot ([[t.me/cashqbot]{.underline}](http://t.me/cashqbot))

Fund Transfer

The ideal scenario is:

-   Transfer money

-   Transfer money to any bank account

-   Transfer money to cards

-   Transfer money to unbanked sector (through tokens)

-   Agency banking

-   Create account in any noebs compatible app

-   Register new users

Requirements:

-   Agents network

-   POS (card transfer to and from private banks ONLY work through
    > merchant and POS channel)

-   Partnership with a bank (for agency banking and support)

-   Card issuance (cost of card is estimately: 6 cents)

Resources
=========

1.  [[https://github.com/adonese/epayment/blob/master/cash\_flow.md]{.underline}](https://github.com/adonese/epayment/blob/master/cash_flow.md)
    > (Cash flow; an old document)

2.  [[https://box.soluspay.net/cloud/index.php/s/YaDcBGP6CqRwW2f]{.underline}](https://box.soluspay.net/cloud/index.php/s/YaDcBGP6CqRwW2f)
    > (CBOS Presentation)
