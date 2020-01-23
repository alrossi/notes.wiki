## Get hostcert info

```
openssl x509 -enddate -noout -in hostcert.pem
openssl x509 -text -noout -in hostcert.pem
```

## Unpack p12 into pem
```
openssl pkcs12 -in path.p12 -out newfile.crt.pem -clcerts -nokeys
openssl pkcs12 -in path.p12 -out newfile.key.pem -nocerts -nodes
```