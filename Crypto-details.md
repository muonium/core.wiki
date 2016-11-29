# Crypto
## Key derivation
- pbkdf2

## Encryption/Decryption and authentification
- mode GCM

## Bits
- 256 only

# Process
## Registration
- A first key, let's call it "CEK" for "Content Encryption Key" is generated, this key will be used to encrypt the file.
- Next, the "passphrase" is considered as the "KEK" for "Key Encryption Key", the KEK encrypts the CEK before being stored in the database. 

Therefore, the CEK is encrypted stored in the database, and the KEK is double-hashed in the database. That's why strictly nobody can decrypt the files: because the keys are strongly protected from everyone expect the user itself.

## Connection
- The KEK is got from the database, and base64 encoded stored in a cookie. We encode the KEK