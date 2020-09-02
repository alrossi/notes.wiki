## JAVA 

1.  from openJDK oracle RE
11.0.8 is what is needed

```
root@fndcatemp2 ~]# mkdir /opt/java
[root@fndcatemp2 ~]# mv openjdk-* /opt/java
root@fndcatemp2 java]# ls
openjdk-11+28_linux-x64_bin.tar.gz  openjdk-8u41-b04-linux-x64-14_jan_2020.tar.gz
tar zxfv openjdk-8u41-b04-linux-x64-14_jan_2020.tar.gz 
mv java-se-8u41-ri jdk-8
tar zxfv openjdk-11+28_linux-x64_bin.tar.gz <<<<<<<<<<<<<<<<<<< this is not good.
11.0.8 is what is needed
ln -s jdk-11 latest (later, alias this)
export JAVA_HOME=/opt/java/latest
```

## MAVEN

download from maven.org
```
scp apache-maven-3.6.3-bin.tar.gz root@fndcatemp1.fnal.gov:/opt
tar zxfv apache-maven-3.6.3-bin.tar.gz
ln -s ln -s apache-maven-3.6.3 maven
export MAVEN_HOME/opt/maven
```

## CMAKE

downloaded from cmake.org
installed in /usr/share
scp'd saved directories to ~arossi

## GIT 

Tim Skirvin installed scl version.  
Seems the aliasing to the command doesn't work, but aliasing to the directory /opt/rh/rh-git218/root/usr/bin/git is OK

## DEVEL TOOLS FOR BUILDING (xrootd, e.g.)

```
yum group install "Development Tools"
yum install zlib-devel zlib-static
yum install openssl-devel-*
yum install uuid
yum install libuuid-devel
```

Building xrootd, missing libraries:

```
Could NOT find uuid (missing: UUID_INCLUDE_DIR) 
Could NOT find READLINE (missing: READLINE_LIBRARY READLINE_INCLUDE_DIR) 
Could NOT find LibXml2 (missing: LIBXML2_LIBRARY LIBXML2_INCLUDE_DIR) 
Could NOT find systemd (missing: SYSTEMD_INCLUDE_DIRS SYSTEMD_LIBRARIES) 
Could NOT find CURL (missing: CURL_LIBRARY CURL_INCLUDE_DIR) 
Could NOT find fuse (missing: FUSE_INCLUDE_DIR FUSE_LIBRARY) 
Could NOT find Macaroons (missing: MACAROONS_INCLUDES MACAROONS_LIB) 
Could NOT find PythonLibs (missing: PYTHON_LIBRARIES PYTHON_INCLUDE_DIRS) (Required is at least version "2.4")
Could NOT find VOMS (missing: VOMS_LIBRARY VOMS_INCLUDE_DIR) 
```

### MAKESRPM:

If you run packaging/makesrpm.sh 
this will create an rooted source rpm (you will need to have rpm-build package install beforehand)

```
cd packaging
makesrpm.sh
yum-builddep xrootd*.src.rpm
```

it will install all the build-time dependencies for the project.
```
 doxygen                                                                    x86_64                                       1:1.8.5-4.el7                                                    base                                          3.6 M
 fuse-devel                                                                 x86_64                                       2.9.2-11.el7                                                     base                                           37 k
 graphviz                                                                   x86_64                                       2.30.1-21.el7                                                    base                                          1.3 M
 json-c-devel                                                               x86_64                                       0.11-4.el7_0                                                     base                                           20 k
 krb5-devel                                                                 x86_64                                       1.15.1-46.el7                                                    base                                          272 k
 libcurl-devel                                                              x86_64                                       7.29.0-57.el7_8.1                                                updates                                       303 k
 libmacaroons-devel                                                         x86_64                                       0.3.0-1.el7                                                      epel                                          6.5 k
 libuuid-devel                                                              x86_64                                       2.23.2-63.el7                                                    base                                           92 k
 libxml2-devel                                                              x86_64                                       2.9.1-6.el7.4                                                    base                                          1.0 M
 ncurses-devel                                                              x86_64                                       5.9-14.20130511.el7_4                                            base                                          712 k
 openssl-devel                                                              x86_64                                       1:1.0.2k-19.el7                                                  base                                          1.5 M
 python-devel                                                               x86_64                                       2.7.5-88.el7                                                     base                                          398 k
 python3-devel                                                              x86_64                                       3.6.8-13.el7                                                     base                                          215 k
 readline-devel                                                             x86_64                                       6.2-11.el7                                                       base                                          139 k
 selinux-policy-devel                                                       noarch                                       3.13.1-266.el7_8.1                                               updates                                       1.7 M
 systemd-devel                                                              x86_64                                       219-73.el7_8.9                                                   updates                                       213 k
 voms-devel                                                                 x86_64                                       2.0.14-1.el7                                                     epel                                           40 k
 zlib-devel                                                                 x86_64                                       1.2.7-18.el7                                                     base                                           50 k
```

