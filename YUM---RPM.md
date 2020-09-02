[OSG Basics](https://opensciencegrid.org/docs/release/yum-basics/)

```
yum -c /dev/null search java-11-openjdk-headless
yum install --disableexcludes=all java-11-openjdk-headless
```

in order to override repo protections