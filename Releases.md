### Release 3.24 (June 2021)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.24)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.24/index.html)

#### Summary of Changes
The following summarizes the changes in this release:
 * Updated all dependencies to the latest stable versions.
 * No changes to the API or functionality of the package.

### Release 3.21 (June 2016)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.21)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.21/index.html)

#### Summary of Changes
The following changes were made in this release:
 * Moved public-private key encoding from `java-certificate-management-providers` to `java-secure-messaging-providers` and reimplemented them without any _bouncy castle_ dependencies. This makes most of the `java-security-framework` independent of _bouncy castle_.

### Release 3.20 (December 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.20)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.20/index.html)

#### Summary of Changes
The following changes were made in this release:
 * Updated parent pom dependencies to version 3.17.
 * Removed the dependency on the _bouncy castle_ library from the `java-secure-messaging-providers` project.
 * Added a new constructor for the `EncryptedPropertyConfigurer` class that takes in a _base 64_ encoded secret key.
 * Changed asymmetric signature algorithm from "SHA1withRSA" to "SHA256withRSA" since it is more secure.
 * Changed asymmetric encryption algorithm from "RSA/ECB/OAEPWithSHA256AndMGF1Padding" to "RSA/ECB/OAEPWithSHA-256AndMGF1Padding" since it is a supported standard Java algorithm.
 * Changed the hashing algorithm from "SHA256" to "SHA-256" to be consistent with the standard java algorithm naming spec.
 * Moved public-private key pair generation from certificate management to secure messaging.
 * Removed calls to `logger.throwing(e);` since it causes errors with earlier versions of SLF4J.

### Release 3.15 (September 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.15)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.15/index.html)

#### Summary of Changes
The following changes were made in this release:
 * Updated the dependencies on java-primitive-types to version 3.7.

### Release 3.14 (August 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.14)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.14/index.html)

#### Summary of Changes
The following changes were made in this release:
 * Updated the dependencies on `java-primitive-types` to version 3.6.
 * Updated the dependencies on `java-general-utilities` to version 3.7.

### Release 3.13 (June 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.13)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.13/index.html)

#### Summary of Changes
The following changes were made in this release:
 * Updated parent pom dependencies to version 3.12.
 * Updated the pom.xml dependencies to the latest versions of the craterdog `java-primitive-types` (3.5) and `java-smart-objects` (3.6) projects.
 * Moved the `java-digital-notary-api` and `java-digital-notary-providers` projects to a different repository that will be open sourced separately over the next few months.

### Release 3.11 (April 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.11)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.11/index.html)

#### Summary of Changes
The focus of this release was to migrate this framework to depend on the latest version (1.52) of the bouncycastle.org libraries.

### Release 3.10 (March 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.10)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.10/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-security-framework/issues?q=milestone%3A%22March+2015%22)

#### Summary of Changes
The following changes were made in this release:
 * Added support to allow serializing and deserializing the notary keys using JSON.
 * Added the ability to encode and decode private keys using a password.
 * Replaced explicit uses of the commons `Base64` class with the craterdog `Base64Utils` class.
 * Added new `CertificateManager` `splitPrivateKey` and `mergePrivateKey` methods.
 * Fixed the bugs in the `ClientCertificateGenerator` and `ClientCertificateSigner` classes where the password file was being read incorrectly.
 * Added a new `generate-signing-request.sh` script that makes it easy to generate a new certificate signing request (CSR).

### Release 3.6 (February 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.6)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.6/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-security-framework/issues?q=milestone%3A%22February+2015%22)

#### Summary of Changes
The following changes were made in this release:
 * A new set of interfaces and data classes is provided in a new [`java-digital-notary-api`](https://github.com/craterdog/java-security-framework/wiki/modules#digital-notary-api) module.
 * An RSA based provider that implements the new interface in a new [`java-digital-notary-providers`](https://github.com/craterdog/java-security-framework/wiki/modules#digital-notary-providers) module.

### Release 3.4 (January 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.4)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.4/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-security-framework/issues?q=milestone%3A%22January+2015%22)

#### Summary of Changes
This was primarily a bug fix release. The following changes were made:
 * The added _salt_ string was removed from the `String hashString(String string)` method in the `RsaAesMessageCryptex` class to make it a true SHA256 hash value.
 * The `pom.xml` files were updated to reference the latest parent POMs which in turn reference the latest (or very nearly latest) versions of the modules they depend on.

### Release 3.2 (December 2014)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-security-framework~3.2)
 * [Java Docs](https://craterdog.github.io/java-security-framework/3.2/index.html)

#### Summary of Changes
 * This is the first stable release of the `java-security-framework` project.
