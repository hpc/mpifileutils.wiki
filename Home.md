Bayer is the (temporary) project name for a suite of parallel file copy tools.

The github.com/hpc URL is a github "organization", which is a grouping of related projects, one of which is bayer.  We created the bayer project just for this collaboration.  Most of the projects under the hpc oranization are open, so that anyone can access them, but we created bayer to be private until we release it.  The github.com/hpc/bayer URL is the main page for the bayer project.

The dcp code lives outside of bayer as its own github/hpc project, because dcp existed before we started the bayer effort.  That's the same story with libcircle, dtcmp, and lwgrp -- all of those are components that we're using within bayer but they existed before we started our collaboration.

The libbayer library is where we can share common code between tools, e.g., "reliable" POSIX IO calls, memory allocation routines, certain canned uses of libcircle, and the like.  Whenever there is a routine that more than one tool can use, let's keep that routine in libbayer.

* [Contributing](wiki/Contributing)
* [Use Cases](wiki/Use-Cases)
* [Existing Tools](wiki/Existing-Tools)
* [Design](wiki/Design)

-------------------------------------
projects under github.com/hpc organization
-------------------------------------
[lwgrp](https://github.com/hpc/lwgrp): light-weight group library
- implements collectives using light-weight representations of MPI communicators

[dtcmp](https://github.com/hpc/dtcmp): datatype comparison library
- implements parallel sort algorithms
- uses: lwgrp

[libcircle](https://github.com/hpc/libcircle): load balancing library

[dcp](https://github.com/hpc/dcp): original parallel copy tool
- uses: libcircle
- now includes a "bayer" branch that uses libbayer

[bayer](https://github.com/hpc/bayer): parallel file system tools
- libbayer: common library available to all tools
  * uses: libcircle, dtcmp, lwgrp
- tools (so far):
  * dwalk - parallel list
  * drm - parallel remove
  * dtar - parallel tar
- buildme scripts: commands to build libbayer and the tools (including dcp) 