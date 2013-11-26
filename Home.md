Bayer is the (temporary) project name for a suite of parallel file copy tools.

The github.com/hpc URL is a github "organization", which is a grouping of related projects, one of which is bayer.  We created the bayer project just for this collaboration.  Most of the projects under the hpc oranization are open, so that anyone can access them, but we created bayer to be private until we release it.  The github.com/hpc/bayer URL is the main page for the bayer project.

The dcp code lives outside of bayer as its own github/hpc project, because dcp existed before we started the bayer effort.  That's the same story with libcircle, dtcmp, and lwgrp -- all of those are components that we're using within bayer but they existed before we started our collaboration.

The libbayer library is where we can share common code between tools, e.g., "reliable" POSIX IO calls, memory allocation routines, certain canned uses of libcircle, and the like.  Whenever there is a routine that more than one tool can use, let's keep that routine in libbayer.

* [Contributing](wiki/Contributing)
* [Use Cases](wiki/Use-Cases)
* [Existing Tools](wiki/Existing-Tools)
* [Design](wiki/Design)
* [TODO](wiki/TODO)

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

-------------------------------------
Overview of libbayer library
-------------------------------------
All routines and types prefixed with "bayer_", constants and macros prefixed "BAYER_".

bayer_util.c/h
- routines to print errors, debug messages, and abort
- routines to allocate and free memory (bayer_malloc, bayer_strdup, bayer_free, etc)
  * allocation routines call abort and print file and line number on failure (no need to check return value)
  * valid to allocate 0 bytes, NULL is returned (no need to check size > 0 before allocating)
  * bayer_free routine takes a pointer to a pointer, it sets the pointer to NULL before returning (good for catching memory bugs)
  * valid to pass NULL or pointer to NULL to bayer_free (nothing is done in that case)
  * macros like BAYER_MALLOC automatically attach file and line number

bayer_io.c/h
- wrappers around POSIX-IO routines to retry in case of common, non-fatal errors (e.g., EINTR)

bayer_path.c/h
- routines to build and manipulate file paths as components
- routines to simplify paths, e.g., /a/b/../c/. --> /a/c

bayer_flist.c/h
- distributed list of file info, currently two types: list of (name, type) tuples or (name, stat) tuples
- can build a list with "walk", "read", and "subset", cleanup with "free"
- iterate over elements by index number (index local to process)
- some global "summary" properties of list, e.g., file_max_name, global_size, global_offset
- functions to query properties of elements, e.g., get_name, get_type, get_atime, etc.
- see drm/drm.c and dwalk/dwalk.c for examples on how to use bayer_flist