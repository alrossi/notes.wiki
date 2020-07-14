```
git log origin/6.0..origin/6.1 --no-merges --format='[%h](https://github.com/dcache/dcache/commit/%H)%n:   %s%n'
```


Actually, this works better:

```
git log --reverse --no-merges --format='    * [%h] %s' 6.0.0..6.1.0
```