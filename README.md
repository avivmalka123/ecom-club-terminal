# Ecom Club Terminal

A password-gated weekly board of e-commerce stores that are currently running paid
ads on Meta and whose product can be sourced on AliExpress. Two tabs: Israel and the US.

The store data is **not** in this repository in readable form. `payload.enc` is
AES-256-GCM ciphertext; the key is derived in the browser with PBKDF2-SHA256
(250,000 iterations) from the week's password, which is never published here.
Without the password the payload is noise.

Updated every Sunday at 14:00 Israel time, with a new password.