## VOMS

```
yum whatprovides voms-proxy-init
yum install voms-clients
```

on stkendca06a:
copy over vomsdir, xrootd, gridmap and vorole-map
check voms-proxy-init

## UBERFTP

```
yum whatprovides uberftp
yum install uberftp
```

## DAVIX

```
yum whatprovides davix
yum install davix
```

## DCAP

```
yum whatprovides dccp
yum install dcap
```
(already there)

## POSTGRESQL

```
[root@stkendca06a ~]# ps auxwww | grep pgsql
postgres  5469  0.0  0.0 325640 13680 ?        S    Mar18  10:13 /usr/pgsql-9.6/bin/postmaster -D /var/lib/pgsql/9.6/data
```

copied 
```
[root@stkendca06a init.d]# ls ~/pgconf/
pg_hba.conf  postgresql-9.6  postgresql.conf
```
(postgresql-9.6) from /etc/init.d

```
yum install --disableexcludes=all postgresql11, postgresql11-server
```
```
/usr/pgsql-11/bin/pg_ctl -D /diska/pgsql/11.9/data -P 5432 start
```

### For dCache

```
[root@fndcatemp2 ~]#  createuser -U postgres --no-superuser --no-createrole --createdb --no-password enstore
[root@fndcatemp2 ~]# createdb -U enstore chimera
[root@fndcatemp2 ~]# createdb -U enstore billing
[root@fndcatemp2 ~]# createdb -U enstore alarms
[root@fndcatemp2 ~]# createdb -U enstore pinmanager
[root@fndcatemp2 ~]# createdb -U enstore srm
[root@fndcatemp2 ~]# createdb -U enstore spacemanager
[root@fndcatemp2 ~]# createdb -U enstore transfermanagers
```

problem with pg_hba.conf

depended on postgresql.conf
```
#listen_addresses = 'localhost'         # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
```

setting up conf.d:

```
modify postgresql.conf 
uncomment
#include_dir = 'conf.d'                 # include files ending in '.conf' from
                                        # directory 'conf.d'

in directory /diska/pgsql/11.9/data
create subdir conf.d

place *conf files in cond.f say

tuned.conf

listen_addresses = '*'  # Same as PGOPTS="-i" 
bytea_output = 'escape'
max_connections = 512
shared_buffers = 8192MB
temp_buffers = 1024MB
work_mem = 512MB
maintenance_work_mem = 2048MB
#maintenance_work_mem = 4096MB
max_stack_depth = 2MB
vacuum_cost_delay = 50
autovacuum_vacuum_cost_delay = 5ms
synchronous_commit = off
wal_buffers = 245MB
wal_writer_delay = 10s
checkpoint_completion_target = 0.9
checkpoint_timeout=1800
random_page_cost = 2.0
effective_cache_size = 256GB
enable_seqscan = off
max_wal_size=4GB
min_wal_size=2GB
bgwriter_delay=10ms
log_autovacuum_min_duration = 0
autovacuum_vacuum_threshold = 100
autovacuum_analyze_threshold = 50
autovacuum_vacuum_scale_factor = 0.05
autovacuum_analyze_scale_factor = 0.05
```

## DCACHE SYSTEMD

Need java in /usr/bin

```
yum -c /dev/null search java-11-openjdk-headless found it, --disableexcludes=all worked.
```

SEE:  [dCache with SystemD](https://github.com/dCache/upgrade-guide-62/blob/master/UPGRADE62.md#integration-with-systemd)


