Time-Stamp Protocol (TSP) is defined in RFC 3161 and has become increasing important over the last
few years as all us have to grapple with the “horror” of valid certificates expiring. The idea behind it is
fairly simple, you just get a trusted third-party to issue a longer term signature testifying that you sent it
a particular hash at a particular time. Assuming the hash represents a particular blob or document, and
assuming the hash function is otherwise secure, you can then testify that the blob or document really
was that value on the particular time.

The feature of TSP is you do not have to send the data that the hash the time-stamp server signs is
based on. It keeps the protocol small and makes it easier to both request and provide time-stamps. It is
easy to time-stamp previously time-stamped data as well.

Our first example shows how to create a basic TSP request.

***
## Creating a TSP Request
`public static byte[] createTspRequest(byte[] sha384Hash)`

`throws IOException`

`{`

`TimeStampRequestGenerator reqGen = new TimeStampRequestGenerator();`

`return reqGen.generate(TSPAlgorithms.SHA384, sha384Hash).getEncoded();`

`}`
***
As you can see it is quite straight forward. What hash you might use depends on what you have
available and may also depend on what the server is willing to process, but in this case we are using
SHA-384. Sometimes you want the server to include its TSP verification certificate in the response as
well. To do this you should also add:

`eqGen.setCertReq(true);`

to the request generation. TSP responses are based on CMS signed data and some applications are not
capable of verifying a CMS signed data object where the signer has not included its signing certificates.
If you are having an issue with a TSP response and a third party application, the first thing worth
checking is the presence of the TSP server's time-stamp verification certificate.

After some initial set up creating a TSP response involves creating a TimeStampTokenGenerator and
then using that to create the TSP response with a TimeStampResponseGenerator.

***

## Creating a TSP Response
![](https://cdn1.savepice.ru/uploads/2017/12/7/2d76d890181d61d948766781a5f41895-full.png)

***
In our example we have added our TSP server's certificate to the response, so this example would be
suitable for a client requesting the server to include it's certificate. The only piece of real weirdness is
the example is the OBJECT IDENTIFIER with the value 1.2 that is passed to the token generator's
constructor.

As part of creating a TSP token a TSP server is also meant to specify what policy it created the TSP
token under. This is usually server specific and defined using an OBJECT IDENTIFIER issued under
an OID branch controlled by the server's owners. The policy oid will normally be associated with an
actual document that details how the TSP server will deal with a particular time-stamp request. RFC
3628 provides requirements for a baseline time-stamp policy for a TSP server.

Verifying a TSP response is also very simple code wise. The validate method will also check the
criteria given in RFC 3161 to ensure that the time-stamp response is properly created.

***

## Verifying a TSP Response
`public static boolean verifyTspResponse(X509Certificate tspCertificate, byte[] encResponse)`

`throws IOException, TSPException, OperatorCreationException`

`{`

`TimeStampResponse tsResp = new TimeStampResponse(encResponse);`

`TimeStampToken tsToken = tsResp.getTimeStampToken();`

`tsToken.validate(new JcaSimpleSignerInfoVerifierBuilder()`

`.setProvider("BCFIPS").build(tspCertificate));`

`return true;`

`}`
***
The last thing to look at with TSP is how to add a TSP response to a CMS signature as they can be used
to provide an additional warranty for the validity of one or more of the signers on the signature. In the
case of time-stamping a signer, adding a time-stamp involves the addition of an unsigned attribute with
the OID label of id-aa-signatureTimeStampToken.

The following example shows how to create the attribute, add it to a signer, and then verify the timestamp
on the signer at a later stage.
***


## Adding a TSP Response to a CMS Signature
![](https://cdn1.savepice.ru/uploads/2017/12/7/932d730acbe2556ba405a86ac378d82d-full.png)
![](https://cdn1.savepice.ru/uploads/2017/12/7/1e6e27477f402448558d0cd15980ed5d-full.png)
***

