## Encryption
* Symmetric encryption means both the sender and recipient use the same key to encrypt/decrypt data
  * Fast but...
  * How can a sender safely send a recipient the key? If an attacker gets the key, they can access the encrypted data
* Asymmetric encryption means data is encrypted/decrypted with a key pair, one private and one public.
  * The public key can be known by anyone while the private key is only known by the owner
  * Any message encrypted with the public key can only be decrypted by the matching private key, and vice-versa
  * This takes longer then symmetric encryption
  * But it provides authenticity... if the message is decrypted using a private key that only a recipient has, the sender knows it is them
## TLS
Because asymmetric encryption is too slow and symmetric encryption needs more security for key exchanges, TLS is a combination of both.

TLS uses asymmetric encryption to initiate a tunnel/session and then, within the secured tunnel, send a sole symmetric key to encrypt and decrypt any further data.

1. Server sends a copy of its asymmetric public key (with a digital certificate from a CA)
2. Client encrypts symmetric session key with the asymmetric public key, then sends to server
3. Server decrypts the encrypted session key using its asymmetric private key 
4. Server and client now encrypt and decrypt all data with the symmetric session key ALONE, and NOT using the asymmetric keys to encrypt any further communications

## Certificate Authorities
With TLS, a client communicating with a server needs to know the trustworthiness of a site. This is done by correlating the owner of public key with a digital certificate issued by a Certificate Authority. Thus the client knows to trust the server or site.

A CA is a trusted third party which asserts the authenticity of the public key and thus the site. Now clients know the server can be trusted with their data.

#### Sources
* https://www.internetsociety.org/deploy360/tls/basics/#:~:text=TLS%20Basics,card%20numbers%2C%20and%20personal%20correspondence
* https://www.techtarget.com/searchsecurity/definition/certificate-authority