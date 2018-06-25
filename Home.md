XChaCha-DotNet contains implementations of the following algorithms:

| Class | Algorithm | Description |
--------|-----------| ----------- |
| [XChaChaAeadCipher](https://github.com/tom-auger/xchacha-dotnet/wiki/XChaChaAeadCipher) | XChaCha20-Poly1305 IETF AEAD | XChaCha cipher with 20 rounds, 192-bit nonce and 192-bit key. Poly-1305 used to compute the authentication tag. Can safely encrypt messages up to 2^64 bytes. |
| [XChaChaStream](https://github.com/tom-auger/xchacha-dotnet/wiki/XChaChaStream) | XChaCha20-Poly1305 | XChaCha20 stream cipher using Poly-1305 to compute the authentication tags. Automatically generates and rotates nonces. Supports using Additional Authenticated Data. Can safely encrypt messages up to any practical limit.
| [XChaChaBufferedStream](https://github.com/tom-auger/xchacha-dotnet/wiki/XChaChaBufferedStream) | XChaCha20-Poly1305 | XChaCha20 stream cipher using Poly-1305 to compute the authentication tags. Automatically generates and rotates nonces and buffers the input stream to encrypt data in fixed sized blocks. Can safely encrypt messages up to any practical limit. |
| [XChaChaSecretBoxCipher](https://github.com/tom-auger/xchacha-dotnet/wiki/XChaChaSecretBoxCipher) | XChaCha20-Poly1305 | An implementation of the `secret_box` API in the NaCl crypto library using XChaCha20 for the cipher and Poly-1305 to compute the authentication tag. |