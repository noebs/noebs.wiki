## Tokenization

Is the process of generating alternative, non related data to replace PAN. So that the pan won't be used online to make transactions. Tokenization can be thought of as delegating the security to the pan vault in the provider's servers, as oppose of allowing the user to directly use their pans.

We cannot tokenize key authentication data such as magcard info, cvv, pin.


Tokenization process in openpay effectively store:

- PAN
- PIN
- ExpDate

And other relevant info to the customer. Relevant info as in unique info that is associated to this customer. We can get back to this later under Anti Fraud module.


Fraud module

Effectively we want to ensure that the transaction that made by this customer is actually originated from them.

We can go all fancy about it, but for simplification, we want these stuff:

- Mobile clients (or more clear, android app)
- Web clients:
	- web.soluspay.net
	- pay.noebs.dev
	- t.me/cashqbot

Mobile app is the most secure on of them all. It is like their email address. Also in mobile app they are limited to the scope of transactions they can commit. We can enforce a ceiling on the maximum amount per unsafe transactions. Unsafe transactions like card transfer or account transfer.

Web.soluspay.net is quite similar to mobile as we can only risk unsafe transactions, which again we can enforce too.

Currently, we explicitly ask card holders to submit their: `pan`, `ipin`, `expDate` per each transaction. We neither store card info, nor do we allow our merchants to store it too. On the surface it might seem to be a good security practice, but it could be the opposite. [In some cases it more secure to *not* enter PIN than entering it](https://github.com/adonese/visa#how-noebs-works). We cannot allow storefronts and ecommerce to store card holder info. It is a bad UX to ask the user every time to submit their card holder info after each purchasing.

Tokenization can help us in that the merchant (or biller ID) won't be able to store card info, and they can only ever use its token.


### For discussions

- Should tokenization be global? E.g., can another merchant (biller) use the same token? This can also be related to our new anti-fraud system.
- Tokenization will open doors for subscription and other exciting payment features
+ a customer can see in their profile *all* of the places where they subscribed
+ a customer can opt to remove a subscription
+ tokenization can also be a way to further abstract away the card holder info and totally replace it with another identity. For example, it can be exactly like paypal and user can have multiple cards from their account.