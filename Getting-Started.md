_This chapter provides a quick look at set up and configuration of the Bouncy Castle FIPS Java
provider._

***

***


# Provider Installation
The Bouncy Castle FIPS Java provider can either be installed via the java.security JVM configuration
file or during execution. If you install it via the java.security file you will need to add:

`security.provider.X=org.bouncycastle.jcajce.provider.BouncyCastleFipsProvider`

where X is the priority number for the Bouncy Castle FIPS Java provider.

You can add the provider during execution by using the following imports:

`import java.security.Security`
`import org.bouncycastle.jcajce.provider.BouncyCastleFipsProvider`

and then adding a line similar to:

`Security.addProvider(new BouncyCastleFipsProvider())`

Once the provider is added, it can be referenced in your code using the provider name “BCFIPS”.

***

# Provider Configuration
If no SecureRandom has been specified using CryptoServicesRegistrar.setSecureRandom() the provider
class will generate a FIPS compliant DRBG based on SHA-512. It is also possible to configure the
DRBG by passing a string as a constructor argument to the provider via code, or the java.security
configuration file.
At the moment the configuration string is limited to setting the DRBG. The configuration string must
always start with "C:" and finish with "ENABLE{ALL};". The command for setting the actual DRBG
type is DEFRND so a configuration string requesting the use of a SHA1 DRBG would look like:

`C:DEFRND[SHA1];ENABLE{ALL};`

Possible values for the DRBG type are **"SHA1", "SHA224", "SHA256", "SHA384", "SHA512",**
**"SHA512(224)", "SHA512(256)", "HMACSHA1", "HMACSHA224", "HMACSHA256",**
**"HMACSHA384", "HMACSHA512", "HMACSHA512(224)", "HMACSHA512(256)",**
**"CTRAES128", "CTRAES192", CTRAES256", and "CTRDESEDE".**

The default DRBG will be setup with prediction resistance set to true. In situations where the amount
of entropy is constrained the default DRBG can be configured to use an entropy pool based on a SHA-
512 SP 800-90A DRBG. To configure this use:

`C:HYBRID;ENABLE{ALL};`

or include the string "HYBRID;" in the previous command string setting the DRBG. After initial
seeding the entropy pool will start a reseeding thread which it will begin polling once 20 samples have
been taken since the last seeding and will do a reseed as soon as new entropy bytes are returned.
The provider will also normally try to prevent RSA keys being used for both signing and encryption.
This check can be turned off by running the JVM with the property

`org.bouncycastle.rsa.allow_multi_use=true`

There are other configuration properties available, as well as several permissions that can be set if the
provider is being run under a security manager. Details on this can be found in the appendices of the
User Guide.

***


# Finally
The provider jar itself has no external dependencies, but it cannot be used in the same JVM as the
regular Bouncy Castle provider. The classes in the two jar files do not get along.
There are also FIPS specific versions of the bcpkix, bcpg, and bcmail jars. Strictly speaking these are
only required in a situation where the lack of the classes required to resolve the “.bc.” operators in the
jars may cause issues, such as in use with OSGI containers. We still recommend using the FIPS specific
versions to avoid any accidental “class not found” issues being introduced during the application
development process. As with the regular bcmail jar, the FIPS specific bcmail jar also requires the
JavaMail API and its dependencies.

***

***
