This page provides simple coding examples for each of the submodules:
 * [Digital Notarization and Verification](#digital-notarization-and-verification)
 * [Secure Messaging](#secure-messaging)
 * [Property Encryption](#property-encryption)
 * [Certificate Management](#certificate-management)
 * [Certificate Generation](#certificate-generation)

The generated output for each example is also shown.

### Digital Notarization and Verification
The following example code demonstrates how to do digital notarization and verification:

```java
    logger.info("  Generating a new notary key...");
    Notarization notary = new RsaDigitalNotary();
    NotaryKey notaryKey = notary.generateNotaryKey();

    logger.info("  Notarizing a string document...");
    String documentType = "Test Document";
    String stringDocument = "This document MUST be notarized!";
    DigitalSeal seal = notary.notarizeDocument(documentType, stringDocument, notaryKey);
    logger.info("  The digital seal: " + seal.toString("  "));

    logger.info("  Verifying the notary seal...");
    PublicKey verificationKey = notaryKey.verificationKey;
    assertTrue("  Invalid notary seal.", notary.documentIsValid(stringDocument, seal, verificationKey));

    logger.info("  Generating a new watermark...");
    Watermark watermark = notary.generateWatermark(Notarization.VALID_FOR_ONE_YEAR);
    logger.info("  The watermark: " + watermark.toString("  "));

    logger.info("  Notarizing a smart document...");
    documentType = "Watermark";
    seal = notary.notarizeDocument(documentType, watermark, notaryKey);

    logger.info("  Verifying the notary seal...");
    assertTrue("  Invalid notary seal.", notary.documentIsValid(watermark, seal, verificationKey));
```

It will generate the following output:

```
  Generating a new notary key...
  Notarizing a string document...
  The digital seal: {
    "notaryKeyId" : "MN295R9TW4K3BA7HP6F2Z5SFDNB2RNPW",
    "sha256VerificationKeyHash" : "X3B9TXTD31RR0MAKRJ2JSMF501342GA9TMRJKG9DWT8P7K9CBYM0",
    "timestamp" : "2015-02-01T16:59:47.126Z",
    "documentType" : "Test Document",
    "documentSignature" : "FZPAQVZZRFAPR0A8R8H7ZW2C7FJQ1S4LM224BWDWHW88RZQG3NB17J4FK8BTGSQ5H1AYA4WX5SN6R78AV97RY0W2DY0LR640Q9Z8VYQMW0LMG2P9D6TN2MY1A5QXDQSTQZQZGN2TPG6B9X43P3VFH2RFNTYAVTZPMF8205ZDRADJFGJ1X3L0N0LCRCZ59N0L953N53V183K2JWDL062ZCGBBHDTNJZ9X7DFK7NRYWQ1X4BJ4B7MCASK0RAASBR2QLGL8WAAG2B2Q7BMT02M4L2MD1CS4LP95H7VKFJKTJA02W4LH53WV2WKZXPRZ13HL93J983A9VK0C48VAAS85D21HGHQQMTS83V2FXHX42AH9YNSGLRRBJJWDFRG6569H5B05RGNWQ6M4W9QKXKSCTDPD38"
  }
  Verifying the notary seal...
  Generating a new watermark...
  The watermark: {
    "signingAlgorithm" : "SHA1withRSA",
    "majorVersion" : 1,
    "minorVersion" : 0,
    "creationTimestamp" : "2015-02-01T16:59:47.233Z",
    "expirationTimestamp" : "2016-02-01T16:59:47.233Z"
  }
  Notarizing a smart document...
  Verifying the notary seal...
```

### Secure Messaging
The following example code demonstrates how to create an encrypted message:

```java
    PrivateKey senderPrivateKey;
    PublicKey senderPublicKey;

    PrivateKey receiverPrivateKey;
    PublicKey receiverPublicKey;

    logger.info("Sender generating shared session key...");
    MessageCryptex cryptex = new RsaAesMessageCryptex();
    SecretKey sessionKey = cryptex.generateSharedKey();

    logger.info("Sender encrypting session key...");
    byte[] encryptedSessionKey = cryptex.encryptSharedKey(receiverPublicKey, sessionKey);

    logger.info("Sender signing the encrypted session key...");
    byte[] signature = cryptex.signBytes(senderPrivateKey, encryptedSessionKey);

    logger.info("Sender base 64 encoding the encrypted key and signature...");
    String encodedSessionKey = cryptex.encodeBytes(encryptedSessionKey);
    logger.info("  EncodedSessionKey: " + encodedSessionKey);
    String encodedSignature = cryptex.encodeBytes(signature);
    logger.info("  EncodedSignature: " + encodedSignature);

    logger.info("Sender encrypting the request using session key...");
    String request = "This is a request...";
    InputStream clearInput = new ByteArrayInputStream(request.getBytes("UTF-8"));
    ByteArrayOutputStream encryptedOutput = new ByteArrayOutputStream();
    cryptex.encryptStream(sessionKey, clearInput, encryptedOutput);

    logger.info("Sending the encrypted request to the receiver...");

    ...

    InputStream encryptedInput;

    logger.info("Receiver decoding the encrypted session key and its signature...");
    signature = cryptex.decodeString(encodedSignature);
    encryptedSessionKey = cryptex.decodeString(encodedSessionKey);

    logger.info("Receiver validating the signature of the encrypted session key...");
    if (! cryptex.bytesAreValid(senderPublicKey, encryptedSessionKey, signature)) {
        fail("The session key signature was invalid.");
    }

    logger.info("Receiver decrypting the session key...");
    sessionKey = cryptex.decryptSharedKey(receiverPrivateKey, encryptedSessionKey);

    logger.info("Receiver decrypting the request using the session key...");
    ByteArrayOutputStream decryptedOutput = new ByteArrayOutputStream();
    cryptex.decryptStream(sessionKey, encryptedInput, decryptedOutput);
    logger.info("The decrypted request is: \"{}\"", new String(decryptedOutput.toByteArray()));

    logger.info("Receiver handling the request and preparing the response...");
    String response = "This is the response...";

    logger.info("Receiver encrypting the response using the session key...");
    InputStream clearInput = new ByteArrayInputStream(response.getBytes("UTF-8"));
    ByteArrayOutputStream encryptedOutput = new ByteArrayOutputStream();
    cryptex.encryptStream(sessionKey, clearInput, encryptedOutput);

    logger.info("Sending the encrypted response back to the sender...");

    ...

    InputStream encryptedInput;

    logger.info("Sender decrypting the response using the session key...");
    ByteArrayOutputStream decryptedOutput = new ByteArrayOutputStream();
    cryptex.decryptStream(sessionKey, encryptedInput, decryptedOutput);
    logger.info("The decrypted response is: \"{}\"", new String(decryptedOutput.toByteArray()));
```

It will generate the following output:
```
Sender generating shared session key...
Sender encrypting session key...
Sender signing the encrypted session key...
Sender base 64 encoding the encrypted key and signature...
  EncodedSessionKey: Kc0DSNNy9ISV8LN5W54YaFoAoLP8SIblu0qvHVRI44piiH/rZlkyGZufAgfGl5Pmc1nYy9ovGr4doFC92D198rTgNF4OcvXK3bok72/9Tq/mb4vQXilOcD6PNyaXWtyONo8TF5cE/+fnEntIeGiZFe2UGg7W6fK1ob5/0quaPhgfcPe9T3haxFqJT2c2W7iWRcmuawzFEWMnPkLDUw+3KHtNgb8ujLG3zU4G5PYoAdXqxHc3eRe6/DmSTb61jGUBhcOEzJ3FwuTu6SPGHyc1uUwxBzqKvjB7Ae/LVpwjjDg7Jwngu0U6tVSZgL0STVX8FtTWz9+OV0fNsTELOymY4w==
  EncodedSignature: temcqNXj28btfIm1KXHsYPIDew17n+JuYrGEO4DEX4YNpoOrOwyhPoijdsdK8OO7Ys1NIs1wmhQXO8++hndFMHh6dX2JKwqeTA2Bas0XkZZ0jlSeqdbxEXfRYvCyztE/UKQ1zFtGv8keI34EgHwuQ8JEyUN6uzYnVjPCGO0m1caUPEPDcLML9LOKtyMV2q32CsMHG0ZpK/Gd6D/zgw7ogG2VP5ahUj+pD11nsN9vid75XZEDLLfyG6OnF/6Muh4v/3D12JAwCzqC4d6k0TQc8b6xSgOK2hEfIf2H6qi7TSUC00oHoeaz6MBxS2VvdzJrvXFm5vl0v4C05SbG5gp0cw==
Sender encrypting the request using session key...
Sending the encrypted request to the receiver...

...

Receiver decoding the encrypted session key and its signature...
Receiver validating the signature of the encrypted session key...
Receiver decrypting the session key...
Receiver decrypting the request using the session key...
The decrypted request is: "This is a request..."
Receiver handling the request and preparing the response...
Receiver encrypting the response using the session key...
Sending the encrypted response back to the sender...

...

Sender decrypting the response using the session key...
The decrypted response is "This is the response..."
```

### Property Encryption
The following example code demonstrates various aspects of property encryption:

```java
TBD
```

It will generate the following output:
```
TBD
```

### Certificate Management
The following example code demonstrates various aspects of certificate management:

```java
TBD
```

It will generate the following output:
```
TBD
```

### Certificate Generation
The following example code demonstrates how to generate certificates:

```java
TBD
```

It will generate the following output:
```
TBD
```
