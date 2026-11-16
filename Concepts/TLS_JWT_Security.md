# TLS, JWT and Security Notes (System Design interviews)

**Abbreviations**
- **AES:** Advanced Encryption Standard: the symmetric cipher for all data after the handshake
- **CA:** Certificate Authority: a trusted org that signs certificates (Let's Encrypt)
- **CSRF:** Cross-Site Request Forgery: another site triggers requests with your cookies
- **ECDHE:** Elliptic Curve Diffie–Hellman Ephemeral: the TLS 1.3 key exchange (compute the key, never send it)
- **JWKS:** JSON Web Key Set: the URL where the auth server publishes its public keys
- **JWT:** JSON Web Token: a signed identity token (section 2)
- **LB:** load balancer
- **MFA:** Multi-Factor Authentication: 2+ proofs: know (PIN) + have (phone) + are (finger)
- **MITM:** Man-In-The-Middle: an attacker sitting between client and server
- **mTLS:** mutual TLS: **both** sides show a certificate (services, NPCI)
- **NPCI:** National Payments Corporation of India: runs UPI
- **OAuth2:** Open Authorization 2.0: the standard for delegated access tokens
- **OTP:** one-time password
- **PEM:** Privacy-Enhanced Mail: the text format for key and certificate files
- **RSA:** Rivest–Shamir–Adleman (inventors): the asymmetric algorithm for signatures and the old key exchange
- **RTT:** Round-Trip Time: one message there + the reply back; TLS 1.3 = 1 RTT
- **SHA:** Secure Hash Algorithm: SHA-256 / SHA-384 fingerprints
- **SSL:** Secure Sockets Layer: TLS's old, insecure predecessor; the name stuck
- **TLS:** Transport Layer Security
- **UPI:** Unified Payments Interface: India's real-time payment system

TLS (Transport Layer Security), JWT (JSON Web Token) authentication and refresh tokens. Related: `networking.md` (HTTP headers = section 7, API styles = section 8, load balancers = section 11).

## Contents

TLS (Transport Layer Security):

- 1.1 Core definitions: one stop for what each term is + where it is used
- 1.2 Symmetric vs asymmetric (important): two kinds of encryption, why TLS needs both, cipher suite
- 1.3 Hashing and password storage (important): SHA-256, salt, bcrypt
- 1.4 Digital signature (important): sign / verify, who signs what
- 1.5 Signature vs encryption: small-number example, FAQs
- 1.6 TLS at a glance: what it is, 3 guarantees, TLS vs HTTPS
- 1.7 The TLS handshake (important): client + server steps in plain words
- 1.8 Login: password and storage (important): how it travels, what the DB stores, salt, how it is matched
- 1.9 Is password-in-TLS enough?: gaps, what banks add, passwordless
- 1.10 TLS FAQs (important): lifecycle, key renewal, who terminates TLS
- 1.11 Reference: root CAs, key formats, Base64

Authentication, JWT and refresh tokens:

- 2.1 Authorization header + JWT (important): what a JWT is: structure, signing, pros / cons
- 2.2 JWT payload: claims and where each value comes from
- 2.3 Refresh token (important): why it exists, where both tokens are stored, silent re-auth, rotation
- 2.4 How a JWT is issued (important): signup vs sign-in, who builds the claims
- 2.5 How a JWT is validated (important): gateway checks, 401 vs 403, authn vs authz, full picture
- 2.6 End-to-end example: Asha signs up, pays, token expires, signs in again

## Cheat sheet

- TLS = encryption + authentication + integrity between client and server; the "S" in HTTPS; sits between TCP and HTTP (1.6).
- Handshake: asymmetric crypto + the server's **certificate** → both sides derive the same **symmetric** session key → fast AES for data (1.7).
- Certificate = domain + public key + CA signature. Trusted because every device ships a trust store of root CAs (1.1, 1.7).
- TLS 1.3 = 1 round trip (1.2 = 2). Runs automatically when the HTTP client opens a connection; keep-alive reuses it (1.10).
- Session key lives as long as the connection. Certificate lives months (Let's Encrypt ~90 days) (1.10).
- TLS terminates at the LB / API Gateway; inside: plain HTTP (trusted network) or mTLS (zero-trust) (1.10).
- **Encryption** hides data (public key locks, private key unlocks). **Signature** proves who sent it + not changed (private key signs, public key checks): the data stays readable. Sharing a public key is safe (1.4, 1.5).
- **Hash** (SHA-256) = public, fixed, one-way fingerprint. Passwords: slow + salted hash (bcrypt / Argon2), never plain (1.3).
- Login: password travels plain **inside** TLS → gateway decrypts → Auth Service compares bcrypt hash → signs a JWT. Payment apps add: app-level encryption of password / PIN, certificate pinning, a second factor (OTP / device) (1.8, 1.9).
- JWT = header.payload.signature, **signed** not encrypted → no secrets in it. RS256: auth server signs, everyone verifies (2.1).
- Only the auth server issues JWTs; every claim comes from the server (DB, clock, config), never the client (2.2, 2.4).
- Access token short (5–15 min, stateless) + refresh token long (stored, revocable, rotated) → revocable sessions (2.3).
- Gateway validates the JWT (signature, exp, iss/aud) → 401 / forward identity; services authorize. 401 ≠ 403 (2.5).
- **Risk:** you can't revoke a JWT before exp (use short expiry or a Redis blocklist). Base64 is **not** encryption (2.1, 1.11).

---

## 1. TLS (Transport Layer Security)

### 1.1 Core definitions: one stop for what each term is + where it is used

A. Encryption and keys:
- **Plaintext / ciphertext:** readable data (the request body) / the same data scrambled, useless without the key.
  - Used in: the network carries only ciphertext; plaintext lives on the phone and inside our servers.
- **Cipher:** the public recipe (algorithm) that scrambles and unscrambles data using a secret key, e.g. AES.
  - Used in: every HTTPS connection; encrypting data at rest in databases and S3.
- **Cipher suite:** the algorithms both sides agree on (key exchange + signature + encryption + hash); the server picks.
  - Used in: the first two handshake messages; breakdown in 1.2.
- **Encryption:** turning plaintext into ciphertext so only the holder of the right key can read it (secrecy).
  - Used in: TLS on every call; app-level encryption of passwords / UPI PIN; data at rest.
- **Decryption:** the reverse: ciphertext + the right key → plaintext again.
  - Used in: the API Gateway after TLS; the payer's bank decrypting the UPI PIN.
- **Symmetric encryption:** **one** shared key locks and unlocks (AES); very fast, but both sides need the same key first.
  - Used in: all data after the TLS handshake (every request and response).
- **Asymmetric encryption:** a key **pair** (what the public key locks, only the private key unlocks); ~1000× slower (RSA, ECDHE).
  - Used in: the TLS handshake, certificates and digital signatures.
- **Public / private key:** public is shared and harmless if copied; private never leaves its owner, unlocks + signs.
  - Used in: public key in the certificate; private key on the server, Auth Service, NPCI, phone chip.
- **Session key:** the symmetric key both sides compute in the handshake; never sent, deleted when the connection closes.
  - Used in: encrypting every request and response on that one connection.
- **Key exchange (ECDHE):** how two strangers end up with the same secret without sending it, by mixing temporary key pairs.
  - Used in: step 4 of the TLS 1.3 handshake (1.7), to create the session key.
- **Forward secrecy:** handshake keys are deleted after use, so a server key leaked later can't decrypt old traffic.
  - Used in: TLS 1.3 always (the old TLS 1.2 RSA key exchange lacked it).

B. Hashing:
- **Hash:** turns any data into a short fixed-size fingerprint; a tiny change → a new output; can't be reversed. E.g. SHA-256.
  - Used in: signatures, file checksums, password storage, idempotency body check.
- **SHA-256:** the most common hash function; 256-bit output = 64 hex characters.
  - Used in: TLS, certificates, JWT signatures, every digital signature.
- **Salt + bcrypt / Argon2:** passwords are stored as hash(password + salt): random per-user salt, deliberately slow hash.
  - Used in: the Users table, checked at POST /login (1.8).

C. Signature and trust:
- **TLS:** the protocol that encrypts and authenticates a connection between client and server, sitting between TCP and HTTP.
  - Used in: every API call; also database, Kafka and email connections (1.6).
- **HTTPS:** HTTP sent through a TLS connection (the same requests and responses, but encrypted on the wire).
  - Used in: the app talking to api.gpay.com.
- **mTLS (mutual TLS):** TLS verifies only the server; in mTLS the client **also** shows a certificate, so both are verified.
  - Used in: service-to-service calls inside our network; our server ↔ NPCI.
- **Digital signature:** proof attached to a message of who created it and that it wasn't changed; the message stays readable.
  - Used in: JWTs, TLS certificates, the handshake, NPCI's X-Signature callback header.
- **Signing:** creating a signature (hash the message, then turn that hash into the signature with the **private** key using math operations).
  - Used in: the Auth Service signs JWTs; NPCI signs callbacks; a CA signs certificates.
- **Certificate:** the server's digital passport (domain name + public key + validity dates + a CA's signature).
  - Used in: the server sends it in every TLS handshake.
- **CA (Certificate Authority):** a trusted organisation that checks you own a domain, then signs your certificate.
  - Used in: Let's Encrypt, DigiCert and Amazon's CA sign most HTTPS certificates.
- **Trust store:** the list of root CA public keys pre-installed on every device; the one thing pre-shared with no setup.
  - Used in: the client checks every server certificate against it.

Signing, with the private key d:
```
message       = "pay 100"
hash          = SHA-256("pay 100") → (shrunk here to) 4
signature     = hash^d mod n = 4^7 mod 33 = 16384 mod 33 = 16
send:  "pay 100"  +  signature 16
```

Example certificate:
```
CERTIFICATE for api.gpay.com
  domain name:          api.gpay.com
  server's PUBLIC key:  9f3a…c71          ← the matching private key stays on the server
  valid from / to:      Jan 2026 – Apr 2026
  issued by:            Let's Encrypt (the CA)
  CA's signature:       a8e1…02d          ← explained in the CA entry above
```

### 1.2 Symmetric vs asymmetric encryption (important)

**What:** two ways to encrypt. TLS uses **both**, each for a different job.

|              | Asymmetric                                   | Symmetric                               |
|--------------|----------------------------------------------|-----------------------------------------|
| Keys         | a pair: public + private                     | **one** shared "session key"            |
| How it works | public locks, only private unlocks           | the same key locks and unlocks          |
| Speed        | slow (~1000× slower)                         | fast                                    |
| Algorithms   | RSA, ECDHE                                   | AES, ChaCha20                           |
| Used for     | the **handshake** (key agreement + identity) | the **data** (every request / response) |
| Weak spot    | too slow for bulk data                       | both sides need the **same** key first  |

Why TLS needs both:
- Symmetric is fast, but two strangers can't safely swap the shared key in the open.
- Asymmetric solves exactly that, but is far too slow for bulk data.
- So asymmetric sets up the key once; symmetric does the heavy lifting.

**Cipher suite** = the list of algorithms both sides agree to use (the client offers a list, the server picks one):
```
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
     │     │        │              │
     │     │        │              └ hash / integrity (SHA-384)
     │     │        └ bulk data encryption (AES-256-GCM) = the SYMMETRIC cipher
     │     └ authentication (RSA — server proves identity via its certificate)
     └ key exchange (ECDHE — how both sides agree on the shared symmetric key)
```

- TLS 1.3 names are shorter (TLS_AES_128_GCM_SHA256): the key exchange is always ECDHE, so it isn't listed.

**Q:** Can't a hacker steal the public key being shared?

**A:** Yes, and that's fine: it's public by design. With it they can only lock a message for you or check your signatures. The real danger is a **swapped** key: an attacker in the middle sends **their** public key and pretends to be api.gpay.com. Fix = certificates signed by a CA + certificate pinning in apps (see 1.7).

### 1.3 Hashing and password storage (important)

**Hash function** = turns **any** data into a short, fixed-size fingerprint.
- A **public**, fixed, published algorithm: not random, not secret. Server, client and attacker all get the same result.
- Both sides know which one to use because the message names it (a JWT header says `"alg": "RS256"` = RSA + SHA-256).

4 properties:
1. Same input → same output, always, on any machine.
2. A tiny change → a completely different output:
```
"pay 100 to u_7"  → 3f9a…c21
"pay 900 to u_7"  → a07e…5bd     ← totally different
```

3. One-way: you can't get the message back from the hash.
4. Fixed size: a 1-word message or a 1 GB file → the same length output.

**SHA-256** = the most common hash function. Output = 256 bits = 64 hex characters. (SHA-384 = a longer version.)
- Used in: TLS (handshake + integrity), JWT signatures, signatures in general, file checksums, Payments idempotency (hash of the request body → same key + different body = 422).
- **Risk of confusion: hash ≠ encryption.** Encrypted data comes back with the key; a hash can **never** be turned back into the data.

**Password hashing (bcrypt / Argon2) + salt:**
- Store hash(password + salt), **never** the password.
- **Salt** = a random value per user, stored next to the hash. Two users with the same password → different hashes → precomputed lookup tables (rainbow tables) don't work.
- **Slow** on purpose (~100 ms per guess) → a leaked DB can't be brute-forced at billions of guesses per second.
- **Risk:** plain SHA-256 is far too **fast** for passwords → always bcrypt / Argon2 / scrypt.

### 1.4 Digital signature (important)

A digital signature is a proof attached to a message. It shows two things: the message came from the owner of a specific private key, and nobody changed it after it was signed. It is tied to the exact content of the message. Signing is the act of creating that proof.

Signing (the sender, with their private key):
1. Run the message through a hash (SHA-256) to get a short fingerprint.
2. Use the private key to turn that fingerprint into a number. That number is the signature.
3. Send the message and the signature together. The message stays plain and readable.

Verifying (anyone, with the public key):
1. Hash the received message yourself.
2. Use the sender's public key to check that the signature matches this hash.
3. Match → it's from the private-key owner and unchanged. No match → reject.

**Who:** not "server" or "client": it depends on who owns the private key.
- **Signer** = whoever owns a private key and wants to prove "this came from me".
- **Verifier** = whoever receives it and holds the matching public key.
- A signature does **not** hide the message: it stays readable. Hiding is encryption's job (TLS).

The same steps, in every direction:

| Where           | Signs (private key)     | Verifies (public) | What it proves                       |
|-----------------|-------------------------|-------------------|--------------------------------------|
| TLS certificate | CA (and the server)     | app / browser     | "this is the real server"            |
| JWT (RS256)     | Auth Service            | API Gateway       | "Auth Service issued this for u_42"  |
| NPCI callback   | NPCI                    | our server        | "this SUCCESS really came from NPCI" |
| Device request  | phone app (secure chip) | our server        | "sent from u_42's registered phone"  |

### 1.5 Signature vs encryption: example and FAQs

|                     | Encryption                   | Signature                            |
|---------------------|------------------------------|--------------------------------------|
| Question it answers | "Can anyone else read this?" | "Who sent this, and was it changed?" |
| Content hidden?     | Yes                          | **No**: readable by all              |
| Private key used to | unlock (decrypt)             | create the signature                 |
| Public key used to  | lock (encrypt)               | check the signature                  |
| Example             | AES on HTTPS traffic         | JWT, certificate, NPCI X-Signature   |

- The **public** key can only **lock** or **check** → harmless to share. The **private** key **unlocks** and **signs** → must stay secret.

The math with tiny numbers (mod = the remainder after dividing, e.g. 10 mod 3 = 1):
```
Keys (made once by the signer):  shared number n = 33,  PUBLIC key = 3 (everyone),  PRIVATE key = 7 (secret)
Sign:    message "pay 100" → hash → (pretend) 4
         signature = 4^7 mod 33 = 16384 mod 33 = 16          → send "pay 100" + 16
Verify:  hash the received "pay 100" yourself → 4
         signature^3 mod 33 = 16^3 mod 33 = 4096 mod 33 = 4  → 4 == 4 → genuine and unchanged
Attack:  attacker changes it to "pay 900" (hash = 5), keeps signature 16
         receiver: hash = 5, but 16^3 mod 33 = 4 → 5 ≠ 4 → reject
         A valid signature for 5 needs the private key 7 (5^7 mod 33 = 14).
```

- Real keys are ~617 digits → working out the private key from the public one takes longer than the age of the universe.
- The whole trick: the **private** key creates a number only it could create; the **public** key lets anyone check it, not create it.

**Q:** If a signed message is plain text, won't people read the crucial details?

**A:** A signature never hides anything: hiding is TLS's job. The signed message travels **inside** the TLS tunnel: outsiders see only encrypted garbage; the receiver reads it after TLS decrypts and trusts it via the signature. TLS = nobody else can **read** it. Signature = nobody could **fake** or **change** it. Rule: never put secrets in a signed-only message (a JWT carries the userId, never a password).

### 1.6 TLS at a glance

**What:** the protocol that encrypts and authenticates data between a client and a server. It is the "S" in HTTPS. (SSL is its old name; everyone uses TLS now.)

What it gives you, 3 guarantees:
1. **Encryption:** snoopers on the network can't read the data (privacy).
2. **Authentication:** the client verifies it is talking to the real server (via the server's **certificate**).
3. **Integrity:** data can't be secretly changed in transit (tamper detection).

TLS vs HTTPS:
- **HTTP** = the format of requests and responses (POST /amount/transfer, headers, body). On its own it travels as **readable** text → anyone on the Wi-Fi, at the ISP or on a router can read the JWT + amount.
- **TLS** = a security layer underneath: sets up a secure connection (handshake), then encrypts **everything** sent through it.
- **HTTPS** = HTTP sent through a TLS connection. The same requests, encrypted on the wire.
- TLS is not only for HTTP: Postgres (SSL mode), Kafka, email, gRPC, mTLS between services.

Where it sits, between the application protocol and TCP:
```
Application    HTTP / WebSocket / chat messages
     ↓
TLS            encrypts / decrypts            ← here
     ↓
TCP            reliable delivery
     ↓
IP / network
```

The 30-second version:
1. Client and server open a TCP connection.
2. **Handshake:** the server proves who it is (certificate) and both sides agree on a secret key.
3. Everything after that is encrypted with that key (fast).

**Interview one-liner:** "TLS encrypts and authenticates data between client and server, sitting between TCP and the app. In a handshake the server proves its identity with a certificate and both sides derive a shared key; after that all data is encrypted with it."

### 1.7 The TLS handshake: client and server (important)

**Goal:** before any data is sent, (1) the client confirms it's the **real** server, and (2) both get the **same** secret key without ever sending it.

Before it starts:
- **Client has:** a list of trusted CAs (their public keys), pre-installed on every phone / laptop.
- **Server has:** a certificate (its domain + public key, signed by a CA) + a private key that is never shared.

The 3 things that prove the server is real:
1. **Certificate:** a file the server sends: domain name + the server's **public** key + validity dates + issuer + the CA signature. It claims one thing: "this public key belongs to api.gpay.com". It is public, so anyone can copy it.
2. **CA signature:** the CA (Certificate Authority) is a trusted organisation (Let's Encrypt, DigiCert). It does a check, then signs:
   - GPay asks the CA for a certificate. The CA checks that GPay really controls api.gpay.com, for example by asking them to place a specific file on that site.
   - The CA takes the certificate's contents (domain, public key, dates), hashes them, and signs the hash with the CA's own private key.
   - That result is the CA signature, and it is attached to the certificate.
   - How the client checks it: every phone and browser already has a list of CA public keys (the trust store). The client hashes the certificate contents itself and checks the CA signature with the CA's public key. A match means this certificate was really issued by that CA, and nobody changed the domain or the key afterwards.
3. **Server signature:** the server hashes all the handshake messages so far and signs that hash with **its own** private key (the one matching the certificate). The client checks it with the public key taken from the certificate (trusted after the CA check). Proves: the sender really holds the matching private key, so it is the real server and not someone replaying a copied certificate.

- Both are needed: with only the CA signature a copied certificate would pass; with only the server signature the client would have no reason to trust an attacker's own certificate.
- **Risk of confusion:** neither signature creates the session key. They only answer "can I trust this server?" (step 4 creates the key).

Steps:
1. **Client** → "Hello, I want api.gpay.com. These are the ciphers (encryption methods) I support. Here's my temporary public key."
2. **Server** → "Let's use this cipher (e.g. AES-256). Here's my temporary public key + my **certificate** (the CA signature is inside it) + my **server signature**."
3. **Client** checks, in this order:
   - a. CA signature valid, using the CA public key from its trust store? → the certificate is genuine.
   - b. Right domain? Not expired? Not revoked?
   - c. Server signature valid, using the public key from the certificate? → the sender holds the private key.
   - All yes → this is the real server. Any no → stop and show a security warning.
4. **Both** mix their own temporary private key with the other side's public key → both get the **same** session key. The key itself is never sent, so someone watching the network can't get it.
5. From now on, every request and response is encrypted with that session key (fast, symmetric).

Key points:
- Runs once per connection: after TCP, before the first HTTP request. TLS 1.3 = 1 round trip.
- Later calls on the same connection reuse the session key → no new handshake.
- Temporary keys are deleted afterwards → old traffic stays safe even if the server's key leaks later.

**Q:** What is mTLS (mutual TLS)?

**A:** The server **also** asks the client for a certificate → both sides prove who they are. Used service ↔ service and between our server and NPCI.

### 1.8 Login: sending the password and storing it (important)

How the password travels (POST /login):

**Client:**
1. TLS handshake with the server **first** → both sides now hold the same session key.
2. Build the plain message: POST /login {mobile, password}. **No** signature.
3. TLS encrypts it with the session key → sent as HTTPS.

**Server:**
1. The API Gateway decrypts with the **same** session key (TLS termination) → forwards to the Auth Service over mTLS.
2. The Auth Service loads the user's salt + storedHash from the DB → computes bcrypt(password, salt) → compares.
3. Match → builds the JWT {sub: u_42, exp}, **signs** it with its private key → returns it (TLS-encrypted).
4. Every later call carries that JWT → the gateway **verifies** its signature (section 2).

What the DB stores as the password:
- **Never** the password itself: only a salt and the hash of (password + salt). A hash can't be turned back into the password, so a leaked DB or a curious employee doesn't hand over everyone's password.

What a stored row looks like:
```
userId │ mobile      │ salt     │ passwordHash
u_42   │ 98xxxxxx10  │ 7f3a9c…  │ $2b$12$7f3a9c…Kx91      ← looks nothing like "Pass@123"
```

- bcrypt writes the salt into the stored string itself (`$2b$12$<salt><hash>`), so a separate salt column is optional.

**Why a salt, and why one per user:** a salt is a random value, generated separately for each user and stored next to the hash. It isn't secret. What goes wrong without it: two users who pick the same password get the same hash:
```
Asha: "Pass@123" → hash = 9b2e…
Ravi: "Pass@123" → hash = 9b2e…   ← identical
```

With a salt (a different random value for each user):
```
Asha: "Pass@123" + 7f3a… → hash = c81d…
Ravi: "Pass@123" + e04b… → hash = 52fa…   ← different
```

- Precomputed tables no longer work (a separate table would be needed for every salt) and each user must be cracked alone.

How the plain password is matched against hash + salt:
```
SIGNUP   user types "Pass@123"
  1. generate a random salt → 7f3a9c…
  2. bcrypt("Pass@123" + salt) → hash
  3. store salt + hash; the password itself is thrown away
LOGIN    user sends "Pass@123" (inside TLS)
  1. load THIS user's salt + storedHash from the DB
  2. compute bcrypt("Pass@123" + that same salt) → new hash
  3. new hash == storedHash → password correct → issue the JWT; otherwise reject
```

- The server never decrypts anything: it repeats the same calculation and compares results. It works because the same password + the same salt always gives the same hash.
- bcrypt / Argon2 are deliberately slow (~100 ms per hash) → a stolen DB allows only a few guesses per second per machine.

Common mistakes (mine, while learning):
- **Wrong:** "The client signs the login message to say it's trustworthy."
  - Why: signing needs a private key the server already trusts; at login the server doesn't know you yet.
  - **Right:** the **password** itself is the proof. Signatures come **after** login: the Auth Service signs the JWT.
- **Wrong:** "TLS encrypts with the private key the client sent in the handshake."
  - Why: private keys **never** leave their owner; neither side sends one.
  - **Right:** both sides **compute** the same symmetric session key (ECDHE); that key wraps the request.
- **Wrong:** "Compare a SHA-256 hash of the password."
  - **Right:** bcrypt / Argon2 with a per-user salt, slow on purpose (1.3).

### 1.9 Is password-in-TLS enough? What banks and payment apps add

Is "plain password inside TLS" secure enough?
- For most apps, **yes**: Google, Amazon and most websites send the login password exactly this way.
- **Risk, the gaps TLS leaves open:**
  1. Our own servers see the plain password: TLS ends at the gateway, so from there it's plaintext. A careless request log stores it (happened at Facebook 2019, Twitter 2018).
  2. Fake trusted certificate: malware / a corporate proxy installs its own root CA → reads the TLS traffic (MITM).
  3. Infected phone: a keylogger / screen recorder sees the password before TLS even starts.
  4. Leaked password: the user reused it on a hacked site → TLS can't help.

What banks and payment apps add:
- **App-level encryption of the password / PIN** (closes gap 1): the app encrypts it with the bank's **public** key before TLS; only the Auth Service / HSM (hardware security module) can decrypt → the gateway, LB and logs see only encrypted bytes (UPI PIN: the NPCI library encrypts, only the issuing bank decrypts).
- **Certificate pinning** (closes gap 2): the app accepts only the bank's own certificate.
- **Secure keypad + screenshot block** (closes gap 3): a custom on-screen keypad; screen capture blocked (Android FLAG_SECURE).
- **Second factor (MFA)** (closes gap 4): OTP / device binding (SIM + device key) / biometric; the RBI (Reserve Bank of India) requires two factors for payments.
- **Lockout + rate limit** (closes guessing): e.g. 3 wrong tries → locked or delayed.
- **Masking in logs** (closes gap 1): password / PIN fields removed before logging.

**Q:** Why not just hash the password in the app before sending?

**A:** The hash would then work **as** the password: an attacker who steals it just sends the hash. The fix is to **encrypt** with the server's public key, not to hash.

Where it's going, no password on the wire at all:
- **OTP login** (most Indian payment apps): a one-time code, useless after a few minutes.
- **Passkeys (WebAuthn):** the phone keeps a private key and **signs** a challenge from the server; the server stores only the public key → nothing to steal from the DB or the logs. (The signature idea from 1.4, used for login.)

### 1.10 TLS FAQs: who does it, when, key renewal, termination (important)

**Q1:** Which server handles the TCP and TLS handshakes: the backend, the API Gateway, or a dedicated service?

**A:** **No** dedicated service: it's a **role** of whatever component sits at the **edge**.
- **TCP** = the OS kernel of the machine that accepts the connection.
- **TLS** = the TLS-terminating edge component that holds the certificate: CDN (content delivery network) edge, load balancer, reverse proxy (Nginx / Envoy) or API Gateway.
- **Not** the backend, because: TLS crypto costs CPU, certificates are managed in one place, and the edge must read the request to route / authenticate / rate-limit.

**Q2:** Is the handshake a separate call I make, or is it triggered by the first REST call?

**A:** **Automatic** and **implicit**. App code never makes a "handshake call". When fetch() / axios / OkHttp / URLSession hits an https:// host with **no** open connection, the HTTP client opens one, runs the TLS handshake, **then** sends the request.
- The **first** request to a host pays the handshake cost (on top of TCP).
- **Later** requests **reuse** the connection (HTTP keep-alive / HTTP/2 multiplexing) → no new handshake.
- A new connection (idle timeout, new tab, different host) → a new handshake.

**Q3:** The session key must expire at some point. How is it renewed?

**A:** It is **temporary** and tied to the **connection**. It's usually not "renewed": it's **replaced**:
- New connection → new handshake → **new** session key. (The normal case; the old key is thrown away when the connection closes.)
- Long-lived connections (WebSocket, gRPC streams): TLS 1.3 KeyUpdate rotates the keys **in place**, with no reconnect. Servers also recycle connections after some time / data volume.
- Session resumption: the server hands out a **session ticket**; on reconnect the client presents it, skips the full handshake, and still derives a **fresh** key. (0-RTT = data in the first flight; has replay caveats.)
- Don't confuse it with the **certificate**: that lasts months (Let's Encrypt ~90 days) and is renewed by ops / automation, **not** per connection.

**Q4:** Does decryption happen at the API Gateway so the backend servers can read the data?

**A:** **Yes**: TLS is normally **terminated** at the edge (load balancer / API Gateway). It decrypts there so it can read the path + headers, check the JWT (see section 2.5), and route.
```
Client ══TLS══▶ LB / API Gateway ──(plain HTTP or re-encrypted)──▶ Backend services
                  decrypts here
```

Two patterns for the internal hop:
- **TLS termination:** plain HTTP inside the private network → simple and fast, but anyone inside the network can read traffic. OK when the network is trusted.
- **Re-encrypt / mTLS:** encrypted **again** from the gateway to the services (often mutual TLS) → safer; needed for PCI (payment card) / HIPAA (health data) / zero-trust. A service mesh (Istio) automates it.
- Backend services read plaintext either way (from the gateway, or by decrypting themselves).
- **Risk:** past the termination point the password is plaintext → never log the login request body.

Lifecycle summary (login call):
```
Cold start:                         DNS → TCP → TLS handshake (automatic) → POST /login (encrypted) → JWT back
Next API call, same connection:     just the encrypted HTTP request — NO handshake
Connection dropped / idle too long: new handshake (faster with a session ticket)
```

**Interview one-liner:** "The TLS handshake runs automatically when the HTTP client opens a connection, before the first request. The session key lives only as long as that connection; later requests reuse it via keep-alive. TLS terminates at the load balancer / gateway, which decrypts so it can check the JWT and route. Internal hops are plain HTTP in a trusted network, or re-encrypted with mTLS in zero-trust."

### 1.11 Reference: root CAs, key formats, Base64

Example root CAs (in every device's trust store, ~100–200 of them):
- **DigiCert:** a major commercial CA (absorbed VeriSign / Symantec).
- **Let's Encrypt (ISRG Root X1):** free, automated; a huge share of the web.
- GlobalSign, Sectigo (ex-Comodo), GoDaddy, Entrust, IdenTrust, Baltimore CyberTrust.
- Big tech run their own: Amazon Root CA (AWS), Google Trust Services, Apple, Microsoft.
- See them on a Mac: Keychain Access → "System Roots".

Public key (shared openly; goes in the certificate; shorter):
```
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA3f8kZ2p...
...aB9cX2mQ1wE7rT4yU6iO8pA5sD3fG2hJ1kL0zX9cV7bN5m==
-----END PUBLIC KEY-----
```

Private key (**secret**: never leaves the server; longer, holds extra secret values):
```
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQDd...
...kR2bHq8yD4fG2hJ1kL0zX9cV7bN5mQ==
-----END PRIVATE KEY-----
```

SSH key (the same idea, a different format):
```
Public (one line):  ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC7vbq... user@host
Private:            -----BEGIN OPENSSH PRIVATE KEY-----   (a block of base64)
```

**How keys are made:** a keygen algorithm (e.g. RSA) picks two large random primes and derives a linked key pair: what the public key encrypts, only the private key decrypts (and vice versa).
```
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem
```

Structure: keys are really large **numbers**.
- Public = (modulus n, public exponent e ≈ 65537).
- Private = (modulus n, private exponent d) + the secret primes → that's why it's longer.

**Base64:** a way to represent **binary** data as plain **text** using 64 characters: A–Z a–z 0–9 + / (plus "=" padding).
- Every 3 bytes → 4 text characters (~33% bigger).
- Lets binary (keys, certificates, images) travel through text-only channels (PEM files, email, JSON, JWT).
- **Risk:** **not** encryption: freely reversible, anyone can decode it.
- vs base62: base62 drops "+" and "/" to stay URL-safe (→ URL shorteners).

---

## 2. Authentication: JWT and refresh tokens

Authentication vs authorization:
- **Authentication** = "who are you?" (password, valid JWT) → fails with 401. Always comes first.
- **Authorization** = "what may you do?" (ownership, role, limits) → fails with 403.
- The gateway authenticates once; each service authorizes per resource. This section is mostly about authentication.

### 2.1 Authorization header + JWT (JSON Web Token) (important)

**Authorization header** = how the client proves **who** it is on every request:
```
Authorization: <scheme> <credentials>
Bearer <token>             → OAuth2 / JWT (most common; "whoever holds it is the user" → HTTPS only)
Basic <base64(user:pass)>  → simple login, only safe over HTTPS
(API keys usually go in a custom header, e.g. X-API-Key)
```

**JWT (JSON Web Token)** = a compact, **signed** string carrying the user's identity + claims. The server verifies the signature → trusts the contents with **no** DB lookup.

Structure: 3 parts, dot-separated, each base64url-encoded:
```
HEADER . PAYLOAD . SIGNATURE

HEADER    {"alg":"RS256","typ":"JWT"}                          → how it's signed
PAYLOAD   {"sub":"user_42","role":"admin","iat":..,"exp":..}   → claims (sub = user id, exp = expiry)
SIGNATURE sign(base64(header) + "." + base64(payload), KEY)    → tamper-proof seal
```

- Edit the payload (role: admin) → the signature no longer matches → rejected.
- **Risk: signed, not encrypted.** Anyone can base64-decode the payload. Never put passwords / secrets in it.

Signing, HS256 vs RS256:
- **HS256:** 1 shared secret signs **and** verifies → every verifier could also forge tokens.
- **RS256:** the private key signs (auth server **only**), the public key verifies (any service) → prefer for microservices.

- **Gives:** stateless (the gateway / any server verifies, no session store), scales horizontally, no DB hit per request.
- **Risk:** can't revoke before `exp`, bigger than a session id, a stolen token = a stolen identity until expiry.

### 2.2 JWT payload: what's inside + where each value comes from

Payload claims:

| Claim | Meaning                           | Comes from            |
|-------|-----------------------------------|-----------------------|
| sub   | subject = user id                 | DB                    |
| iat   | issued at                         | server clock          |
| exp   | expiry (e.g. now + 15 min)        | server clock + config |
| iss   | issuer (auth.myapp.com)           | server config         |
| aud   | audience (api.myapp.com)          | server config         |
| jti   | unique token id (revocation list) | server-generated      |
| role  | custom: roles / permissions       | DB                    |

**Who fills them:** **every** value is built by the **server** (its DB, its clock, its config); the client never picks a claim (2.4).

Rules:
- Keep it **small**: it rides on **every** request; include only what services need to authorize.
- **No** secrets: the payload is readable by anyone (signed, not encrypted).
- Role changes are **stale** until `exp` → one more reason for short expiry.

### 2.3 Refresh token: why it exists, how re-auth works (important)

**Problem:** a JWT can't be revoked → it must be **short-lived** (5–15 min). But users can't re-type a password every 15 min. **Fix:** two tokens.

|           | Access token (JWT)            | Refresh token                                         |
|-----------|-------------------------------|-------------------------------------------------------|
| Purpose   | prove identity on every call  | get a **new** access token                            |
| Lifetime  | short (5–15 min)              | long (days–weeks)                                     |
| Sent to   | every API / gateway call      | **only** the auth service                             |
| Format    | signed JWT (stateless verify) | opaque random string, stored in the auth DB as a hash |
| Revocable | no (waits for exp)            | **yes** (delete the DB row)                           |

Where the tokens are stored:
- **Access token (JWT):** app only: kept in memory and sent on every call. The server stores **nothing** (the signature is enough).
- **Refresh token, app side:** the **raw** token, in the Keychain / Keystore (it must send it to POST /refresh).
- **Refresh token, server side:** only a **hash** of it (+ userId, deviceId, expiry, revoked flag) → a leaked DB gives no usable tokens, and a row can be revoked. This is the only token the server stores.

Which token goes where:
- **All** normal REST calls (GET /feed, POST /message, ...) carry **only** the access token (JWT): `Authorization: Bearer <JWT>` → Gateway → backend services.
- The **refresh** token is **never** sent on normal calls: only to the auth service, on POST /refresh (and logout).
- **Why:** the JWT is exposed on every request but is short-lived; the refresh token is long-lived, so it is sent rarely and to **one** place. Backend services never need it.

Re-auth flow (silent; the user never notices):
1. The access token expires → the gateway returns 401.
2. The client interceptor catches the 401 → POST /refresh (refresh token) to the Auth Service.
3. The Auth Service checks the token: exists, not revoked, not expired → returns a **new** access JWT (+ a new refresh token).
4. The client retries the original request with the new JWT.

- Many apps refresh proactively just before `exp` → saves the failed call.
- **Refresh token also expired** → silent re-auth is impossible → the user logs in again. ("Stay logged in 30 days" = the refresh token lifetime.)
- **Refresh token rotation:** issue a **new** refresh token on every refresh, and invalidate the old one. An old one reused = a theft signal → revoke the whole token family, force re-login.

What this buys:
- Logout / ban → delete the refresh tokens → access gone within ≤15 min, and the gateway stays stateless.
- A stolen access token → useful for minutes only.
- A stolen refresh token → worse (rare, powerful) → store it in an HttpOnly cookie / Keychain / Keystore, and rotate it.

Risks:
- **Browser storage:** localStorage = exposed to XSS (cross-site scripting); an HttpOnly cookie = exposed to CSRF (know the trade-off).
- **WebSocket handshake** can't set custom headers from a browser → the token goes in the query string or the first message (matters for the WhatsApp design).
- **Need instant revocation of access tokens?** Keep a blocklist of token ids in Redis (adds back a bit of state).

### 2.4 How a JWT is issued: signup and sign-in (important)

**Who issues it:** **only** a **server** issues it, never a client library (a client could forge any user). The signing key never leaves the auth server. **Issuer** = the Auth Service: your own (POST /login) or managed (Auth0, Firebase Auth, Cognito, Okta, Keycloak, Google sign-in).

When it is given:
```
FIRST SIGNUP     verify the mobile → server creates userId → store salt + hash (1.8) → sign a JWT → return it
                 (+ a refresh token). The user is logged in at once, no separate sign-in.
LATER SIGN-IN    password check passes → look up the SAME userId → sign a NEW JWT (new exp, same sub) → return it.
TOKEN EXPIRED    the app sends its refresh token to POST /refresh → a new JWT, no password needed (2.3).
```

- Every JWT is brand new; the userId inside never changes. The user is identified by "sub", not by the token itself.

**What the client sends: only credentials, nothing for the payload.** `POST /login { "email": "asha@example.com", "password": "••••••" }`. The client **never** picks a claim. If it could, a user would send "role":"admin" and get it signed.

How the server generates it (signup / sign-in):
1. **Authenticate** → find the user by email, compare the password vs the stored hash (bcrypt / argon2).
2. **Load user facts** from its **own** DB → user id, role / permissions, tenant / org.
3. **Build claims** → identity from the DB + times from the server clock + iss / aud from config.
4. **Sign** → sign(base64url(header) + "." + base64url(payload), private key).
5. **Return** → the access JWT + a refresh token in the response.

- "Sign in with Google" (OAuth2 / OIDC, OpenID Connect): the user authenticates with Google's auth server; your backend verifies Google's signature, and often then issues its own token.

**Interview one-liner:** "The client only sends credentials. The auth service verifies them, builds the claims itself from its user DB and its own clock (sub, role, exp, iss), and signs with its private key; the client can't influence the payload, so the signature proves the claims are trustworthy."

### 2.5 How a JWT is validated (important)

How it is validated (at the API Gateway, with no network call):
1. Split the token on "." → header, payload, signature.
2. Pick the Auth Service **public** key (by the "kid" in the header, cached from the JWKS URL).
3. Hash header + payload and check the signature against it → proves nobody edited the token.
4. Check the claims: exp not passed, iss = our auth service, aud = our API.
5. Decode the payload → read "sub" → the userId. Forward it as X-User-Id; services trust it.

- Any check fails → 401, and the request stops at the gateway.
- A user can't change "sub" to someone else's id: any edit breaks the signature, and only the Auth Service can sign (2.1).

The full picture, login once, then every call:
```
Client            Auth Service           API GATEWAY                 Backend Services
  │ POST /login          │                      │                             │
  │ (user + pass)        │                      │                             │
  │────────────────────▶ │ verify password      │                             │
  │                      │ vs DB                │                             │
  │                      │ SIGN JWT with        │                             │
  │                      │ private key          │                             │
  │ ◀─ access JWT +      │                      │                             │
  │    refresh token ────│                      │                             │
  │                                             │                             │
  │ GET /feed                                   │                             │
  │ Authorization: Bearer <JWT>                 │                             │
  │───────────────────────────────────────────▶ │ JWT CHECKED HERE:           │
  │                                             │   • signature (public key)  │
  │                                             │   • exp / iss / aud         │
  │                                             │   • bad token → 401, STOP   │
  │                                             │ forward + X-User-Id,        │
  │                                             │ X-Roles (identity only)     │
  │                                             │───────────────────────────▶ │ trust gateway,
  │                                             │                             │ no signature check;
  │ ◀────────────────────────────────────────── │ ◀────────────────────────── │ authorize per resource
                                                (services reachable ONLY via gateway)
```

- **Issue** = the auth service **only**. **Verify** = the gateway / any service (public key). Credentials never touch downstream services.
- **Failure codes:** 401 = not authenticated (bad / expired token), 403 = known user, no permission.
- The gateway only authenticates ("is this token valid?"); each service then authorizes ("may this user edit post 123?") using the user id + roles from the token.
- Services trust X-User-Id only if they are reachable **only** through the gateway (private network / mTLS). Zero-trust alternative: each service re-verifies the JWT itself with the **public** key (RS256): safer, more code.

**Interview one-liner:** "The gateway validates the JWT with the Auth Service's public key and the expiry, reads 'sub', and forwards the userId: no DB call, so nothing about access tokens is stored on the server."

### 2.6 End-to-end example: Asha signs up and pays

The timeline:
```
10:00     POST /signup  {mobile, password}
            Auth Service: creates userId u_42, stores salt + bcrypt hash, signs
            JWT payload {"sub":"u_42", "iat":10:00, "exp":10:15} with its PRIVATE key → returns JWT + refresh token.
10:05     POST /amount/transfer   Authorization: Bearer <JWT>
            Gateway: signature valid (Auth Service PUBLIC key), not expired → reads sub = u_42
            → forwards X-User-Id: u_42 → Transaction Service uses u_42 as the payer. No DB call.
10:20     same call again → JWT expired → gateway returns 401
            App: POST /refresh with the refresh token → new JWT {"sub":"u_42", "exp":10:35} → retries the call (succeeds).
Next day  refresh token expired or revoked → app asks for the password / one-time code
            → POST /login → password matches the stored hash → NEW JWT, still "sub":"u_42".
```

**Interview one-liner:** "The Auth Service signs a JWT with the userId in 'sub' at signup and at every sign-in; the app keeps it and sends it on each call. The gateway validates it with the public key and the expiry, reads 'sub' and forwards the userId. The server stores no access tokens, only refresh-token hashes."
