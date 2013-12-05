What's needed for first open source release?
* set target date
* identify initial tools for release (tentative list follows)
  - dcp
  - dcmp
  - dfind
  - drm
  - dwalk
* determine what to name the set of tools ("bayer" or something else)
* identify license we want to use
* establish copyrights
  - I know LLNL has a notice I have to post.
* create man pages / user documentation
* configure/make/make install support

Tasks under development
* define format for dtar files
* dfind
* dcmp
* dsync

Development Tasks
* print progress messages while libcircle runs
* checkpoint / restart support
* TCMalloc to limit memory usage
* Support for variable length items in Datatype Comparison Library (parallel sorting)
* in-core vs out-of-core support (i.e., can we assume we can fit all data in memory at once?)

Third-party tool integration
* What third-party tools are people using where Bayer tools might help?
* read / write lists of files stored as file name per line
* read / write ne2scan format
* read / write Robinhood formats or otherwise look to integrate with Robinhood (e.g., initial scan and file deletion steps)
* Parallel compression: http://compression.ca/mpibzip2/