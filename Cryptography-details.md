# Crypto
## Key derivation
- pbkdf2

## Encryption/Decryption and authentification
- mode GCM

## Bits
- 256 only

## Tag length (authentication data) 
- 128 only

# Process
## Registration
- A first key, let's call it "CEK" for "Content Encryption Key" is generated, this key will be used to proceed to the key derivation.

`var key = sjcl.misc.pbkdf2(cek, salt, 2000, 256);
`
- Next, the "passphrase" is considered as the "KEK" for "Key Encryption Key", the KEK encrypts the CEK before being stored in the database. 

Therefore, the CEK is encrypted under the KEK and stored in the database, and the KEK is double-hashed in the database. That's why strictly nobody can decrypts the files: because the keys are strongly protected from everyone expect the user itself.

## Connection
- Store the CEK and the KEK locally.

## Encryption & Decryption
- Generation of a random salt:
```javascript
var salt = sjcl.random.randomWords(2); //2*4=16 bytes
```
- Use the CEK and the salt proceed to a key derivation:
```javascript
//Strengthen by factor: 2000
//Key size: 256 bits 
var key = sjcl.misc.pbkdf2(cek, salt, 2000, 256);
var enc = new sjcl.cipher.aes(key);
```
- Encrypt the file:
```javascript
//This is an example, checkout public/js/interface/modules/Encryption.js to see our current implementation
var letsEncrypt = function(chunk, enc){

var iv = sjcl.random.randomWords(4); //4*4=16 bytes
var aDATA = sjcl.random.randomWords(1);
//the chunk have to be a bitsArray
//Tag (authentication data) length: 128
var chunk = sjcl.mode.gcm.encrypt(enc, chunk, iv, aDATA, 128)

var pack = function(chunk, auth_data, initVector, s){
 var chunk = sjcl.codec.base64.fromBits(chunk);
 var auth_data = sjcl.codec.base64.fromBits(auth_data);
 var initVector = sjcl.codec.base64.fromBits(initVector);
 var s = sjcl.codec.base64.fromBits(s);
 var t = chunk+auth_data+initVector+s;
 return t;
}
return pack(chunk, aDATA, iv, salt);}
```


## "Passphrase" change
- The CEK is decrypted locally.
- The user re-defines his passphrase (alias "KEK").
- Once re-defined, the KEK (or "passphrase") encrypts the current CEK.
- The CEK and the KEK are saved to the servers.

## Reset the CEK and the KEK
- All the files/folders are deleted.
- A new CEK is generated.
- The user re-defines its passphrase (or "KEK").