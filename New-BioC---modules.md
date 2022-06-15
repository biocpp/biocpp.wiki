BioC++ is still a young project, and many more modules in many BioC++-libraries are planned. If you feel that you can contribute, please get in touch.

# Current BioC++ Libraries

## currently work-in-progress

* `core`: Alphabet, Ranges, Meta
* `io`: all I/O except SAM/BAM/CRAM

## in planning by current developers

* `hts_io`: I/O for SAM/BAM/CRAM that wraps htslib
* `decode`: deCODE support library with various in-house dataformats and utilities

## Wishlist 

* a library for sequence alignment, possibly a wrapper around wfa2-lib
* a library for indexed search

# Criteria for new libraries

* Must be "copyfree"-licensed, i.e. 2C/3C-BSDL, MIT, ISC, ...
* Must be header-only.
* May depend on other BioC++ libraries, shall have minimal other dependencies.
* Needs to follow the Code of Conduct and have a development workflow (branches, releases, PRs, ..) that is very similar to other BioC++ libraries, so that the [[Contributing]] guide is applicable.

These Criteria are still a work-in-progress.