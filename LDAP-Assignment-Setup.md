# LDAP Assignment Setup

This documentation includes the configuration that was done to ad01 server to allow for LDAP secure connection. Some of the tasks are not working fully so the video was broken up into two parts. submission 1/2 and submission 3/4. 

[Submission part 1](https://drive.google.com/file/d/1Z7Gyryjwf-ldxQl4BVXWyVhgDQYXzFKF/view?usp=sharing)

[Submission part 2](https://drive.google.com/file/d/1DhIsQrxDisskWiPELrXab0XTh9AOs7Q2/view?usp=sharing)

## LDAP configuration

On the linux device that requires private key use the following commands:
`openssl genrsa -aes256 -out ca.key 4096`
`openssl req -new -x509 -days 3650 -key ca.key -out ca.crt`

Send ca.crt to ad01 or whichever windows server has the active directory. On the active directory add the ca.crt to the trusted root certification section in certlm.exe. In a notepad TYPE OUT the following **Make sure that the CN is set to your active directory server**:

[Version]

Signature="$Windows NT$"

[NewRequest]

Subject = "CN=AD01-CONNOR.CONNOR.LOCAL"

KeySpec = 1

KeyLength = 2048

Exportable = TRUE

MachineKeySet = TRUE

SMIME = FALSE

PrivateKeyArchive = FALSE

UserProtected = FALSE

UseExistingKeySet = FALSE

ProviderName = "Microsoft RSA SChannel Cryptographic Provider"

ProviderType = 12

RequestType = PKCS10

KeyUsage = 0xa0


[EnhancedKeyUsageExtension]
OID = 1.3.6.1.5.5.7.3.1 ; Server Authentication

Save file as request.inf

Next run the following in cmd: certreq -new request.inf client.csr 

When completed scp the client.csr file to the Linux machine and put it in the directory of ca.key and ca.crt.

On the linux system create a file called v3ext.txt. Make sure it is in the same directory of the ca.key and ca.crt. Add the following to the v3ext.txt file:

keyUsage=digitalSignature,keyEncipherment

extendedKeyUsage=serverAuth

subjectKeyIdentifier=hash

Once completed run the following command to create a certificate from the request sent from the Windows server:

openssl x509 \

    -req -days 3650 \

    -in client.csr -CA ca.crt -CAkey ca.key -extfile v3ext.txt \

    -set_serial 01 -out client.crt

You can verify the creation of the client.crt file with: openssl x509 -in client.crt -text
SCP the client.crt file back to the Windows server when completed.

On the Windows server in command prompt add: certreq -accept client.crt

This should add the certificate to the personal certificates.

With this you can connect to the ldap using the ad01-connor.connor.local as the host and port 636.
Now it is completed!