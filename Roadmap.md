Roadmap of implementation

Targeting the following core functions:
Git commands
* init
* clone - Buggy/Unfinished
* add
* log - Broken
* checkout
* commit
* fetch
* diff
* push

Plumbing functions
* cat-file - Works
* index-pack - Unfinished
* hash-object - Works for loose objects, but unfinished

Long-Term Plans:
Reduce the number of lseek() calls
Implement buffered reading, rather than single bytes at a time. Ensure that the buffer is full prior to inflating large files
