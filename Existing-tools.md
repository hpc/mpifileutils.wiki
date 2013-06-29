* [mutil](http://people.nas.nasa.gov/~kolano/projects/mutil.html)
  * Lustre-aware versions of GNU coreutils
  * multi-thread and multi-node
  * [LUG11 talk](http://www.opensfs.org/wp-content/uploads/2011/11/lug12.pptx)
  * [Transparent Optimization of Parallel File System I/O via Standard System Tool Enhancement.](http://people.nas.nasa.gov/~kolano/papers/hpdic13.pdf) May 2013
  * [ High Performance Multi-Node File Copies and Checksums for Clustered File Systems. ](http://people.nas.nasa.gov/~kolano/papers/lisa10.pdf) Nov 2010
* [libcircle](https://github.com/hpc/libcircle) + {[dcp](https://github.com/hpc/dcp), [dftw](https://github.com/hpc/libdftw), [dgrep](https://github.com/hpc/dgrep), [purger](https://github.com/hpc/purger), mpiwalk}
  * distributed queue and gossip-type load balancing to implement parallel
copy, file walk, and grep
* [pftool](https://github.com/pftool)
  * implements parallel list, copy, and compare using master/worker
  * optimizations for PLFS files
* [robinhood](http://sourceforge.net/apps/trac/robinhood)
  * caches file system metadata in MySQL database so fast queries can replace some directory walks
  * specialized for Lustre
  * not parallel but utility we may integrate with
  * could use better parallel tools for initial scan and processing of file lists
* [xCAT](http://xcat.sourceforge.net)
  * parallel tools for cloud system management