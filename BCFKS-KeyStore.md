
***
## Storing a Certificate in a BCFKS KeyStore
`public static byte[] storeCertificate(char[] storePassword, X509Certificate trustedCert)`

`throws GeneralSecurityException, IOException`

`{`

`KeyStore keyStore = KeyStore.getInstance("BCFKS", "BCFIPS");`

`keyStore.load(null, null);`

`keyStore.setCertificateEntry("trustedca", trustedCert);`

`ByteArrayOutputStream bOut = new ByteArrayOutputStream();`

`keyStore.store(bOut, storePassword);`

`return bOut.toByteArray();`

`}`

***
This next example shows how to store a PrivateKey and its associated certificate chain in a BCFKS
KeyStore.
***
## Storing a PrivateKey in a BCFKS KeyStore

`public static byte[] storePrivateKey(char[] storePassword, char[] keyPass,PrivateKey eeKey, X509Certificate[] eeCertChain)`

`throws GeneralSecurityException, IOException`

`{`
`KeyStore keyStore = KeyStore.getInstance("BCFKS", "BCFIPS");`

`keyStore.load(null, null);`

`keyStore.setKeyEntry("key", eeKey, keyPass, eeCertChain);`

`ByteArrayOutputStream bOut = new ByteArrayOutputStream();`

`keyStore.store(bOut, storePassword);`

`return bOut.toByteArray();`

`}`
***

Finally, this last example is one way of storing a secret key in a BCFKS KeyStore.

***

## Storing a Secret Key in a BCFKS KeyStore

`public static byte[] storeSecretKey(char[] storePassword, char[] keyPass, SecretKey secretKey)`

`throws GeneralSecurityException, IOException`

`{`

`KeyStore keyStore = KeyStore.getInstance("BCFKS", "BCFIPS");`

`keyStore.load(null, null);`

`keyStore.setKeyEntry("secretkey", secretKey, keyPass, null);`

`ByteArrayOutputStream bOut = new ByteArrayOutputStream();`

`keyStore.store(bOut, storePassword);`

`return bOut.toByteArray();`

`}`

***

Note that in the case of a secret key the certificate chain parameter of the setKey() method is set to null.