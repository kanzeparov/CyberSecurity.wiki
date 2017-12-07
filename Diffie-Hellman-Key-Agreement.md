The second approach available to us for establishing keys between multiple parties is Diffie-Hellman
(or more completely Diffie-Hellman-Merkle) key agreement (DH). While we will not look at it here,
one interesting aspect of the traditional DH scheme is it can be used between more than two parties to
allow all participants to arrive at a shared secret. Details about the Diffie-Hellman scheme implemented
in the BC FIPS Java API are given in NIST SP 800-56A, now at revision 2.

In our case we will just concentrate on two parties, but as with DSA, the DH algorithm requires domain
parameters and also key pairs for all participants.

Domain parameters for DH are just as expensive to generate as DSA ones and as it is a multi-party
algorithm it is very important that everyone agrees on the same domain parameter set first. Domain
parameters can be generated in a pure JCE fashion as follows.

***
## Example 40 – DH Domain Parameter Generation
`public static DHParameterSpec generateParameters()`

`throws GeneralSecurityException`

`{`

`AlgorithmParameterGenerator algGen = AlgorithmParameterGenerator.getInstance("DH", "BCFIPS");`

`algGen.init(3072);`

`AlgorithmParameters dsaParams = algGen.generateParameters();`

`return dsaParams.getParameterSpec(DHParameterSpec.class);`

`}`

***
There are also techniques for validating DH parameters – if you need access to the validation
parameters you need to make use of the BC specific class DHDomainParameterSpec instead of the
DHParameterSpec.

Having agreed on a set of parameters the next step is to generate a key pair using them. This is also
very similar to what is done for DSA.

***

## Example 41 – DH Key Pair Generation
`public static KeyPair generateKeyPair(DHParameterSpec dhParameterSpec)`

`throws GeneralSecurityException`

`{`

`KeyPairGenerator keyPair = KeyPairGenerator.getInstance("DH", "BCFIPS");`

`keyPair.initialize(dhParameterSpec);`

`return keyPair.generateKeyPair();`

`}`

***

Now that we have our key pair, and hopefully others have generated theirs, we can now try to generate
a shared secret key.


***
## Example 42 – Basic DH Key Agreement

`public static byte[] initiatorAgreementBasic(PrivateKey initiatorPrivate, PublicKey recipientPublic)`

`throws GeneralSecurityException`

`{`

`KeyAgreement agreement = KeyAgreement.getInstance("DH", "BCFIPS");`

`agreement.init(initiatorPrivate);`

`agreement.doPhase(recipientPublic, true);`

`SecretKey agreedKey = agreement.generateSecret("AES[256]");`

`return agreedKey.getEncoded();`

`}`

`public static byte[] recipientAgreementBasic(PrivateKey recipientPrivate, PublicKey initiatorPublic)`

`throws GeneralSecurityException`

`{`

`KeyAgreement agreement = KeyAgreement.getInstance("DH", "BCFIPS");`

`agreement.init(recipientPrivate);`

`agreement.doPhase(initiatorPublic, true);`

`SecretKey agreedKey = agreement.generateSecret("AES[256]");`

`return agreedKey.getEncoded();`

`}`

***

Note that the private key involved is passed to the init() method and the public key of the other party is
passed to the doPhase() method with the second parameter to doPhase(), the value true, indicating the
end of the protocol (as in that all public keys are now provided).

While this works and produces a 256 bit AES key, it really only works “properly” if at least one of the
keys is an ephemeral key. The symmetric key is derived directly from the public private key calculation
between the two parties so the derivation will always produce the same value if the same key pairs are
involved. Another issue with this approach is the key size is restricted to the size of the shared secret
calculated in the protocol. A fact which can also limit the usefulness of the result.

The answer in this case is to make use of what is called user keying material and a KDF. SP 800-56B
specifies a KDF construction called the Concatenation KDF, or in our case “CKDF” for short. The user
keying material and the use of the KDF both help mask the secret, randomise the result and allow for as
much data as is required to be generated (for sensible values of required).

## Example 43 – DH Key Agreement with a KDF

***

`public static byte[] initiatorAgreementWithKdf(PrivateKey initiatorPrivate, PublicKey recipientPublic, byte[] userKeyingMaterial)`

`throws GeneralSecurityException`

`{`

`KeyAgreement agreement = KeyAgreement.getInstance("DHwithSHA384CKDF", "BCFIPS");`

