Java KeyStores are a problem area with FIPS as, strictly speaking, most of them are not FIPS
compliant when it comes to storing private keys. The BC FIPS Java Provider supports two types of
KeyStore locally, the BCFKS type, which has an ASN.1 based format specifically designed with the
current FIPS standards in mind, and the PKCS12 type, which is described originally in the RSA Labs
standard PKCS#12 and is also listed in RFC 7292.

We will have a look at the BCFKS type first.

Unlike PKCS12, the BCFKS format can store certificates, private keys, and some types of secret key.
The key store is built around AES-256, SHA-512, and the NIST PBKDF, with PKCS#8
EncryptedPrivateKeyInfo structures being used to carry private keys and octet strings containing
wrapped secret keys where required. Further details on the store format can be found in an Appendix in
the BC FIPS Java User Guide.

The following example shows how to store a certificate in a BCFKS KeyStore.