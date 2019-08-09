## Voms (italian grid)

[Voms Documentation](http://italiangrid.github.io/voms/documentation/voms-clients-guide/3.0.4/)

### Yum

Does not come with SL distro.

Try:

```
wget http://italiangrid.github.io/voms/repo/voms_sl6.repo -O /etc/yum.repos.d/voms_sl6.repo
```

This is an SL 6 build, but it seems to work on SL 7 ...

## Setup

1. install rpm for client
1. copy .p12 to .globus, chmod go-rwx
1. copy latest CA certs to /etc/grid-security; ln -s <latest> certificates
1. copy /etc/grid-security/vomsdir from valid fermi node
1. copy /etc/vomses from valid fermi node

## Example

`voms-proxy-init -voms fermilab -hours 72`

```
[arossi@otfrid fermilab]$ voms-proxy-info
subject   : /DC=org/DC=cilogon/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=Albert Rossi/CN=UID:arossi/CN=proxy
issuer    : /DC=org/DC=cilogon/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=Albert Rossi/CN=UID:arossi
identity  : /DC=org/DC=cilogon/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=Albert Rossi/CN=UID:arossi
type      : proxy
strength  : 1024 bits
path      : /tmp/x509up_u1000
timeleft  : 71:59:37
[arossi@otfrid fermilab]$ voms-proxy-info -full
voms-proxy-info: unrecognized option '-full'
[arossi@otfrid fermilab]$ voms-proxy-info -all
subject   : /DC=org/DC=cilogon/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=Albert Rossi/CN=UID:arossi/CN=proxy
issuer    : /DC=org/DC=cilogon/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=Albert Rossi/CN=UID:arossi
identity  : /DC=org/DC=cilogon/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=Albert Rossi/CN=UID:arossi
type      : proxy
strength  : 1024 bits
path      : /tmp/x509up_u1000
timeleft  : 71:59:24
key usage : Digital Signature, Key Encipherment, Data Encipherment
=== VO fermilab extension information ===
VO        : fermilab
subject   : /DC=org/DC=cilogon/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=Albert Rossi/CN=UID:arossi
issuer    : /DC=org/DC=incommon/C=US/ST=IL/L=Batavia/O=Fermi Research Alliance/OU=Fermilab/CN=voms2.fnal.gov
attribute : /fermilab/Role=NULL/Capability=NULL
attribute : /fermilab/storage/Role=NULL/Capability=NULL
timeleft  : 71:59:24
uri       : voms2.fnal.gov:15001
```
