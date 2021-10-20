check out the branch (in this example, 4.0):

prepare the next snapshot version

```
mvn clean deploy 
mvn --batch-mode release:prepare -DdevelopmentVersion=4.0.7-SNAPSHOT
```
it will say
```
[INFO] xrootd4j parent .................................... SUCCESS [01:14 min]
[INFO] xrootd4j core protocol ............................. SKIPPED
[INFO] xrootd4j standalone data server .................... SKIPPED
[INFO] xrootd4j UNIX authentication plugin ................ SKIPPED
[INFO] xrootd4j GSI authentication plugin ................. SKIPPED
[INFO] xrootd4j authorization and mapping plugin archetype  SKIPPED
[INFO] xrootd4j channel handler plugin archetype .......... SKIPPED
```
SKIPPED can be ignored

create the current version

```
git push origin release/4.0 v4.0.6
mvn -Darguments="-Dmaven.javadoc.failOnError=false" release:perform
```
to branch from master:

```
mvn release:branch -DbranchName=1.0 -DdevelopmentVersion=1.1-SNAPSHOT
git push origin master release/4.1
```

.m2/settings.xml for the login to nexus
changelog command enabled for git


### Delete a tag locally

Only do this when the tag has not been pushed upstream.

```
git tag -d tagname
```


## DCacheView

Needs to be fixed in order to push the release to `nexus`.  

To remediate, create

```
touch release.properties
```

in home directory, then add

```
scm.url=scm:git:https://github.com/dCache/dcache-view.git
scm.tag=v[...]
```

Then this should work:

```
mvn -Darguments="-Dmaven.javadoc.failOnError=false" release:perform
```
