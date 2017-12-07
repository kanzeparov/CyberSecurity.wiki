# Using Elliptic Curve – ECDSA
The final signature type looked at in FIPS PUB 186-4 is ECDSA, which is a DSA style signature based
on Elliptic Curves.

In a similar way to DSA there are two ways of generating EC keys for use with ECDSA. In one case
you can specify the key size required and a default curve will be used if available, otherwise you can
specify the actual curve you want to use and a key pair suitable for that curve will be generated.

In the first example we have just specified the key size required.

***
## Example 31 – Key Pair Generation

`public static KeyPair generateKeyPair()`

`throws GeneralSecurityException`

`{`

`KeyPairGenerator keyPair = KeyPairGenerator.getInstance("EC", "BCFIPS");`

`keyPair.initialize(384);`

`return keyPair.generateKeyPair();`

`}`


***
The example will result in a key pair on the curve P-384. Other default curves available include P-224,
P-256, and P-521.

When specifying an actual curve to key pair generation we use the JCA class ECGenParameterSpec,
which just takes the name of the curve to be used as a parameter.

***
## Example 32 – Key Pair for a Named Curve

`public static KeyPair generateKeyPairUsingCurveName(String curveName)`

`throws GeneralSecurityException`

`{`

`KeyPairGenerator keyPair = KeyPairGenerator.getInstance("EC", "BCFIPS");`

`keyPair.initialize(new ECGenParameterSpec(curveName));`

`return keyPair.generateKeyPair();`

`}`

***

You can find a full list of the available curve names in the BC FIPS Java API User Guide. As an
example if you wished to generate a key pair for the same curve that example 31 would use you would
specify curveName to have the value “P-384”.

Once you have generated key pair, signing and verifying follow exactly the same procedure as they do
with DSA.

***

## Example 33 – ECDSA Signing and Verifying

`public static byte[] generateSignature(PrivateKey ecPrivate, byte[] input)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withECDSA", "BCFIPS");`

`signature.initSign(ecPrivate);`

`signature.update(input);`

`return signature.sign();`

`}`

`public static boolean verifySignature(PublicKey ecPublic, byte[] input, byte[] encSignature)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withECDSA", "BCFIPS");`

`signature.initVerify(ecPublic);`

`signature.update(input);`

`return signature.verify(encSignature);`

`}`


***
# Finally

It is worth having a look at the BC FIPS Java API User Guide about signatures as well. In addition to
other varieties not mentioned here, there are even constructions for DSA and ECDSA which produce
deterministic signatures, which while not FIPS approved at the moment, are starting to appear in some
standards outside of the original one - RFC 6979. These can be useful to know about.
