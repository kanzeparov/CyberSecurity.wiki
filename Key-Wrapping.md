Key wrapping is what we are doing when we encrypt one key using another. As this is a common
occurrence it is not surprising there are some standard ways of doing it. NIST provide standards for use
with symmetric key algorithms such as AES and the RSA algorithm – although in the case of RSA, the
NIST terminology used describes the wrapping function in connection with key transport.

The main thing to keep in mind with key wrapping is that it is madness to wrap a key which is expected
to have a particular security strength with one that does not at least have the equivalent security
strength (a higher one is clearly better, but sometimes we have to do what we can).

# Using Symmetric Keys for Wrapping

The simplest techniques for key wrapping are based around the use of symmetric keys. They are
documented in NIST SP 800-38F. The approach is superior to simply encrypting a key as it also
includes some checksum information, the idea being there is a reasonable chance that an error will be
detected if an attempt is made to unwrap a previously wrapped key with the wrong key, or an attempt is
made to feed garbage into the key unwrapping algorithm instead.

Like regular encryption the key wrapping algorithms have to contend with the fact that block ciphers
work with block aligned data. For that reason SP 800-38F offers two alternatives, one without padding
which requires block aligned keys (where a block is half the block size of the cipher), and one with
padding for non-block aligned keys.

This example shows the use of AES key wrapping, as defined in SP 800-38F.

***
## Example 34 – Wrapping without Padding
`public static byte[] wrapKey(SecretKey key, SecretKey keyToWrap)`

`throws GeneralSecurityException`

`{`

`Cipher cipher = Cipher.getInstance("AESKW", "BCFIPS");`

`cipher.init(Cipher.WRAP_MODE, key);`

`return cipher.wrap(keyToWrap);`

`}`

`public static Key unwrapKey(SecretKey key, byte[] wrappedKey)`

`throws GeneralSecurityException`

`{`

`Cipher cipher = Cipher.getInstance("AESKW", "BCFIPS");`

`cipher.init(Cipher.UNWRAP_MODE, key);`

`return cipher.unwrap(wrappedKey, "AES", Cipher.SECRET_KEY);`

***

This example shows the use of AES key wrapping with padding, also as defined in SP 800-38F.


***
## Example 35 – Wrapping with Padding

`public static byte[] wrapKeyWithPadding(SecretKey key, SecretKey keyToWrap)`

`throws GeneralSecurityException`

`{`

`Cipher cipher = Cipher.getInstance("AESKWP", "BCFIPS");`

`cipher.init(Cipher.WRAP_MODE, key);`

`return cipher.wrap(keyToWrap);`

`}`

`public static Key unwrapKeyWithPadding(SecretKey key, byte[] wrappedKey)`

`throws GeneralSecurityException`

`{`

`Cipher cipher = Cipher.getInstance("AESKWP", "BCFIPS");`

`cipher.init(Cipher.UNWRAP_MODE, key);`

`return cipher.unwrap(wrappedKey, "AES", Cipher.SECRET_KEY);`

`}`

***

Note that in both cases we are using Cipher.WRAP_MODE and Cipher.UNWRAP_MODE rather than
Cipher.ENCRYPT and Cipher.DECRYPT. This allows us to pass an actual key on wrapping and to
return a key from the cipher doing the unwrapping, rather than just a block of bytes which we would
then need to convert into a key.

# Using RSA KEM for Wrapping
The second RSA based technique given in SP 800-56B is the one based on Key Encapsulation
Mechanism (KEM). The difference between the RSA KEM and the RSA OAEP is that is the case of
RSA KEM it is key material which is transmitted to the recipient by the initiator, not an actual key, or
keys. When RSA KEM is used, both sides use the generated key material to them make the keys that
they use. As the RSA key involved is encrypting a block of random data RSA KEM actually has a
tighter security proof than RSA OAEP.

RSA KEM key transport also uses the cipher API, but in this case a wrapping key is generated from the
key material and used to wrap the actual key that is sent. The example below shows the use of AES-256
KW with RSA KEM.

***
## Example 38 – RSA KEM Based Key Wrapping

`public static byte[] kemKeyWrap(PublicKey rsaPublic, SecretKey secretKey)`

`throws GeneralSecurityException`

`{`

`Cipher c = Cipher.getInstance("RSA-KTS-KEM-KWS", "BCFIPS");`

`c.init(Cipher.WRAP_MODE, rsaPublic,new KTSParameterSpec.Builder(NISTObjectIdentifiers.id_aes256_wrap.getId(), 256).build());`

`return c.wrap(secretKey);`

`}`

`public static Key kemKeyUnwrap(PrivateKey rsaPrivate, byte[] wrappedKey)`

`throws GeneralSecurityException`

`{`

`Cipher c = Cipher.getInstance("RSA-KTS-KEM-KWS", "BCFIPS");`

`c.init(Cipher.UNWRAP_MODE, rsaPrivate,new KTSParameterSpec.Builder(NISTObjectIdentifiers.id_aes256_wrap.getId(), 256).build());`

`return c.unwrap(wrappedKey, "AES", Cipher.SECRET_KEY);`

`}`

***
In this case, the secret key passed in will be wrapped using an AES key generated as a result of the
RSA KEM process. This is also the technique documented in RFC 5990 and is available in the BC
CMS API found in the bcpkix jar.
