## Basic Setup

1. setup: Make sure "enstore enstore script" defined with >0 values for flush and restore
1. setup: Make sure no "queue" definition with delay
1. pool: Make sure that NFS is mounted
1. psu links:  make sure cachepref > 0
1. pm:  make sure the partition for the link has stage-allowed yes


## Simulating staging of resilient files to a non-resilient pool-group

