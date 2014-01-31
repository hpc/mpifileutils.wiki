* [mutil](http://people.nas.nasa.gov/~kolano/projects/mutil.html)
  * [Paul Kolano](http://people.nas.nasa.gov/~kolano/)
  * Lustre-aware versions of GNU coreutils
  * multi-thread and multi-node
  * [LUG11 talk](http://www.opensfs.org/wp-content/uploads/2011/11/lug12.pptx)
  * [Transparent Optimization of Parallel File System I/O via Standard System Tool Enhancement.](http://people.nas.nasa.gov/~kolano/papers/hpdic13.pdf) May 2013
  * [High Performance Multi-Node File Copies and Checksums for Clustered File Systems. ](http://people.nas.nasa.gov/~kolano/papers/lisa10.pdf) Nov 2010
* [shift](http://people.nas.nasa.gov/~kolano/projects/shift.html)
  * [Paul Kolano](http://people.nas.nasa.gov/~kolano/)
  * [Advanced Features of the Shift Automated File Transfer Tool](http://www.nas.nasa.gov/hecc/assets/pdf/training/Advanced_Features_of_the_Shift_Automated_File_Transfer_Tool.pdf)
  * [High Performance Reliable File Transfers Using Automatic Many-to-Many Parallelization]
* SPDCP and PLTAR - MPI parallel copy and tar commands
  * [page 14 in slides](http://wiki.lustre.org/images/d/d5/Gshipman_LUG_2010.pdf)
  * [spdcp](https://www.olcf.ornl.gov/center-projects/lustre-user-toolkit/) broken links
  * [A first look at scalable I/O in Linux commands](http://www.linuxclustersinstitute.org/conferences/archive/2008/PDF/Matney_98271.pdf) 2008
(http://people.nas.nasa.gov/~kolano/papers/resilience12.pdf) Aug 2012
* [fsmr](https://github.com/jabrcx/fsmr)
  * fsmr is for running a mapreduce algorithm where the inputs are every entity in a filesystem hierarchy.  It is a combination of two excellent pieces of software -- libcircle/libdftw (for the map) and libmrmpi (for the reduce).  It is a distributed algorithm using MPI and intended to run on 
clusters with storage that scales well under such applications.
* [e2scan](http://wiki.lustre.org/manual/LustreManual20_HTML/SystemConfigurationUtilities_HTML.html)
* ne2scan, fsfind
  * [Nick Cardo] (http://www.nersc.gov/about/nersc-staff/computational-systems-group/nick-cardo/)
  * [Reaping the Benefits of MetaData](http://wiki.lustre.org/images/d/df/Cardo_LUG2010.pdf) LUG'10.
  * [Monitoring Tools for Large Scale Systems](https://cug.org/5-publications/proceedings_attendee_lists/CUG10CD/pages/1-program/final_program/CUG10_Proceedings/pages/authors/06-10Tuesday/8C-Shipman-paper.pdf) Galen Shipman 2010
  * [Improving Management of Large Lustre File Systems](http://www.opensfs.org/wp-content/uploads/2012/12/500-530_David_Dillow_LUG2011-Tools.pdf) David Dillow LUG'11
* [libcircle](https://github.com/hpc/libcircle) + {[dcp](https://github.com/hpc/dcp), [dftw](https://github.com/hpc/libdftw), [dgrep](https://github.com/hpc/dgrep), [purger](https://github.com/hpc/purger), mpiwalk}
  * distributed queue and gossip-type load balancing to implement parallel
copy, file walk, and grep
* [Asynchronous Dynamic Load Balancing](https://cs.mtsu.edu/~rbutler/adlb)
* [pftool](https://github.com/pftool)
  * implements parallel list, copy, and compare using master/worker
  * optimizations for [PLFS](http://sourceforge.net/projects/plfs/) files
* [robinhood](http://sourceforge.net/apps/trac/robinhood)
  * caches file system metadata in MySQL database so fast queries can replace some directory walks
  * specialized for Lustre
  * not parallel but utility we may integrate with
  * could use better parallel tools for initial scan and processing of file lists
* [xCAT](http://xcat.sourceforge.net)
  * parallel tools for cloud system management