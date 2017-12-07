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

***
In this case you can see a difference from the BCFKS example (Example 69) – the password parameter
to the setKey() method is set to null. The PKCS#12 implementation that underlies the BC FIPS Java
provider ignores the password parameter for keys.

Finally, as you have probably noticed, there is a bit of variation in what can be done, or what is
expected to be done with files following the PKCS#12 standard. Originally we at BC thought we would
be able to capture all the variations under the KeyStore API however this has proved to be impossible.
This last example shows the use of the BC PKCS API (found in the bcpkix jar) to create a file using the
format defined in PKCS#12. The method is called createPfxPdu() as that is the actual name given in the
PKCS#12 standard to the ASN.1 structure that contains the certificate and key data in the resulting
KeyStore.

***
## Using the BC API to create a PKCS#12 KeyStore

`public static byte[] createPfxPdu(char[] passwd, PrivateKey privKey, X509Certificate[] certs)`

`throws GeneralSecurityException, OperatorCreationException, PKCSException, IOException`

`{`

`JcaX509ExtensionUtils extUtils = new JcaX509ExtensionUtils();`

`PKCS12SafeBagBuilder caCertBagBuilder = new JcaPKCS12SafeBagBuilder(certs[1]);`

`caCertBagBuilder.addBagAttribute(PKCSObjectIdentifiers.pkcs_9_at_friendlyName, new DERBMPString("CA Certificate"));`

`// store the key certificate`

`PKCS12SafeBagBuilder eeCertBagBuilder = new JcaPKCS12SafeBagBuilder(certs[0]);`

`eeCertBagBuilder.addBagAttribute(PKCSObjectIdentifiers.pkcs_9_at_friendlyName, new DERBMPString("End Entity Key"));`

`eeCertBagBuilder.addBagAttribute(PKCSObjectIdentifiers.pkcs_9_at_localKeyId,extUtils.createSubjectKeyIdentifier(certs[0].getPublicKey()));`

`// store the private key`

`PKCS12SafeBagBuilder keyBagBuilder = new JcaPKCS12SafeBagBuilder(privKey,new JcePKCSPBEOutputEncryptorBuilder(PKCSObjectIdentifiers.pbeWithSHAAnd3_KeyTripleDES_CBC)`
`.setProvider("BCFIPS").build(passwd));`

`keyBagBuilder.addBagAttribute(PKCSObjectIdentifiers.pkcs_9_at_friendlyName, new DERBMPString("End Entity Key"));`
`keyBagBuilder.addBagAttribute(PKCSObjectIdentifiers.pkcs_9_at_localKeyId,`
`extUtils.createSubjectKeyIdentifier(certs[0].getPublicKey()));`

`// create the actual PKCS#12 blob.PKCS12PfxPduBuilder pfxPduBuilder = new PKCS12PfxPduBuilder();`

`PKCS12SafeBag[] safeBags = new PKCS12SafeBag[2];`

`safeBags[0] = eeCertBagBuilder.build();`

`safeBags[1] = caCertBagBuilder.build();`

`pfxPduBuilder.addEncryptedData(new JcePKCSPBEOutputEncryptorBuilder(PKCSObjectIdentifiers.pbeWithSHAAnd3_KeyTripleDES_CBC)`
`.setProvider("BCFIPS").build(passwd), safeBags);`

`pfxPduBuilder.addData(keyBagBuilder.build());`

`return pfxPduBuilder.build(new JcePKCS12MacCalculatorBuilder().setProvider("BCFIPS"), passwd).getEncoded();`

`}`

***
The example is basically performing the same task as Example 72. While it looks more complicated
than the original one using the KeyStore API, once you have read it a few times you will realize it is
not actually more complicated, it is just more verbose. That said, it does also allow for much finer
grained control over how the PKCS#12 file is constructed and what is placed in it. Additional classes
are also available in the PKCS package to read PKCS#12 formatted files as well, and it is worth taking
a little time to become familiar with them as they can help you work through any issues you might have
with PKCS#12 formatted files that the KeyStore API seems unable to handle.