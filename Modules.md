### Secure Messaging API
This maven submodule defines the Java interfaces and abstract classes that define what is needed to send encrypted messages between different programs that are separated by _unsecured_ channels.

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
This Java abstract class defines a set of _invariant_ base class methods that depend on the actual method implementations from the subclasses. It implements both the `MessageEncryption` and `MessageDecryption` interfaces. The following methods are implemented by this class:
 * `String encodeBytes(byte[] bytes)`
 * `byte[] decodeString(String base64String)`
 * `byte[] encryptString(SecretKey sharedKey, String string)`
 * `String decryptString(SecretKey sharedKey, byte[] encryptedString)`
 * `void encryptStream(SecretKey sharedKey, InputStream input, OutputStream output)`
 * `void decryptStream(SecretKey sharedKey, InputStream input, OutputStream output)`

### Secure Messaging Providers
This maven submodule provides algorithm specific implementations of the Java interfaces defined in the `java-secure-messaging-api` submodule. Currently there is only one implementation.

#### `RsaAesMessageCryptex`
This concrete Java class subclasses from the `MessageCryptex` abstract class and uses _RSA-2048_ for public/private key encryption and _AES-128_ for shared key encryption. The following methods are implemented by this class in addition to the ones inherited from the abstract superclass:
 * `SecretKey generateSharedKey()`
 * `String hashString(String string)`
 * `byte[] signBytes(PrivateKey privateKey, byte[] bytes)`
 * `boolean bytesAreValid(PublicKey publicKey, byte[] bytes, byte[] signature)`
 * `byte[] encryptSharedKey(PublicKey publicKey, SecretKey sharedKey)`
 * `SecretKey decryptSharedKey(PrivateKey privateKey, byte[] encryptedKey)`
 * `CipherOutputStream encryptionOutputStream(SecretKey sharedKey, OutputStream output)`
 * `CipherInputStream decryptionInputStream(SecretKey sharedKey, inputStream input)`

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