`agreement.init(initiatorPrivate, new UserKeyingMaterialSpec(userKeyingMaterial));`

`agreement.doPhase(recipientPublic, true);`

`SecretKey agreedKey = agreement.generateSecret("AES[256]");`

`return agreedKey.getEncoded();`

`}`

`public static byte[] recipientAgreementWithKdf(PrivateKey recipientPrivate, PublicKey initiatorPublic, byte[] userKeyingMaterial)`

`throws GeneralSecurityException`

`{`

`KeyAgreement agreement = KeyAgreement.getInstance("DHwithSHA384CKDF", "BCFIPS");`

`agreement.init(recipientPrivate, new UserKeyingMaterialSpec(userKeyingMaterial));`

`agreement.doPhase(initiatorPublic, true);`

`SecretKey agreedKey = agreement.generateSecret("AES[256]");`

`return agreedKey.getEncoded();`

`}`

***
Note in practice you would want at least some of the user keying material to be random, or at least
unique to the exchange, otherwise you will wind up back where you started.

Another common KDF is the one from X9.63. In the case of the BC FIPS Java API this is simply
referred to as KDF, so rather than saying “DHwithSHA384CKDF” you would drop the C and say
“DHwithSHA384KDF” if you wanted to use the KDF from X9.63.

Diffie-Hellman, like the other key establishment schemes, can also be used with key confirmation, but
in this case the variant with key confirmation actually fits reasonably well with the KeyAgreement API
provided with the JCE (the odd use of a type cast aside) although the way it is done is again very BC
centric. For a hint have a look at generateSecret().


***

## Example 44 – DH Key Agreement with Key Confirmation
`public static byte[][] initiatorAgreeKeyEstablishWithKeyConfirmation(PrivateKey initiatorPrivate, PublicKey recipientPublic, byte[] userKeyingMaterial)`

`throws GeneralSecurityException`

`{`

`KeyAgreement agreement = KeyAgreement.getInstance("DHwithSHA384CKDF", "BCFIPS");`

`agreement.init(initiatorPrivate, new UserKeyingMaterialSpec(userKeyingMaterial));`

`agreement.doPhase(recipientPublic, true);`

`AgreedKeyWithMacKey agreedKey = (AgreedKeyWithMacKey)agreement.generateSecret("CMAC[128]/AES[256]");`

`Mac mac = Mac.getInstance("CMAC", "BCFIPS");`

`mac.init(agreedKey.getMacKey());`

`DERMacData macData = new DERMacData.Builder(DERMacData.Type.UNILATERALU,ExValues.Initiator, ExValues.Recipient, null, null).build();`

`byte[] encMac = mac.doFinal(macData.getMacData());`

`agreedKey.getMacKey().zeroize(); // FIPS requirement – zero out MAC key immediately after use.`
`return new byte[][] { agreedKey.getEncoded(), encMac };`
`}`
`public static byte[][] recipientAgreeKeyEstablishWithKeyConfirmation(`
`PrivateKey recipientPrivate, PublicKey initiatorPublic, byte[] userKeyingMaterial)`
`throws GeneralSecurityException`
`{`
`KeyAgreement agreement = KeyAgreement.getInstance("DHwithSHA384CKDF", "BCFIPS");`

`agreement.init(recipientPrivate, new UserKeyingMaterialSpec(userKeyingMaterial));`

`agreement.doPhase(initiatorPublic, true);`

`AgreedKeyWithMacKey agreedKey = (AgreedKeyWithMacKey)agreement.generateSecret("CMAC[128]/AES[256]");`

`Mac mac = Mac.getInstance("CMAC", "BCFIPS");`

`mac.init(agreedKey.getMacKey());`

`DERMacData macData = new DERMacData.Builder(DERMacData.Type.UNILATERALU,`

`ExValues.Initiator, ExValues.Recipient, null, null).build();`

`byte[] encMac = mac.doFinal(macData.getMacData());`

`agreedKey.getMacKey().zeroize(); // FIPS requirement – zero out MAC key immediately after use.`

`return new byte[][] { agreedKey.getEncoded(), encMac };`

`}`

***
As you have probably guessed, the above example is using the Diffie-Hellman key agreement to
generate a 128 bit CMAC key for use with the key confirmation MAC step and a 256 bit AES key as
the shared encryption key.