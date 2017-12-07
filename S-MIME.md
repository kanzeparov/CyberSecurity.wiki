# S/MIME Signed Data
S/MIME is built directly on top of CMS. Signed S/MIME objects can be either encapsulated or
detached in which case a MIME multipart object is used and the content being signed is in one part,
with the signature following in the next part. The advantage of the multipart format is that a reader of
the message does not have to be able to decode the actual signed message, so a reader without the
ability to process the signature can still read the signed data.

Detached signatures have a MIME type of “application/pkcs7-signature” and encapsulated signatures
have a MIME type of “application/pkcs7-mime”.

The following example shows how to create a S/MIME signed object with a detached signature, so a
multipart message. As part of this process the createSignedMultipart() method also includes an
SMIMECapabilitiesAttribute. The capabilities attribute is used to tell the recipient of the S/MIME
message some details about what the capabilities of the originator of the message are. This information
is useful where the receiver wishes to send a reply. The capabilities attribute is created in the
generateSignedAttributes() method.
***
## Creating and Verifying an S/MIME Signed Multipart

`private static ASN1EncodableVector generateSignedAttributes()`

`{`

`ASN1EncodableVector signedAttrs = new ASN1EncodableVector();`

`SMIMECapabilityVector caps = new SMIMECapabilityVector();`

`caps.addCapability(SMIMECapability.aES128_CBC);`

`caps.addCapability(SMIMECapability.aES192_CBC);`

`caps.addCapability(SMIMECapability.aES256_CBC);`

`signedAttrs.add(new SMIMECapabilitiesAttribute(caps));`

`return signedAttrs;`

`}`

`public static MimeMultipart createSignedMultipart(PrivateKey signingKey, X509Certificate signingCert, MimeBodyPart message)`

`throws GeneralSecurityException, OperatorCreationException, SMIMEException, IOException`

`{`

`List<X509Certificate> certList = new ArrayList<X509Certificate>();`

`certList.add(signingCert);`

`Store certs = new JcaCertStore(certList);`

`ASN1EncodableVector signedAttrs = generateSignedAttributes();`

`signedAttrs.add(new Attribute(CMSAttributes.signingTime, new DERSet(new Time(new Date()))));`

`SMIMESignedGenerator gen = new SMIMESignedGenerator();`

`gen.addSignerInfoGenerator(new JcaSimpleSignerInfoGeneratorBuilder().setProvider("BCFIPS").setSignedAttributeGenerator(new AttributeTable(signedAttrs)).build("SHA384withRSAandMGF1", signingKey, signingCert));`

`gen.addCertificates(certs);`

`return gen.generate(message);`

`}`

`public static boolean verifySignedMultipart(MimeMultipart signedMessage)`

`throws GeneralSecurityException, OperatorCreationException,`
`CMSException, SMIMEException, MessagingException`
`{`

`SMIMESigned signedData = new SMIMESigned(signedMessage);`

`Store certStore = signedData.getCertificates();`

`SignerInformationStore signers = signedData.getSignerInfos();`

`Collection c = signers.getSigners();`

`Iterator it = c.iterator();`

`while (it.hasNext())`

`{`

`SignerInformation signer = (SignerInformation)it.next();`

`Collection certCollection = certStore.getMatches(signer.getSID());`

`Iterator certIt = certCollection.iterator();`

`X509CertificateHolder cert = (X509CertificateHolder)certIt.next();`

`if (!signer.verify(new JcaSimpleSignerInfoVerifierBuilder().setProvider("BCFIPS").build(cert)))`

`{`

   `return false;`

`}`

`}`

`return true;`

`}`

***
Not surprisingly, once you take into account the use of the JavaMail library, the create and verify
method look just like the equivalents for the CMS signed data case. It is just the case that the
underlying carrier for the data has changed as the data is now one part of a two part message.
# S/MIME Encrypted Data
Creating encrypted, or enveloped, data using S/MIME also follows the same procedure as with CMS.

Encrypted, or enveloped, data has the MIME type “application/pkcs7-mime”. You will probably notice
this is the same as for encapsulated signed data. In this case the two are distinguished using an
additional attribute “smime-type”. For this situation smime-type will be set equal to “enveloped-data”,
whereas in the case of encapsulated signed data the smime-type attribute will be equal to “signed-data”.

In this example we are using a key transport recipient but any valid CMS recipient, or recipients, can be
used instead if the receivers of the S/MIME message are capable of processing them.

***
## Creating and Processing S/MIME Encrypted Messages
![](https://cdn1.savepice.ru/uploads/2017/12/7/9e85f9a75428fb29da696050627a1a80-full.png)

***
It is worth also noting that often with S/MIME enveloped messages there will normally be at least two
recipients – usually the originator of the message will add themselves as a recipient as well as it will
make it possible for them to decrypt the message they sent at a later date. While it is not done in the
example, for the key transport originator, it is just a matter of adding another
JceKeyTransRecipientInfoGenerator built around the originator's certificate.

Occasionally you will also want to sign a message, encrypt the result, and then send that. In this case
you need to create the signed multipart first, and then encrypt it - following the principal of “sign what
you mean, encrypt what you mean to protect”. The main thing to deal with here is how JavaMail needs
to present the signed multipart for encryption – it needs to be placed into another MimeBodyPart object
and then that is passed for encryption. If you look at the create method in the example you will see how
that is done.
