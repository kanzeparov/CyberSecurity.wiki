# Key Establishment Using RSA
There are two additional options for RSA OAEP and RSA KEM detailed SP 800-56B which do not
actually mesh very well with the Cipher API in Java. These are both related to the version of the
algorithms using key confirmation. Both these approaches require the use of BC FIPS specific classes
as the overlap between the approach and the JCE API is a little bit tenuous.

We will look at the RSA OAEP. In this case, from the BC FIPS Java world view, RSA OAEP crosses
the line between key wrapping and key establishment when key confirmation is added. Key
confirmation also involves transferring a MAC key with the key being transported. In the case of key
confirmation the MAC key is then used by the recipient to send a MAC back to the send of the
wrapped key to allow the sender of the key to confirm that the recipient (and possibly only the
recipient) correctly received the key.

The following example shows OAEP with key confirmation. Note in this case the API used is based
around the SecretKeyFactory as we generate both the key to be established and the MAC key as part of
the OAEP key transport operation. Also note the call to the macKey.zeroize() method – this is the only
place in the BC FIPS Java API where a key object is mutable. This is required by SP 800-56B as
ideally the MAC key is forcibly erased as soon as it has been recovered and used.

***
## Example 39 – OAEP Key Establishment with Key Confirmation

`public static byte[][] initiatorOaepKeyEstablishWithKeyConfirmation(PublicKey rsaPublic)`

`throws GeneralSecurityException`

`{`

`SecretKeyFactory kemFact = SecretKeyFactory.getInstance("RSA-KTS-OAEP", "BCFIPS");`

`KTSGenerateKeySpec kemParams = new KTSGenerateKeySpec.Builder(rsaPublic, "AES", 256).withMac("HmacSHA384", 384).build();`

`KTSKeyWithEncapsulation encapsKey = (KTSKeyWithEncapsulation)kemFact.generateSecret(kemParams);`

`ZeroizableSecretKey macKey = encapsKey.getMacKey();`

`Mac mac = Mac.getInstance(macKey.getAlgorithm(), "BCFIPS");`

`mac.init(macKey);`

`DERMacData macData = new DERMacData.Builder(DERMacData.Type.UNILATERALU,ExValues.Initiator, ExValues.Recipient, null, encapsKey.getEncapsulation()).build();`

`byte[] encMac = mac.doFinal(macData.getMacData());`

`macKey.zeroize(); // FIPS requirement`
`return new byte[][] { encapsKey.getEncoded(), encapsKey.getEncapsulation(), encMac };`

`}`

`public static byte[][] recipientOaepKeyEstablishWithKeyConfirmation(PrivateKey rsaPrivate,byte[] encapsulation)`

`throws GeneralSecurityException`

`{`

`SecretKeyFactory kemFact = SecretKeyFactory.getInstance("RSA-KTS-OAEP", "BCFIPS");`

`KTSExtractKeySpec kemParams = new KTSExtractKeySpec.Builder(rsaPrivate, encapsulation,"AES", 256).withMac("HmacSHA384", 384).build();`

`KTSKeyWithEncapsulation encapsKey = (KTSKeyWithEncapsulation)kemFact.generateSecret(kemParams);`

`ZeroizableSecretKey macKey = encapsKey.getMacKey();`

`Mac mac = Mac.getInstance(macKey.getAlgorithm(), "BCFIPS");`

`mac.init(macKey);`

`DERMacData macData = new DERMacData.Builder(DERMacData.Type.UNILATERALU,ExValues.Initiator, ExValues.Recipient, null, encapsKey.getEncapsulation()).build();`

`byte[] encMac = mac.doFinal(macData.getMacData());`

`macKey.zeroize(); // FIPS requirement`

`return new byte[][] { encapsKey.getEncoded(), encapsKey.getEncapsulation(), encMac };`

`}`

***
You can see that the process divides into 3 steps. On the initiator side there is the use of the
KTSGenerateKeySpec and the SecretKeyfactory to produce a secret key and a MAC key as well as the
data to send to the receiver. On the recipient side the encapsulation and the recipient private key is used
to create a KTSExtractKeySpec and the SecretKeyFactory is then used to recover the secret key and the
MAC key. As this is for an example, both the initiator and the recipient then go ahead and calculate
MAC which are returned by the function.

If you try this example and check the return values you should find the MAC calculations produced the
same tag. In real use the recipient would send the MAC back to the initiator in order to show that the
key has now being successfully established. There are additional guidelines, which are worth reading,
for constructing the MAC data that are given in SP 800-56B. The BC DERMacData class is provided to
make the construction of the MAC data easier to perform.
