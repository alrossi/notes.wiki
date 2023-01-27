> tr -cd '\11\12\15\40-\176' < dcache-tpc.log > clean-file

To get rid of ^M, do

> sed -i 's/^M//g' <file>

where ^M = ctrl+v M