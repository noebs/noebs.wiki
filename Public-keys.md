## Encryption and public keys in noebs (and EBS)

For each payment request we made, we need to encrypt payment data. In particular we encrypt the PIN and IPIN. PIN is used for POS (or card presents) transactions. Good examples are when you swipe your magentic card onto a merchant terminal, or when you insert it in the ATM. 

## PIN encryption
PIN is encrypted using DES algorithm. To fully understand how this works, you need to understand the DES algorithm. DES algorithm works like this:
- EBS issues a Terminal Master Key `TMK` for each company; or bank
- We request a Working key from EBS, EBS returns an encrypted version of the working key
- We DES decrypt the working key via our Terminal Master Key `TMK`
- We then use the decrypted working key to encrypt the PIN
- In order to encrypt the PIN, we need to calculate what EBS calls a clear PIN block (or PIN block).
- The clear PIN block is calculated as following:
            p1 = [0] + [pin_length] + [pin] + [10*f]
            p2 = [0000] + last_12_digits_of_pan_length-1
            clear PIN Block = p1 XOR p2
- The last step is to encrypt the clear PIN block using the working key, using DES

PIN encryption is pretty straightforward. Note that DES algorithm is largely being depricated and replaced by much modern encryption algorithms.

For a reference implementation and a clear code as to how PIN encryption works for CBOS and EBS please see the following links: <https://github.com/adonese/ta>, you can also check for a wider range of implementation and examples: <https://github.com/adonese/crypto>

## IPIN Encryption
PIN is encrypted using the RSA algorithm. Again, we request a public key from EBS and use the public key to encrypt the IPIN. In particular, we add a UUID to the IPIN and then encrypt the resultant.

You can consult the following links for a reference implementation and a clear code as to how IPIN encryption works for CBOS and EBS: <https://github.com/adonese/crypto>.

----

But the story doesn't stop there! EBS also has another endpoint for IPIN generation API. It follows the same structure as for IPIN encryption and uses the same algorithm (RSA).

### noebs and Cashq keys

To be able to effectively integrate with EBS and noebs, these are the list of the keys developers and programmers are advised to handle:

- IPIN RSA public key 
- IPIN Generation RSA public key
- JWT Authentication code, we use JWT to authenticate our users and users should send a JWT token to the server.

A lot of those APIs are handled in noebs sdk, however, it is the developers responsibility to check when they should call the keys or when and how should they store them.


### EBS key rotation

EBS as far as we know, does not have a key rotation mechanism. We have been using keys for IPIN since 2019 without any errors.

## Practical recommendations

Keys rotation is quite complex to apply in apps without considerable effort. A good and rather simple strategy we have been following in noebs is to always generate a new token. It affects the user experience, but it ensures a higher successful rate for transactions. But this is what we have tried so far:

- Currently, we request a new publick key upon `onCreate` method of the `MainActivity` class. We make the request in a different thread to avoid blocking the main thread (the UI thread). The user will still get to navigate through the app, and realistically speaking: it takes less than a second to generate a new key, while our user will at least need 5 seconds to perform a transaction.
- JWT authentication. Elephant in the room. This is really our longest running issue. Simply put, there's no deterministic way of refreshing JWT token. It is subject to many parameters:
    - low-power mode in android devices (e.g. battery saving mode) will stop many background processes, including ours. That can be solved by advising the user to turn-off battery optimization for the specific app; but still..
    - the trivial solution is whenever the token is expired, we loggout the user and ask them to login again. It is the safest bet, but it hurts the user experience.
- Our current proposal (not implemented yet) is to use Biometric authentication in combination with Android's Keystore to secure the keys.