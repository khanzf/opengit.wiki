* Unit Testing: Every git command should have a unit test.

* Buffered when reading from a file - Implement buffered reading, rather than single bytes at a time. Ensure that the buffer is full prior to inflating large files.
* Reduce the number of lseek() calls
* Multithreaded support