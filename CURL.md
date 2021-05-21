Typical get with authentication:

```
curl -L  --capath /etc/grid-security/certificates --cert /tmp/x509up_u`id -u` --cacert /tmp/x509up_u`id -u` --key  /tmp/x509up_u`id -u` -X GET -H "Accept: application/son"  https://fndcatemp1.fnal.gov:3880/api/v1/user
```


## TPC PULL
```
time curl -D- --capath /etc/grid-security/certificates --cert /tmp/x509up_u`id -u` --cacert /tmp/x509up_u`id -u` --key  /tmp/x509up_u`id -u` -X COPY -H 'Source: https://fndcatemp2.fnal.gov:2880/pnfs/fs/usr/test/arossi/volatile/data-Thu-May-20-13:14:54-CDT-2021' https://fndcatemp2.fnal.gov:2881/pnfs/fs/usr/test/arossi/volatile/data-`date | tr ' ' '-'`
```

## TPC PUSH
```
time curl -D- --capath /etc/grid-security/certificates --cert /tmp/x509up_u`id -u` --cacert /tmp/x509up_u`id -u` --key  /tmp/x509up_u`id -u` -X COPY -H 'Destination: https://fndcatemp2.fnal.gov:2881/pnfs/fs/usr/test/arossi/volatile/data-from-https-1' https://fndcatemp2.fnal.gov:2880/pnfs/fs/usr/test/arossi/volatile/data-Thu-May-20-13:14:54-CDT-2021
```