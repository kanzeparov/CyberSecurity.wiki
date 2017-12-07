# The DSA Algorithm

Signature algorithms require key pairs. In the case of DSA, the two sizes that can be used for the
generation of signatures is 2048 and 3072. The following example will generate a DSA key pair with a
key size of 3072 bits.


***
## Example 22 – Key Pair Generation

`public static KeyPair generateKeyPair()`

`throws GeneralSecurityException`

`{`

`KeyPairGenerator keyPair = KeyPairGenerator.getInstance("DSA", "BCFIPS");`

`keyPair.initialize(3072);`

`return keyPair.generateKeyPair();`

`}`

***

Note: the example will take a while to run. The reason for this is that in addition to generating the key
pair the key pair generator will also generate DSA parameters suitable for 3072 bit keys. In the case of
2048 bit keys there are actually default parameters, but in the case of 3072 with specific parameters, or
where you might need to specify parameters in general, example 25 is the one to look at for generating
key pairs.

For signing and verifying we use the Signature class. Like most of the provider based classes Signature
objects are instanced using a getInstance() method rather than constructor. For signatures the common
format in the JCA is to define the algorithm as <digest>with<public key algorithm>, in this case DSA.
In the example we are generating and verifying signatures which are based on the SHA-384 digest and
the DSA public key algorithm.

***


## Example 23 – Signing and Verifying

`public static byte[] generateSignature(PrivateKey dsaPrivate, byte[] input)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withDSA", "BCFIPS");`

`signature.initSign(dsaPrivate);`

`signature.update(input);`

`return signature.sign();`

`}`

`public static boolean verifySignature(PublicKey dsaPublic, byte[] input, byte[] encSignature)`

`throws GeneralSecurityException`

`{`

`Signature signature = Signature.getInstance("SHA384withDSA", "BCFIPS");`

`signature.initVerify(dsaPublic);`

`signature.update(input);`

`return signature.verify(encSignature);`

`}`

***

We can also change the digest to any other SHA-2 family digest so for example, SHA-512 would be
“SHA512withDSA”, likewise SHA-256 would be “SHA256withDSA”, and so on. Further details on
the algorithms supported with DSA can be found in the BC FIPS Java User Guide.

The numbers representing the public and private components of a DSA key are only meaningful for a
given set of domain parameters. NIST define algorithms for generating and validating domain
parameters. The BC FIPS API supports both situations, but only the parameter generation is exposed at
the JCA level as there isn't really full API support for validation in the JCA. As we saw in example 22
generating parameters every time we create a key pair is expensive, so if you're not given parameters it
is worth generating the parameters separately and then explicitly passing them in for key pair
generation.

The following example shows how to generate a set of DSA parameters in the BC FIPS APIs.

***
## Example 24 – Parameter Generation

`public static DSAParameterSpec generateParameters()`

`throws GeneralSecurityException`

`{`

`AlgorithmParameterGenerator algGen = AlgorithmParameterGenerator.getInstance("DSA", "BCFIPS");`

`algGen.init(new DSADomainParametersGenerationParameterSpec(3072, 256, 112));`

`AlgorithmParameters dsaParams = algGen.generateParameters();`

`return dsaParams.getParameterSpec(DSAParameterSpec.class);`

`}`

***


Note the DSADomainParametersGenerationSpec is a BC specific class as there is not current a ready
equivalent in the JCA for doing this.

Once we have generated our parameters it is easy to start to generate key pairs from them.ъ


***
## Example 25 – Generating Key Pairs using Parameters

`public static KeyPair generateKeyPairUsingParameters(DSAParameterSpec dsaParameterSpec)`

`throws GeneralSecurityException`

`{`

`KeyPairGenerator keyPair = KeyPairGenerator.getInstance("DSA", "BCFIPS");`

`keyPair.initialize(dsaParameterSpec);`

`return keyPair.generateKeyPair();`

`}`

***

Try running example 25 and comparing it to the speed of example 22. There is quite a difference in the
time taken.

