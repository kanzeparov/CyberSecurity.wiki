# The RSA Algorithm
The RSA algorithm takes a different approach to DSA when generating signatures. The main reason
for this is that RSA can also be used to encrypt a block of data – so a digital signature generated with
RSA is really an encryption of a data block with private key that anyone with the public key can then
decrypt and verify. Keep this in mind as it will help explain why, other than for the purpose of
generating a certification request, an RSA key used for encryption should never be used for signing and
visa-versa.

Generation of RSA signatures also requires key pairs of the sizes 2048 and 3072 bits. Another
difference with RSA is the ability to specify a public exponent for the public key component. A good
choice of public exponent can help as we tend to verify signatures more often than we create them, so
by choosing an appropriate public exponent we can make the verification process reasonably efficient.
A few standard public exponents are provided by the RSAKeyGenParameterSpec class which is part of
the JCA. In the example below we've used the smallest acceptable value for FIPS purposes. The
number is labeled as F4, as it also happens to be the 4th Fermat prime, and has a value of 0x10001.

***
## Example 26 – Key Pair Generation

`public static KeyPair generateKeyPair()`

`throws GeneralSecurityException`

`{`

`KeyPairGenerator keyPair = KeyPairGenerator.getInstance("RSA", "BCFIPS");`

`keyPair.initialize(new RSAKeyGenParameterSpec(3072, RSAKeyGenParameterSpec.F4));`

`return keyPair.generateKeyPair();`

`}`

***

You will probably also note that RSA key pair generation is also fairly slow. It will also grind through a
lot of entropy as a large number of bits will get consumed trying to generate random primes.
Having generated a key pair we can now look at generating signatures. FIPS PUB 186-4 draws on 2
different other standards for generating RSA signatures: X9.31 and PKCS#1 v2.1 (the PKCS#1.5
format and the PSS format).

The first of the algorithms which we will look is the original PKCS#1.5 format.


***
## Example 27 – The PKCS#1.5 Signature Format

`public static byte[] generatePkcs1Signature(PrivateKey rsaPrivate, byte[] input)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withRSA", "BCFIPS");`

`signature.initSign(rsaPrivate);`

`signature.update(input);`

`return signature.sign();`

`}`

`public static boolean verifyPkcs1Signature(PublicKey rsaPublic, byte[] input, byte[] encSignature)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withRSA", "BCFIPS");`

`signature.initVerify(rsaPublic);`

`signature.update(input);`

`return signature.verify(encSignature);`

`}`

***


As you can see it looks just like DSA. Likewise you can see that the same naming convention for the
algorithm applies, in this case <digest>withRSA, and all the SHA-2 variants are supported for it.

The X9.31 signature format has been with us for at least as long as the PKCS#1.5 format and dates
back to the late 90s. We had a little bit of trouble working out how to name this as the JCA
documentation on standard naming mainly concerns itself with the PKCS algorithms when it is
discussing RSA. That said, we settled on “RSA/X9.31” as the naming since the use of a “/” to establish
that something is a subset under a particular algorithm seems to follow the broader naming conventions
used in Java, and that is used in the following example.


***
## Example 28 – The X9.31 Signature Format

`public static byte[] generateX931Signature(PrivateKey rsaPrivate, byte[] input)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withRSA/X9.31", "BCFIPS");`

`signature.initSign(rsaPrivate);`

`signature.update(input);`

`return signature.sign();`

`}`

`public static boolean verifyX931Signature(PublicKey rsaPublic, byte[] input, byte[] encSignature)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withRSA/X9.31", "BCFIPS");`

`signature.initVerify(rsaPublic);`

`signature.update(input);`

`return signature.verify(encSignature);`

`}`

***

Once again the full range of SHA-2 digests, and others (if not in FIPS approved mode) is supported by
the BC FIPS API for X9.31.

In 2002 RSA announced a new signature format based on the Probabilistic Signature Scheme (PSS). It
should be used in preference to the PKCS#1.5 format as PSS is regarded as provably secure, in the
sense that trying to forge a signature in PSS can be shown to reduce to the problem of breaking RSA.
While there have not been any successful attacks on properly formatted PKCS#1.5 signatures done
carefully, the assurances offered by PSS are very nice to have.
The following example shows the use of RSA PSS.

***

## Example 29 – The PSS Signature Format

`public static byte[] generatePssSignature(PrivateKey rsaPrivate, byte[] input)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withRSAandMGF1", "BCFIPS");`

`signature.initSign(rsaPrivate);`

`signature.update(input);`

`return signature.sign();`

`}`

`public static boolean verifyPssSignature(PublicKey rsaPublic, byte[] input, byte[] encSignature)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withRSAandMGF1", "BCFIPS");`

`signature.initVerify(rsaPublic);`

`signature.update(input);`

`return signature.verify(encSignature);`

`}`


***

Note the change in the naming convention. It is still <digest>withRSAandMGF1 (so the full range of
SHA-2 digests can be used), but the curious might want to know what is going on with the MGF1. The
“andMGF1” is added as PSS uses a mask function as part of its signature construction and allows for
different mask functions to be used. At the moment the mask function is an algorithm called MGF1, but
sometime in the future, for example, this might become SHAKE256, as in “andSHAKE256”. We shall
see.

The PSS scheme also allows for the use of different digests with MGF1 and for the use of zero length
seeds, or fixed ones. This can be useful where you always want a signature for the same document to
appear to be the same signature, or where you always want a signature generated for the same
document by the same organisation to appear to be the same signature. The JCA allows for different
length salts and other digests by using the PSSParameterSpec and the MGF1ParameterSpec as we can
see in the following example.

***

## Example 30 – PSS Signatures with Parameters

`public static byte[][] generatePssSignatureWithParameters(PrivateKey rsaPrivate, byte[] input)`

`throws GeneralSecurityException, IOException`

`{`

`Signature signature = Signature.getInstance("SHA384withRSAandMGF1", "BCFIPS");`

`signature.setParameter(new PSSParameterSpec("SHA-384", "MGF1",`
`new MGF1ParameterSpec("SHA-384"), 0, PSSParameterSpec.DEFAULT.getTrailerField()));`

`signature.initSign(rsaPrivate);`

`signature.update(input);`

`AlgorithmParameters pssParameters = signature.getParameters();`

`return new byte[][] { signature.sign(), pssParameters.getEncoded() };`

`}`

`public static boolean verifyPssSignatureWithParameters(PublicKey rsaPublic, byte[] input,`
`byte[] encSignature, byte[] encParameters)`

`throws GeneralSecurityException, IOException`

`{`
`AlgorithmParameters pssParameters = AlgorithmParameters.getInstance("PSS", "BCFIPS");`

`pssParameters.init(encParameters);`

`PSSParameterSpec pssParameterSpec = pssParameters.getParameterSpec(PSSParameterSpec.class);`

`Signature signature = Signature.getInstance("SHA384withRSAandMGF1", "BCFIPS");`

`signature.setParameter(pssParameterSpec);`

`signature.initVerify(rsaPublic);`

`signature.update(input);`

`return signature.verify(encSignature);`

`}`

***

Note, in this case, the digest used with the signature, the PSS generation, and the mask function are all
the same. This is an established convention that should be followed as it means that all components of
the system will be operating at an equivalent level of security. While there is not a well known attack
for this case either, you will probably feel very depressed if it turns out that setting the
MGF1ParameterSpec to SHA-1 actually opened the possibility of an attack on your SHA-384 PSS
signatures - better to avoid that.
