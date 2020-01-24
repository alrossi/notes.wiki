Typical get with authentication:

```
curl -L  --capath /etc/grid-security/certificates --cert /tmp/x509up_u`id -u` --cacert /tmp/x509up_u`id -u` --key  /tmp/x509up_u`id -u` -X GET -H "Accept: application/son"  https://fndcatemp1.fnal.gov:3880/api/v1/user
```