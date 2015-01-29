### Digital Notary API
This maven submodule provides the Java interfaces and abstract classes that define what is needed to digitally _sign_ and _verify_ documents.

#### `Watermark`
This Java class defines the attributes that make up a digital watermark. A watermark is used to define the lifetime of a document and the version of the signing algorithm used to sign it. It consists of the following attributes:
 * `String signingAlgorithm`
 * `int majorVersion`
 * `int minorVersion`
 * `DateTime creationTimestamp`
 * `DateTime expirationTimestamp`

#### `NotaryKey`
This Java class defines the attributes that make up a notary key. The key is made up of two parts: a private _notarization key_ that is used to sign documents; and a public _verification key_ that is used to verify the signatures (seals) of documents. It consists of the following attributes:
 * `Tag keyId`
 * `PrivateKey signingKey`
 * `PublicKey verificationKey`
 * `Watermark watermark`

#### `DigitalSeal`
This Java class defines the attributes that make up a digital seal that notarizes a document. The seal guarantees the authenticity of the document. Neither the document nor the seal can be modified without invalidating the seal. It consists of the following attributes:
 * `Tag notaryKeyId`
 * `String sha256VerificationKeyHash`
 * `DateTime timestamp`
 * `String documentType`
 * `String documentSignature`

#### `Notarization`
This Java interface defines the methods typically needed when notarizing or verifying a document. This includes the following functionality:
 * generating new notary keys
 * generating and verifying watermarks
 * notarizing and verifying documents

The following methods are defined:
 * `NotaryKey generateNotaryKey()`
 * `Watermark generateWatermark(int secondsToLive)`
 * `boolean watermarkIsValid(Watermark watermark)`
 * `DigitalSeal notarizeDocument(String documentType, String document, NotaryKey notaryKey)`
 * `boolean documentIsValid(String document, DigitalSeal seal, PublicKey verificationKey)`
 * `DigitalSeal notarizeDocument(String documentType, SmartObject document, NotaryKey notaryKey)`
 * `boolean documentIsValid(SmartObject document, DigitalSeal seal, PublicKey verificationKey)`

### Digital Notary Providers
This maven submodule provides algorithm specific implementations of the Java interfaces defined in the `java-digital-notary-api` submodule. Currently there is only one implementation.

#### `RsaDigitalNotary`
This concrete Java class implements the `Notarization` interface and uses _RSA-2048_ for public/private key signing and verification. The following methods are implemented by this class:
 * `NotaryKey generateNotaryKey()`
 * `Watermark generateWatermark(int secondsToLive)`
 * `boolean watermarkIsValid(Watermark watermark)`
 * `DigitalSeal notarizeDocument(String documentType, String document, NotaryKey notaryKey)`
 * `boolean documentIsValid(String document, DigitalSeal seal, PublicKey verificationKey)`
 * `DigitalSeal notarizeDocument(String documentType, SmartObject document, NotaryKey notaryKey)`
 * `boolean documentIsValid(SmartObject document, DigitalSeal seal, PublicKey verificationKey)`

### Secure Messaging API
This maven submodule provides the Java interfaces and abstract classes that define what is needed to send encrypted messages between different programs that are separated by _unsecured_ channels.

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

### Security Utilities
This maven submodule provides Java utility classes that are used for general purpose security related tasks. Currently, there is only one utility class.

