1. **PRIORITY**: Unit Testing: Every git command should have a unit test.
1. Buffered when reading from a file - Implement buffered reading, rather than single bytes at a time. Ensure that the buffer is full prior to inflating large files.
1. Reduce the number of `lseek` calls.
1. Multithreaded support.