Trustroots cert is from [Namecheap](https://www.namecheap.com) (The discount 2$ one)

To generate a pair of private key and public Certificate Signing Request (CSR), run:
```bash
openssl req -nodes -newkey rsa:2048 -keyout trustroots_org.key -out trustroots_org.csr
```
[Read more](https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/1/19/csr-generation-using-openssl-apache-wmod_ssl-nginx-os-x)

Put `trustroots.org` as Common Name (CN).

It should look like this:
```bash
Generating a 2048 bit RSA private key
..................................+++
.........................+++
writing new private key to 'trustroots_org.key'
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:GB
State or Province Name (full name) [Some-State]:CHESHIRE
Locality Name (eg, city) []:STOCKPORT
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Trustroots Foundation
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:trustroots.org    
Email Address []:

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
```

Send contents from `trustroots_org.csr` to Namecheap with their tools. 

After receiving certs from namecheap, bundle files from the zip together:
```bash
cat COMODORSADomainValidationSecureServerCA.crt COMODORSAAddTrustCA.crt AddTrustExternalCARoot.crt  > trustroots_org.ca-bundle
```

Put bundle file at the server to `/etc/ssl/certs/trustroots_org.ca-bundle`
Put key file at the server to `/etc/ssl/private/trustroots_org.key`

Ensure `/etc/nginx/sites-available/trustroots_org.conf` has correct https setup.

[Read more](https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/789/37/)