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

Therefore, the CEK is encrypted stored in the database, and the KEK is double-hashed in the database. That's why strictly nobody can decrypts the files: because the keys are strongly protected from everyone expect the user itself.

## Connection
- The KEK is got from the database, and base64 encoded stored in a cookie. 
- The CEK is got from the database, decrypted and base64 encoded stored in a cookie.

## Encryption Decryption
- The file is base64 encoded to do not create any incompatibility bug with SJCL.
- The CEK is internally decoded in a variable in the decryption function; the CEK encrypts the file.
- Once encrypted by the CEK, the file is sent to the servers.

## "Passphrase" change
- The CEK is got, decrypted and base64 encoded ine a cookie.
- The user re-defines its passphrase (alias "KEK").
- Once re-defined, the KEK (or "passphrase") encrypts the CEK.
- The CEK and the KEK are save to the servers.

## Reset the CEK and the KEK
- All the files/folders are deleted.
- A new CEK is generated.
- The user re-defines its passphrase (or "KEK").

We encode the KEK and the CEK before storing them in a cookie because virus can read the cookies. But some don't know decode a base64 encoded content. But honestly, that really don't change anything.