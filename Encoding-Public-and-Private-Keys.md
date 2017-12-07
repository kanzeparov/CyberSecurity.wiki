The most basic thing to do with a public or private key is to convert it into a byte array and then back
again.

In Java public keys are normally expected to be encodable to the same format used in an X.509
certificate. You can create this encoding using PublicKey.getEncoded(). Going the other way is a little
more involved as you need a KeyFactory appropriate for the algorithm the key represents. The
following example will work with RSA public keys.
***
## Public Key Encoding

`public static byte[] encodePublic(PublicKey publicKey)`

`{`

`return publicKey.getEncoded();`

`}`

`public static PublicKey producePublicKey(byte[] encoding)`

`throws GeneralSecurityException`

`{`

`KeyFactory keyFact = KeyFactory.getInstance("RSA", "BCFIPS");`

`return keyFact.generatePublic(new X509EncodedKeySpec(encoding));`

`}`
***
Note that we are using an X509EncodedKeySpec to tell the KeyFactory what format the byte array is
encoded in.
Private keys are similar, except in this case PrivateKey.getEncoded() will normally return a PKCS#8
format encoding of the private key.
***
## Private Key Encoding

`public static byte[] encodePrivate(PrivateKey privateKey)`

`{`

`return privateKey.getEncoded();`

`}`

`public static PrivateKey producePrivateKey(byte[] encoding)`

`throws GeneralSecurityException`

`{`

`KeyFactory keyFact = KeyFactory.getInstance("RSA", "BCFIPS");`

`return keyFact.generatePrivate(new PKCS8EncodedKeySpec(encoding));`

`}`
***

As with the public key, KeyFactory.generatePrivate() is passed a PKCS8EncodedKeySpec to tell it
what format the byte array representing the encoding is in.
Note that if you are not using a software based Java cryptography provider, but using a hardware based
one instead, it is quite likely any attempt to recover a private key except via wrapping will result in an
exception.
