Trustroots cert is from [Namecheap](https://www.namecheap.com) (The discount 2$ one)

To generate a pair of private key and public Certificate Signing Request (CSR), run:
```bash
openssl req -nodes -newkey rsa:2048 -keyout trustroots_org.key -out trustroots_org.csr
```
[Read more](https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/1/19/csr-generation-using-openssl-apache-wmod_ssl-nginx-os-x)

Put `trustroots.org` as Common Name (CN).

Send contents from `trustroots_org.csr` to Namecheap with their tools. 

After receiving certs from namecheap, bundle files from the zip together:
```bash
cat COMODORSADomainValidationSecureServerCA.crt COMODORSAAddTrustCA.crt AddTrustExternalCARoot.crt  > trustroots_org.ca-bundle
```

Put bundle file at the server to `/etc/ssl/certs/trustroots_org.ca-bundle`
Put key file at the server to `/etc/ssl/private/trustroots_org.key`

Ensure `/etc/nginx/conf.d/trustroots.org.conf` has https setup.

[Read more](https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/789/37/)