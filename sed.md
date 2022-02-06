Special usages:  see

[How to match newlines in sed](https://backreference.org/2009/12/23/how-to-match-newlines-in-sed/index.html)

Example:  change:

```
....,
]
```

to

```
....]
```

```
sed ':begin;$!N;s/,\n]/]/;tbegin;P;D'
```