## Do I need to deploy the Lithnet Access Manager Agent?
The Lithnet Access Manager Agent is only required if
1. You want your local admin passwords encrypted in the directory
2. You want to store previous local admin passwords in the directory
3. You want to automatically add a JIT access group based on the name of the computer to the local administrators group

If you want to use Access Manger web app to access Microsoft LAPS passwords, you do not need to use the Access Manager Agent.

If you want to use the JIT feature of AMS, and you have another mechanism of adding the JIT access group to the local administrators group of the computer, you do not need to use the Access Manager Agent.

## How are directory passwords encrypted?
Lithnet Access Manager uses public-key cryptography to protect directory passwords. The Access Manager Service (AMS) creates a public and private key pair (RSS-PSS 4096-bit), and publishes the public key to the directory, and stores the private key in the service certificate store.

The encryption certificate is located in the Configuration naming context, in the `caCertificate` attribute of an object with the name `CN=AccessManagerConfig,CN=Lithnet,CN=Services,CN=Configuration,DC=X`

The Access Manager agent (AMA) obtains the encryption certificate from this location in the directory. It then generates a unique encryption key and uses AES-CBC-256 to encrypt the password with this key. The AES key is encrypted with the public key of the encryption certificate, and the resulting blob converted to base-64 text and stored in the directory, along with the thumbprint of the certificate used to encrypt the key material.

## Can I use a HSM or something else to store my encryption certificates?
Yes. 