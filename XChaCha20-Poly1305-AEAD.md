## Technical Details
| Parameter | Value |
| ----------|--------|
|Encryption Algorithm|XChaCha20|
|Authentication Algorithm|Poly1305-MAC|
|Key Size   |32 bytes|
|Nonce Size|24 bytes|
|Max Message Size|2^64-1 bytes|

## Description
The `XChaChaAeadCipher` class wraps the `crypto_aead_xchacha20poly1305_ietf_*` functions provided in libsodium. The following description of the algorithm is taken from the [libsodium documentation](https://download.libsodium.org/doc/secret-key_cryptography/xchacha20-poly1305_construction.html):

> The XChaCha20-Poly1305 construction can safely encrypt a practically unlimited number of messages with the same key, without any practical limit to the size of a message (up to ~ 2^64 bytes).
>
> As an alternative to counters, its large nonce size (192-bit) allows random nonces to be safely used.

## Example
The following example demonstrates how to encrypt/decrypt a single message.

#### Encryption
```csharp
using (var key = XChaChaKey.Generate())
{
    var aeadCipher = new XChaChaAeadCipher();
    var nonce = XChaChaNonce.Generate();
    var message = Encoding.UTF8.GetBytes("Test Message");
    var cipherText = aeadCipher.Encrypt(message, key, nonce);
}
```

#### Decryption
```csharp
var keyBytes = Convert.FromBase64String("XPRT6QuYZDdytKM55WW+gnZklhaJBcDnOWi1kEI2we4=");
var nonceBytes = Convert.FromBase64String("2eQuiE8Fy70rwlCAi5T2oVEj5MrwxJaT");
var cipherText = Convert.FromBase64String("w2jUPkWL0PfvnNFM7xq4o9gcVKrMTkd6SsYhLQ==");
using (var key = new XChaChaKey(keyBytes))
{
    var aeadCipher = new XChaChaAeadCipher();
    var nonce = new XChaChaNonce(nonceBytes);
    var message = aeadCipher.Decrypt(cipherText, key, nonce);
}
```
## Using Additional Authenticated Data

Overloads of Encrypt and Decrypt allow passing in Additional Authenticated Data to be used when computing the authentication tag:
```csharp
byte[] Encrypt(
    ReadOnlySpan<byte> message, 
    XChaChaKey key, 
    XChaChaNonce nonce, 
    ReadOnlySpan<byte> additionalData);

void Encrypt(
    ReadOnlySpan<byte> message,
    Span<byte> ciphertext, 
    XChaChaKey key, 
    XChaChaNonce nonce, 
    ReadOnlySpan<byte> additionalData);

byte[] Decrypt(
    ReadOnlySpan<byte> ciphertext, 
    XChaChaKey key, 
    XChaChaNonce nonce, 
    ReadOnlySpan<byte> additionalData);

void Decrypt(
    ReadOnlySpan<byte> ciphertext, 
    Span<byte> message, 
    XChaChaKey key, 
    XChaChaNonce nonce, 
    ReadOnlySpan<byte> additionalData);
```