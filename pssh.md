## Example

```
pssh -l root -h  pool_list.txt -i --inline-stdout -O ConnectTimeout=5 -O StrictHostKeyChecking=no -t 300 -p 50 'zgrep "no longer" /home/enstore/dcache-log/* 2>/dev/null' | grep "p-" | grep "2021-09-23"
```