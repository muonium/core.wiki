# Cryptography keys management
## CEK - Content Encryption Key
- Use the CEK only to proceed to a key derivation, don't use it to encrypt something
- Must be encrypted before being stored at the server-side
- Must be stored during only one session, cannot be permanently stored in plaintext anywhere 

## Passphrase - KEK - Key Encryption Key
- Use the KEK only to encrypt and decrypt the CEK
- Must not be sent to the servers
- Must be stored during only one session, cannot be permanently stored in plaintext anywhere 