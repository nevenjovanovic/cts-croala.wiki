# Add or update individual documents

Steps and scripts needed to add documents to the CTS-compliant CroALa repository. Useful also for synchronizing with the simpler XML repository after corrections have been done.

There are two phases. First, according to the CapiTainS Guidelines, we need to create a separate directory for each work inside a textgroup, and to name files following the scheme `textgroup.work.edition.xml`, for example `vitezov01.croala1136422.croala-lat1.xml`.

1. Check the existing repository to ensure that unique ID numbers will identify the new documents: [check_unique_number_ids.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xq/add_individual_files/check_unique_number_ids.xq)
1. Rename the files, adding unique ID numbers after the `croala` tag: [create_croala_name_copy_file.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xq/add_individual_files/create_croala_name_copy_file.xq)
2. Use the croala ID numbers to create directories and copy the files there: [cts_create_dirs_from_docnames.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xq/add_individual_files/b_cts_create_dirs_from_docnames.xq) and [cts_move_docs_to_dirs.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xq/add_individual_files/b_cts_move_docs_to_dirs.xq)
3. Use the document metadata (in the `teiHeader`) to create the special `__cts__.xml` files with metadata on textgroups, works, and editions: [cts_add_cts_files.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xq/add_individual_files/cts_add_cts_files_benesa.xq)

In the second phase, we want to add elements and attributes holding CTS information to the `teiHeader` and the main `text` node.

1. Create a local database with just the files to be added, each in its directory
4. Insert into the `text` element of each file the `xml:base` and `xml:lang` attributes, using the file names for values: [cts_insert_baseuri_xmllang.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xq/add_individual_files/cts_insert_baseuri_xmllang.xq)
5. Insert into each element that is descendant of the `text` an `n` attribute with value `element name.number of preceding siblings with the same name + 1`, for example `n="p24"`: [insertNattribute.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xq/add_individual_files/vitsplitrad-insertNattribute.xq)
6. To the teiHeader, add an `encodingDesc` element after the `fileDesc`, with the decription of levels where to look for the CTS content (and create URNs from): [add-crefpaths.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xq/add_individual_files/vitsplit-add-crefpaths.xq)
7. Export the documents from the db
8. Run the hooktest (in a local environment)
9. If hooktest is successful, move the directories and files to the main CTS CroALa repository
10. Commit everything
10. Update the databases (local and on the server)
