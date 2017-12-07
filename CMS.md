# CMS Signatures and Counter Signatures
CMS signatures appear in CMS signed data structures. There are two types, one which contains the
data that has been signed – the encapsulated type – and one which does not contain the data that was
signed but expects that the data will be sent separately and made available if a verification of the CMS
signature is required – the detached type. Detached signatures have a variety of uses, the most obvious
being S/MIME as they make it possible to keep the data that was signed “human readable”, rather than
converting it into an ASN.1 BER encoded blob. CMS signatures can support multiple signers, and there
is also provision for third parties to act as a counter signer for particular signers as well.

This first example shows how to generate an encapsulated signed object and then how to verify one.
The algorithm used for signing is ECDSA using the SHA-384 digest and there is a single signer
involved.
***
## Generating a CMS Encapsulated Signature

`public static byte[] createSignedObject(PrivateKey signingKey, X509Certificate signingCert, byte[] data)`

`throws GeneralSecurityException, OperatorCreationException, CMSException, IOException`

`{`

`List<X509Certificate> certList = new ArrayList<X509Certificate>();`

`CMSTypedData msg = new CMSProcessableByteArray(data);`

`certList.add(signingCert);`

`Store certs = new JcaCertStore(certList);`

`DigestCalculatorProvider digProvider =new JcaDigestCalculatorProviderBuilder().setProvider("BCFIPS").build();`

`JcaSignerInfoGeneratorBuilder signerInfoGeneratorBuilder =new JcaSignerInfoGeneratorBuilder(digProvider);`

`ContentSigner signer = new JcaContentSignerBuilder("SHA384withECDSA")`

`.setProvider("BCFIPS").build(signingKey);`

`CMSSignedDataGenerator gen = new CMSSignedDataGenerator();`

`gen.addSignerInfoGenerator(signerInfoGeneratorBuilder.build(signer, signingCert));`

`gen.addCertificates(certs);`

`// true indicates the data used to create the signature is to be included as wellreturn gen.generate(msg, true).getEncoded();`

`}`

`public static boolean verifySignedObject(byte[] cmsSignedData)`

`throws GeneralSecurityException, OperatorCreationException, CMSException`

`{`

`CMSSignedData signedData = new CMSSignedData(cmsSignedData);`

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

The passing of the parameter value true to the gen.generate() method in the createSignedObject()
method is what determines that the data is encapsulated in the signature. You can also see in
createSignedObject() that the signer is added by creating a JcaSignerInfoGeneratorBuilder and using
the private key and its associated certificate to provide the arguments to the build() method on the
builder. In the case of createSignedObject() we also add the signer's certificate to the generator so that
it will be included in the CMS signed data. This will result in CMS signed data object that is self
contained, at least to the point where the signer's signature can be verified. Note you would still want to
check the provenance of the certificate.

The verifySignedObject() method in the example shows one approach for verifying at least one
signature in a CMS signed data object. CMSSignedData.getCertificates() returns the certificates that
were stored as part of the signature generation process. Note that that there are no guarantees that
certificates appropriate to verifying the signer signatures will be in a CMS signed data object unless
you have a prior agreement with the party that created the original signed data object. In this case we
do have the certificate and we can use the Signer Identifier (SID) attached to the SignerInformation
object to retrieve the correct certificate for verifying the signature. Once we have done that we can use
an appropriately configured SignerInfoVerifierBuilder (in this case the
JcaSimpleSignerInfoVerifierBuilder) to verify the signature (or not).

Creating a detached signature follows the same steps as creating an encapsulated one. You can see the
difference at the end of the createDetachedSignature() method – we do not pass true to generate().
Likewise there is a small difference in the verifyDetachedData() method from what we saw earlier. The
data that was signed has to be passed in to the constructor of the CMSSignedData object.

***
## Generating and Verifying a CMS Detached Signature

`public static byte[] createDetachedSignature(PrivateKey signingKey, X509Certificate signingCert, byte[] data)`

`throws GeneralSecurityException, OperatorCreationException, CMSException, IOException`

`{`

`List<X509Certificate> certList = new ArrayList<X509Certificate>();`

`CMSTypedData msg = new CMSProcessableByteArray(data);`

`certList.add(signingCert);`

`Store certs = new JcaCertStore(certList);`

`DigestCalculatorProvider digProvider = new JcaDigestCalculatorProviderBuilder().setProvider("BCFIPS").build();`

`JcaSignerInfoGeneratorBuilder signerInfoGeneratorBuilder =new JcaSignerInfoGeneratorBuilder(digProvider);`

`ContentSigner signer = new JcaContentSignerBuilder("SHA384withECDSA")`

`.setProvider("BCFIPS").build(signingKey);`

`CMSSignedDataGenerator gen = new CMSSignedDataGenerator();`

`gen.addSignerInfoGenerator(signerInfoGeneratorBuilder.build(signer, signingCert));`

`gen.addCertificates(certs);`

`return gen.generate(msg).getEncoded();`

`}`

`public static boolean verifyDetachedData(byte[] cmsSignedData, byte[] data)`

`throws GeneralSecurityException, OperatorCreationException, CMSException`

`{`

`CMSSignedData signedData = new CMSSignedData(`

`new CMSProcessableByteArray(data), cmsSignedData);`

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

We will meet the SignerInfoGeneratorBuilder and SignerInfoVerifierBuilder objects again when we
look at S/MIME later in this chapter.

Counter signatures are different from regular ones as the process of creating one involves the signature
of another signer, rather than the data that was signed in the first place. We can see this reflected in the
first line of the example – a CMSSignedData object is created first, and then the SignerInformation
object, representing the original signer, is extracted. After that a generator is constructed but given the
original signer as input instead of data, and then the signer resulting from that is retrieved and added to
the original signer. Finally a new generator is created to bundle the modified signer and the data
together and the resulting CMSSignedData object is encoded and returned.

***
## Generating a CMS Counter Signature
![](https://cdn1.savepice.ru/uploads/2017/12/7/c5821be082c2003a7d3a56356a22094b-full.png)

***
You can see verifying a counter signature is a two step process as well, starting with the CMS signed
data, you find the signer of interest, and then get the counter signatures present on it. After that it is like
verifying any other CMS signer.
