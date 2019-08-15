On SL 7, the program is postfix

Minimally,

### edit /etc/postfix/main.cf
```
relayhost = ex-smtp.fnal.gov
```

### restart
```
service postfix restart
```
