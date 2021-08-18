## Get hostcert info

```
openssl x509 -enddate -noout -in hostcert.pem
openssl x509 -text -noout -in hostcert.pem
```

## Get hostkey info

```
openssl rsa -text -noout -in hostkey.pem
```

## Unpack p12 into pem
```
openssl pkcs12 -in path.p12 -out newfile.crt.pem -clcerts -nokeys
openssl pkcs12 -in path.p12 -out newfile.key.pem -nocerts -nodes
```


See further [https://www.sslshopper.com/article-most-common-openssl-commands.html](https://www.sslshopper.com/article-most-common-openssl-commands.html)