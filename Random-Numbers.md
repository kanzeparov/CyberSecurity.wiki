# Random Numbers

In many ways the topic of random numbers is the most important thing in cryptography. Where we get
random values from and what we do with them in key and IV generation is fundamental to the security
of any application. You might be surprised to see IV generation mentioned, but even careless
generation of IVs can cause trouble – with algorithms like GCM it is even regarded as fatal.

The primary NIST standard dealing with random numbers is NIST Special Publication 800-90A
“Recommendation for Random Number Generation Using Deterministic Random Bit Generators”-
now at revision 1. SP 800-90A describes three different deterministic random bit generators (DRBGs),
as well as the security levels that you can expect with them. At the current time the DRBGs described
in SP 800-90A can be treated as “equals” in the respect of how good they are where both
implementations have the same security level. Which DRBG you choose is in many ways dependent on
what the algorithm support for a particular platform is. This is worth keeping in mind, as while in the
case of this book, we are discussing the full release of the BC FIPS APIs for Java, the BC APIs are
designed to be easy to subset, so you may run into reduced versions of them in practice. In addition to
the NIST DRBG the BC APIs also offer the DRBG from X9.31 (this is switched off in approved
mode).

The three DRBGs types defined fall into the classes of hash (message digest) based, HMAC based, and
cipher based. In all cases the primitives involved are used to define mixing functions designed to
stretch out seed material and (hopefully) remove any biases that might have been in the seed material to
start with.

The Bouncy Castle FIPS API provides implementations of all three. In this case we will just look at the
use of the HMAC SHA512 based one. In terms of setup the others are similar, and as the HMAC
SHA512 one is a DRBG with 256 bits of security associated with it, it is a good one to look at.

***
# Creating DRBG Based SecureRandoms
NIST approaches the problem of creating a DRBG from the respect of providing an entropy source and
then a mixing function to stretch it out. In the following example, we are creating a DRBG which might
be suitable for use with the creation of initialisation vectors (IVs) or other similar random data, such as
nonces.

***

**Example 1 – Creating a FIPS Approved SecureRandom**

`public static SecureRandom buildDrbg()`

`{`

 `EntropySourceProvider entSource = new BasicEntropySourceProvider(new SecureRandom(), true);`

 `FipsDRBG.Builder drgbBldr = FipsDRBG.SHA512_HMAC.fromEntropySource(entSource).setSecurityStrength(256).setEntropyBitsRequired(256);`

 `return drgbBldr.build(ExValues.Nonce, false);`

`}`

***


In this case the generateSeed() method of a regular SecureRandom is used as the entropy source. This 
should make use of whatever entropy source the JVM running the code is configured for.

The next thing to note in the example is that the SecureRandom is not created via the Java provider
mechanism. This is because the SecureRandom returned is an extension of the regular SecureRandom
class called FipsSecureRandom. In this case an extension class was necessary as a NIST DRBG
requires methods such as FipsSecureRandom.reseed() which are not available on SecureRandom (in
this case even SecureRandom.setSeed() is not really a suitable candidate).

The second thing to note is the false parameter value on the FipsDRBG.Builder.build() method. This
refers to the “prediction resistance” required of the constructed DRBG. In this case we are willing to
assume that the DRBG function will do a good job producing a random stream and that's enough. In the
case of keys or components of keys we need a higher standard to be reached so we set “prediction
resistance” to true as in the following example.


***
**Example 2 – Creating a FIPS Approved SecureRandom for Keys**

`public static SecureRandom buildDrbgForKeys()`

`{`

 `EntropySourceProvider entSource = new BasicEntropySourceProvider(new SecureRandom(), true);`

 `FipsDRBG.Builder drgbBldr = FipsDRBG.SHA512_HMAC.fromEntropySource(entSource).setSecurityStrength(256).setEntropyBitsRequired(256).setPersonalizationString(ExValues.PersonalizationString);`

 `return drgbBldr.build(ExValues.Nonce, true);`

`}`

In this case there are two interesting differences between the construction of the SecureRandom in
example 1 and the construction of the DRBG in example 2. The first is the passing of true as the
parameter value for prediction resistance and the second is the use of the setPersonalizationString
method. The personalization string is an example “hedging ones bet” so as to reduce the likelihood of
two DRBGs somehow producing the same key stream where the entropy source turns out to be similar.
As a value the personalization string can be secret, although needn't be. Primarily it needs to be unique.
SP 800-90A discusses this further, and also the topic of other fields, one called additional input, which
can also be used to enhance the basic entropy being provided to the DRBG on a reseed, and the nonce
which helps further distinguish the DRBG.

# Configuring a Default SecureRandom

In the case where the JCA/JCE provider is not used, it is difficult for the API to work out what to use
for a source of randomness. Examples of where unexpected randomness requirements can come up
include things like RSA blinding and, in the case of the BC FIPS API, rather than relying on “new
SecureRandom()” the API executes a call to CryptoServicesRegistrar.getSecureRandom() which will
throw an exception if a default has not been provided. A default SecureRandom can be set using
CryptoServicesRegistrar.setSecureRandom as shown below.

***
**Example 3 – Configuring the Default SecureRandom**

`public static void setDefaultDrbg()`

`{`

 `EntropySourceProvider entSource = new BasicEntropySourceProvider(new SecureRandom(), true);`

 `FipsDRBG.Builder drgbBldr = FipsDRBG.SHA512.fromEntropySource(entSource).setSecurityStrength(256).setEntropyBitsRequired(256);`

 `CryptoServicesRegistrar.setSecureRandom(drgbBldr.build(ExValues.Nonce, true));`

`}`


***

Finally, where a default random is provided, it will also be used by the provider rather than the provider
building its own. You can get access to the default JCE SecureRandom by using:

`SecureRandom defaultRandom = SecureRandom.getInstance("DEFAULT", "BCFIPS");`

***


***
