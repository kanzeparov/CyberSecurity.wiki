PKCS12 is most commonly used to store a single set of public private credentials, in the Java world
this is extended a bit and its not uncommon to find KeyStore implementations that can store multiple
private keys and stand alone certificates as well. The one thing you need to be aware is that only the
KeyStore password is significant with PKCS12. While there are some implementations which will
allow individual key passwords as well, the vast majority do not, and if you wish to produce PKCS12
files that are compatible across different platforms it is best to avoid having passwords associated with
keys in PKCS12.

The following example shows how to store a stand alone certificate in a PKCS12 KeyStore with the
BC FIPS Java Provider. Keep in mind it may not work with all other providers.

***
## Storing a Certificate in a PKCS#12 KeyStore
`public static byte[] storeCertificatePkcs12(char[] storePassword, X509Certificate trustedCert)`

`throws GeneralSecurityException, IOException`

`{`

`KeyStore keyStore = KeyStore.getInstance("PKCS12", "BCFIPS");`

`keyStore.load(null, null);`

`keyStore.setCertificateEntry("trustedca", trustedCert);`

`ByteArrayOutputStream bOut = new ByteArrayOutputStream();`

`keyStore.store(bOut, storePassword);`

`return bOut.toByteArray();`

`}`
***
This example shows how to store a private key and its certificate chain in a PKCS12 KeyStore using
the BC FIPS Java Provider.

***
## Storing a Private Key in a PKCS#12 KeyStore

`public static byte[] storePrivateKeyPkcs12(char[] storePassword, PrivateKey eeKey,X509Certificate[] eeCertChain)`

`throws GeneralSecurityException, IOException`

`{`

`KeyStore keyStore = KeyStore.getInstance("PKCS12", "BCFIPS");`

`keyStore.load(null, null);`

`keyStore.setKeyEntry("key", eeKey, null, eeCertChain);`

`ByteArrayOutputStream bOut = new ByteArrayOutputStream();`

`keyStore.store(bOut, storePassword);`

`return bOut.toByteArray();`

`}`