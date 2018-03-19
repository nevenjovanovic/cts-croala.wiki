# The cts-croala wiki

A version of the [Croatiae auctores Latini](http://croala.ffzg.unizg.hr/) text collection where the texts are made completely citable by using the [CTS URNs](https://github.com/PerseusDL/catalog_pending/wiki/CTS-URNs-and-Work-Identifiers:-Overview-and-Perseus-Catalog-Usage).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.829897.svg)](https://doi.org/10.5281/zenodo.829897)

The repository is registered with [Zenodo](https://zenodo.org/record/829897).

## Creating the collection

The XML database is created from files in [data](https://github.com/nevenjovanovic/cts-croala/blob/master/data) directory of the Github repository, or of any [release](https://github.com/nevenjovanovic/cts-croala/releases). The database is named `croala-cts-1`. It is created with the script [create-croalacts-db.bxs](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/bxs/create-croalacts-db.bxs). You should correct the absolute path of the `data` directory.

An example of running the script from the command line on Linux (the BaseX executable is in `basex/bin/`):

```bash

./basex/bin/basex /home/croala/cts-croala/scripts/bxs/create-croalacts-db.bxs

```

The BaseX webserver part needs our XQuery modules (`croalacts.xqm`, `functx.xqm`) and scripts. This is how we copy them (from the repository root) to required places on our system:

```bash

rsync -avzP scripts/restxq/cts-open-urn.xq ~/basex/webapp/restxq/

rsync -avzP scripts/xqm/*.xqm ~/basex/repo/


```

## Navigating the collection

CTS URNs present texts analytically, holding information about their structural levels:

+ textgroups (usually sharing the same author, or authors, or identity)
+ works (belonging to textgroups, instantiated in different editions)
+ editions (realizations of works, differing in textual readings, layout, language)
+ segments (all divisions of an edition we find necessary)

All these levels are made accessible by scripts which list them.

+ a list of **textgroup** URNs available in CroALa: [croala.ffzg.unizg.hr/basex/conglomerationes](http://croala.ffzg.unizg.hr/basex/conglomerationes) (the page is created by the [cts-list-textgroups.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/restxq/cts-list-textgroups.xq) script) 
+ a list of all **works** belonging to a textgroup, for example: [croala.ffzg.unizg.hr/basex/ctsconglomeratio/urn:cts:croala:skrl01](http://croala.ffzg.unizg.hr/basex/ctsconglomeratio/urn:cts:croala:skrl01) (the page created by the [cts-list-works.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/restxq/cts-list-works.xq) script)
	+ a list of all works available in CroALa, in alphabetical order:  [croala.ffzg.unizg.hr/basex/ctsconglomeratio/index](http://croala.ffzg.unizg.hr/basex/ctsconglomeratio/index)
+ a list of all **editions** of a work available in CroALa -- currently only one per work; for example, [croala.ffzg.unizg.hr/basex/ctsopus/urn:cts:croala:anonymus_1066.croala842559](http://croala.ffzg.unizg.hr/basex/ctsopus/urn:cts:croala:anonymus_1066.croala842559) (page produced by the [cts-list-editions.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/restxq/cts-list-editions.xq) script)
	+ again, [croala.ffzg.unizg.hr/basex/ctsopus/index](http://croala.ffzg.unizg.hr/basex/ctsopus/index) lists all editions available
+ CTS URNs of all **segments** in an edition (in original sequence), for example [croala.ffzg.unizg.hr/basex/ctseditio/urn:cts:croala:selimb01.croala1579857.croala-lat1](http://croala.ffzg.unizg.hr/basex/ctseditio/urn:cts:croala:selimb01.croala1579857.croala-lat1) (created by the [cts-list-nodes.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/restxq/cts-list-nodes.xq) script)
+ display **text**, or whatever else belongs to a CTS URN node; for example [croala.ffzg.unizg.hr/basex/cts/urn:cts:croala:selimb01.croala1579857.croala-lat1:front1.div1.p1.cit1.bibl1.emph1](http://croala.ffzg.unizg.hr/basex/cts/urn:cts:croala:selimb01.croala1579857.croala-lat1:front1.div1.p1.cit1.bibl1.emph1) (created by the [cts-open-urn.xq](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/restxq/cts-open-urn.xq) script)

### Technical details
Displaying, or accessing, everything CroALa has at each level is made possible by XQuery functions.

All functions are part of the [croalacts.xqm](xqm/croalacts.xqm) XQuery [library module](http://docs.basex.org/wiki/Repository#Accessing_Modules).

Some of the functions were developed using unit testing. The tests are in [ctstest.xqm](xq/testing/ctstest.xqm).

Results of XQueries are displayed as web pages using the [BaseX RESTXQ API](http://docs.basex.org/wiki/RESTXQ).


## Testing CTS URNs

TBA

# Sources

Sources (working files) for the CTS-compatible versions can be found in the Github repository [Croatiae auctores Latini: textus](https://github.com/nevenjovanovic/croatiae-auctores-latini-textus).

When corrections and updates on individual files are carried out, the sources are then made CTS-compatible by the [18cts_croala_add_n](https://github.com/nevenjovanovic/cts-croala/blob/master/scripts/xsl/18cts_croala_add_n.xsl) XSL script.

# Add individual files to the CTS repository

See [AddFiles.md](AddFiles.md).

# What do we want to refer to?

Some thoughts on CTS and its references in a large collection of texts: [CTSReferTo.md](CTSReferTo.md).
