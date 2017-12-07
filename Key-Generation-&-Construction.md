# Symmetric Key Encryption
The BC FIPS API offers both approved mode symmetric ciphers, AES and TripleDES, and also a
number of other symmetric ciphers that appear in IETF and ISO standards such as ARC4, Blowfish,
Camellia, CAST5, DES, GOST28147, IDEA, RC2, SEED, Serpent, SHACAL2, and Twofish.

The most basic place to start with symmetric key encryption is the generation of actual keys. Keys for
symmetric ciphers are simply bit strings, often without structure (DES and TripleDES are an exception
here). Broadly a key's strength is related to it bit length so it's common to see APIs referring to keys by
bits involved rather than bytes, even in a language like Java where things are predominately byte
aligned.

# Key Generation
Generating a key in the JCE is quite simple, at its most basic you just provide a key size in bits and
away you go, as follows:

***
**Example 4 – Generating an AES Key**

`public static SecretKey generateKey()`

`throws GeneralSecurityException`

`{`

 `KeyGenerator keyGenerator = KeyGenerator.getInstance("AES", "BCFIPS");`

 `keyGenerator.init(256);`

 `return keyGenerator.generateKey();`

`}`

***
In the example whatever is the default SecureRandom for the provider will be used. The
KeyGenerator.init() method can also be passed a SecureRandom where you wish to specify what
source of randomness you want and the Java API also provides provision for the use of
AlgorithmParameterSpec classes to be used to initialise key generators. In our case the bit length of the
key size will do. 

# Key Construction
Sometimes it is necessary to simply construct a key from a byte array that has been provided. The
simplest way to do this in the JCE is by using a SecretKeySpec.

***

**Example 5 – Key Construction with a SecretKeySpec**

`public static SecretKey defineKey(byte[] keyBytes)`

`{`

 `if (keyBytes.length != 16 && keyBytes.length != 24 && keyBytes.length != 32)`

 `{`

 `throw new IllegalArgumentException("keyBytes wrong length for AES key");`

 `}`

 `return new SecretKeySpec(keyBytes, "AES");`

`}`

***

The result of the defineKey() method can then be used anywhere a generated AES key would work.
