### Secure Messaging API
This maven submodule defines the Java interfaces and abstract classes that define what is needed to send encrypted messages between different programs that are separated by unsecured channels.

#### `MessageEncryption`
This Java interface defines the methods typically needed when sending an encrypted message or document. This includes the following functionality:
 * generating new shared keys
 * encrypting keys and messages
 * signing byte arrays
 * encoding byte arrays into base 64 strings

The following methods are defined:
 * `SecretKey generateSharedKey()`
 * `String hashString(String string)`
 * `byte[] encryptSharedKey(PublicKey publicKey, SecretKey sharedKey)`
 * `byte[] encryptString(SecretKey sharedKey, String string)`
 * `void encryptStream(SecretKey sharedKey, InputStream input, OutputStream output)`
 * `CipherOutputStream encryptionOutputStream(SecretKey sharedKey, OutputStream output)`
 * `byte[] signBytes(PrivateKey privateKey, byte[] bytes)`
 * `String encodeBytes(byte[] bytes)`

#### `MessageDecryption`
This Java interface defines the methods typically needed when receiving an encrypted message or document. This includes the following functionality:
 * decoding base 64 strings into byte arrays
 * verifying byte array signatures
 * decrypting keys and messages

The following methods are defined:
 * `byte[] decodeString(String base64String)`
 * `boolean bytesAreValid(PublicKey publicKey, byte[] bytes, byte[] signature)`
 * `SecretKey decryptSharedKey(PrivateKey privateKey, byte[] encryptedKey)`
 * `String decryptString(SecretKey sharedKey, byte[] encryptedString)`
 * `void decryptStream(SecretKey sharedKey, InputStream input, OutputStream output)`
 * `CipherInputStream decryptionInputStream(SecretKey sharedKey, inputStream input)`

#### `MessageCryptex`


### Secure Messaging Providers

#### `RsaAesMessageCryptex`


### Property Encryption

#### `PropertyEncryptor`


### Certificate Management API

#### `CertificateManager`


### Certificate Management Providers

#### `RsaCertificateManager`


### Certificate Generation

#### `CertificateAuthorityGenerator`

#### `ClientCertificateGenerator`

#### `ClientCertificateSigner`


### Security Utilities

#### `EncryptedPropertyConfigurer`
