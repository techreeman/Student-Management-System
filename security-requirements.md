# Online Learning Security Requirements

| Risk | Requirement or measure |
| --- | --- |
| Someone obtains stored passwords after a database leak | Store only salted password hashes using a suitable password-hashing algorithm such as Argon2id. Never store plaintext passwords. |
| A student changes a URL to access another student's records | Check the authenticated user's role and record ownership on the server for every protected request. Deny access when the user is not authorized. |
| An attacker submits many login attempts | Rate-limit failed login attempts and log repeated failures without recording passwords. |
