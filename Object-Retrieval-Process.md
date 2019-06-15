Objects in git are addressed by their 40-character SHA1 hash. Objects can either be stored as a loose object (in the files .git/objects/[2-characters]/[Remaining 38-characters]) or in pack files ~/.git/objects/pack/pack-[40-characters].pack.

* Loose object retriever

The standard function to retrieve loose objects is loose_content_handler, located in lib/loose.c
`int loose_content_handler(char *sha, deflated_handler deflated_handler, void *darg, inflated_handler inflated_handler, void *iarg)`

If the object is a loose argument, the function returns 0. Otherwise, it returns 1 to indicate that the object was not found.

Arguments:
1. The `sha` is the 40-byte character string of the sha (note, not the 20-byte binary array) to be retrieved.
2. `deflated_handler` is a pointer to the function that handles how zlib deflated bytes should be processed. `darg` is a pointer any arguments that the handler may utilize. In practice, this is not used by loose objects and both values are set to `NULL` and may be removed.
3. `inflated_handler` is a pointer to the function that handles how deflated bytes should be handled. `iarg` is a pointer to any arguments that the handler may utilize.` The `inflated_handler` allows for the multiple methods to process the retrieved object, both in-line with decompression or to return stored data to the calling function. 

Internally, this function opens the appropriate loose content file and runs `deflate_caller`. Note, this function does not reassemble deltified objects.

TODO: Have it work with deltified objects.

Return values: If the object is a loose argument, the function returns 0. Otherwise, it returns 1 to indicate that the object was not found.
Missing: 

* Pack object retriever

`void pack_content_handler(char *sha, packhandler packhandler, void *parg)`
Arguments:
1. `sha` is a 40-byte pointer of the SHA to be retrieved.
2. `packhandler` is a pointer to the function that handles the deflated bytes, `parg` is a pointer to the arguments of `packhandler`.

TODO: Implement return values