```
git log origin/6.0..origin/6.1 --no-merges --format='[%h](https://github.com/dcache/dcache/commit/%H)%n:   %s%n'
```


Actually, this works better:

```
git log --reverse --no-merges --format='    * [%h] %s' origin/8.2..origin/9.0
```


for one-line commits, e.g.

```
git log --pretty=oneline --author=arossi | grep xroot
```

for whether a commit is in a branch:

```
git branch -r --contains f499320aed5f9294ed5f
```