Objects in git are addressed by their 40-character SHA1 hash. Objects can either be stored as a loose objector in pack files.

# Loose object retriever

The standard function to retrieve loose objects is loose_content_handler, located in lib/loose.c.

`int loose_content_handler(char *sha, deflated_handler deflated_handler, void *darg, inflated_handler inflated_handler, void *iarg)`

If the object is a loose argument, the function returns 0. Otherwise, it returns 1 to indicate that the object was not found.

Arguments:
1. The `sha` is the 40-byte character string of the sha (note, not the 20-byte binary array) to be retrieved.
2. `deflated_handler` is a pointer to the function that handles how zlib deflated bytes should be processed. `darg` is a pointer any arguments that the handler may utilize. In practice, this is not used by loose objects and both values are set to `NULL` and may be removed.
3. `inflated_handler` is a pointer to the function that handles how deflated bytes should be handled. `iarg` is a pointer to any arguments that the handler may utilize.` The `inflated_handler` allows for the multiple methods to process the retrieved object, both in-line with decompression or to return stored data to the calling function. 

Return values: If the object is a loose argument, the function returns 0. Otherwise, it returns 1 to indicate that the object was not found.
Missing: 

## Internals

The function opens the path `.git/objects/[2-characters of SHA]/[Remaining 38-characters of SHA]`. If the file is not found, it returns 1. If identified, the function immediately calls `deflate_caller`.

## TODO
1. Rename the variable `objectfd` to `loosefd`.

# Pack object retriever

The standard function to retrieve loose objects is pack_content_handler, located in lib/pack.c.

`void pack_content_handler(char *sha, packhandler packhandler, void *parg)`

Arguments:
1. `sha` is a 40-byte pointer of the SHA to be retrieved.
2. `packhandler` is a pointer to the function that handles the deflated bytes, `parg` is a pointer to the arguments of `packhandler`.

## Internals

It uses `pack_get_packfile_offset` to retrieve which packfile contains the sha and returns the offset.
It opens the file, and parser the header using `pack_parse_header`.

This function will call `pack_object_header` which populates the `struct objectinfo` instance. The values populated there are used during object reassembly.

### Internals of `pack_object_header`

This function will identify the object type and size. If the object is a deltified object, it will recursively seek out the delta object,  until it determines the base object's type. Along each step, it will update the number of delta objects and their relative locations in the file. when it determines the base, it will set the appropriate `objectinfo->ftype` value.

***

### TODO
Implement return values, match `loose_content_handler` return values.

# Assemblying Deltified objects

The assembly should take place in the handler function. This is done with the `pack_delta_content` function. Currently it only works for a single packfile. Long-term, it should seemlessly work between multiple packfiles and loose objects.

`void pack_buffer_cb(int packfd, struct objectinfo *objectinfo, void *pargs)`
``

## Arguments
1. The function receives the file descriptor of the packfile
1. A populated `struct objectinfo` pointer
1. A SHA1 pointer. This is used to calculate the object's SHA1 value. This is necessary when building a packfile's corresponding index file.

## Internals

The goal of the function is to iteratively rebuild an object and determine its type. By this point, `objectinfo->deltas` should contain a list of delta offsets (relative offsets within the packfile of where the base object is) of size `objectinfo->ndeltas`. The process is:

1. Read the base object. This is done by `lseek`ing to the correct location and reading the object.

The for-loop reassembles the base object in reverse order.

2. Read in the deltified object and store it in `delta_object`.
3. On the first iteration, the process must update the SHA1 and CRC32 values. This is used when building the index file.
4. Apply the patch using the `applypatch` method against the constructed buffer.
5. Assign the updated `base_object` data as needed, free unused heap data.
6. Iterate to the next deltified object in reverse order.

End if for-loop

7. Updated the `objectinfo->deflated_size` value.

## TODO
1. This function should be abstracted for both pack and loose objects.
1. Work between multiple packfiles and loose objects.

# Implementation example

The standard code path to retrieve an object is as follows:
~~~~
struct decompressed_object decompressed_object;

if (loose_content_handler(smart_head->sha, NULL, NULL, buffer_cb, &decompressed_object))
     pack_content_handler(smart_head->sha, pack_buffer_cb, &decompressed_object);
~~~~

If `loose_content_handler` fails, it will automatically search under `pack_content_handler`. Both functions take a handler function to process the decompressed object. If the object is deltified, it will require further assembly.

### TODO
Convert this to a macro.

## Pack Assembly process

Pack file can contain deltified objects. Therefore, its handler typically function takes the following form:

~~~~
void
FOO_pack_cb(int packfd, struct objectinfo *objectinfo, void *pargs)
{
        struct FOO_args *FOO_args = pargs;
        if (objectinfo->ptype != OBJ_OFS_DELTA) {
                lseek(packfd, objectinfo->offset + objectinfo->used, SEEK_SET);
                deflate_caller(packfd, NULL, NULL, FOO_cb, FPP_args);
                / Do something here */
        }
        else {
                pack_delta_content(packfd, objectinfo, NULL);
                /* Do something with objectinfo here */
                /* Make sure to free data */
                free(objectinfo->data);
                free(objectinfo->deltas);
        }
}
~~~~