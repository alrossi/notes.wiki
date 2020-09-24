```
systemctl daemon-reload
```

```
systemctl start dcache.target
```

```
systemctl list-dependencies dcache.target
```

```
journalctl -u dcache@dCacheDomain.service
```