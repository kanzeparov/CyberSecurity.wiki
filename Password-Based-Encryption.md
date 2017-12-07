There are a number of mechanisms available for converting passwords into secret keys, they appear in
association with applications like OpenSSL, as well as standards such as PKCS#5 and PKCS#12. The
BC FIPS Java module offers just NIST standards in approved mode, as well as a few of the others in
non-approved mode. The NIST standard for converting passwords to keys, specifically for key storage
is described in NIST SP 800-132, part 1. It is the same algorithm as described in PKCS#5 Scheme 2
(RFC 2898).

The NIST password based key derivation function (PBKDF) is based around the use of HMACs with
both SHA-1 and the SHA-2 family digests regarded as acceptable. The best way to generate one of
these keys in the JCE is via a SecretKeyFactory.

***

## Example 60 – Password Based Key Generation

`public static SecretKey makePbeKey(char[] password)`

`throws GeneralSecurityException`

`{`
`SecretKeyFactory keyFact = SecretKeyFactory.getInstance("HmacSHA384", "BCFIPS");`

`SecretKey hmacKey = keyFact.generateSecret(new PBEKeySpec(password, Hex.decode("0102030405060708090a0b0c0d0e0f10"), 1024, 256));`

`return new SecretKeySpec(hmacKey.getEncoded(), "AES");`

`}`

***
In this example we are using a HMAC based on SHA-384 to generate a 256 bit AES key, which we
create via a SecretKeySpec. The example shows a fixed salt and iteration count as well. While you
might have a fixed iteration count it would be unusual to have a fixed salt as you would run the risk of
having the two things encrypted with the same password producing the same encryption key,
something which may well result in a pattern that would stand out to a third-party observer.