#### `EncryptedPropertyConfigurer`
This class overrides the functionality of the _[Spring Framework's](http://projects.spring.io/spring-framework/)_ `PropertyPlaceHolderConfigurer` class to handle encrypted properties. Each encrypted property must start with a "{AES-128}" prefix. The encrypted property values will be decrypted as the property file is read into memory. In addition to the methods implemented by the _Spring_ superclass, the following method is defined:
 * `String encryptPropertyValue(String propertyValue)`

### Property Encryption
This maven submodule provides a bash script and a Java class that can be used to encrypt sensitive property values (e.g. passwords, keys, etc.) in `.property` files.

_Note, that the encryption uses a **not-so-secret** AES-128 key so the primary purpose of the encryption is to make it so that someone that opens the property file doesn't see the value in clear text. Someone that steals the property file and knows the key can easily decrypt the value of the encrypted properties._

#### `PropertyEncryptor`
This Java class simply contains a static main() method that uses the `EncryptedPropertyConfigurer` class to encrypt a property value using the default AES-128 key provided by that class.

#### Encryption Scripts
The following `bash` scripts are included in this project:
 * `encrypt-property.sh`

### Certificate Management API
This maven submodule provides a Java abstract class that defines what is needed to authenticate clients with services and vice versa.

#### `CertificateManager`
This abstract Java class defines the methods typically needed when setting up a private certificate authority (CA) and managing the keys and certificates associated with it. This includes the following functionality:
 * generating new public/private key pairs
 * encoding and decoding keys and certificates
 * streaming keys and certificates

The following methods are implemented by this class:
 * `KeyStore createPkcs12KeyStore(String keyName, char[] password, PrivateKey privateKey, X509Certificate certificate)`
 * `KeyStore createPkcs12KeyStore(String keyName, char[] password, PrivateKey privateKey, List<X509Certificate> certificates)`
 * `X509Certificate retrieveCertificate(KeyStore keyStore, String certificateName)`
 * `PrivateKey retrievePrivateKey(KeyStore keyStore, String keyName, char[] password)`
 * `String encodeKeyStore(KeyStore keyStore, char[] password)`
 * `KeyStore decodeKeyStore(String base64String, char[] password)`
 * `void saveKeyStore(OutputStream output, KeyStore keyStore, char[] password)`
 * `KeyStore retrieveKeyStore(InputStream input, char[] password)`

### Certificate Management Providers
This maven submodule provides algorithm specific implementations of the Java abstract class defined in the `java-certificate-management-api` submodule. Currently there is only one implementation.

#### `RsaCertificateManager`
This concrete Java class subclasses from the `CertificateManager` abstract class and uses _RSA-2048_ for public/private key encryption. The following methods are implemented by this class in addition to the ones inherited from the abstract superclass:
 * `KeyPair generateKeyPair()`
 * `X509Certificate createCertificateAuthority(PrivateKey privateKey, PublicKey publicKey, String subjectString, BigInteger serialNumber, long lifetime)`
 * `PKCS10CertificationRequest createSigningRequest(PrivateKey privateKey, PublicKey publicKey, String subjectString)`
 * `X509Certificate signCertificateRequest(PrivateKey caPrivateKey, X509Certificate caCertificate, PKCS10CertificationRequest request, BigInteger serialNumber, long lifetime)`
 * `X509Certificate createCertificate(PrivateKey caPrivateKey, X509Certificate caCertificate, PublicKey publicKey, String subjectString, BigInteger serialNumber, long lifetime)`
 * `String encodePublicKey(PublicKey key)`
 * `PublicKey decodePublicKey(String pem)`
 * `String encodeSigningRequest(PKCS10CertificationRequest csr)`
 * `PKCS10CertificationRequest decodeSigningRequest(String csr)`
 * `String encodeCertificate(X509Certificate certificate)`
 * `X509Certificate decodeCertificate(String pem)`

### Certificate Generation
This maven submodule provides a bash script and some Java classes that can be used to generate certificate authorities and client certificates.

#### `CertificateAuthorityGenerator`
This Java class simply contains a static main() method that uses the `RsaCertificateManager` class to generate a new private certificate authority (CA).

#### `ClientCertificateGenerator`
This Java class simply contains a static main() method that uses the `RsaCertificateManager` class to generate a new client certificate.

#### `ClientCertificateSigner`
This Java class simply contains a static main() method that uses the `RsaCertificateManager` class to sign a certificate signing request (CSR).

#### Certificate Scripts
The following `bash` scripts are included in this project:
 * `generate-certificate-authority.sh`
 * `view-keystore.sh`
 * `extract-public-certificate.sh`
 * `generate-client-certificate.sh`
 * `view-certificate.sh`
 * `view-signing-request.sh`
 * `sign-client-certificate.sh`
