# A list of adaptations making CroALa more CTS-friendly

1. Our empty elements have no `@n` attribute
2. Our `div` elements have only numbers (count of preceding siblings + 1) as `@n` values
3. Our `body` elements have no `@n` attribute
4. `front` and `back` elements have only their names as values of `@n` (there are always just one of those elements as children of `text`)
5. CTS URNs reach down to the level of paragraph, verse line and equivalents (siblings with different names: heads, postscripts, arguments); in `@n` values, those keep their name and are numbered consecutively on the sibling level
6. `note` elements also are reachable by CTS URNs

## A list of siblings of p and l elements in CroALa

+ argument
+ bibl
+ byline
+ cb (empty)
+ cit
+ dateline
+ docAuthor
+ emph
+ epigraph
+ gap (empty)
+ head
+ label
+ lg
+ list
+ listPerson
+ milestone (empty)
+ note
+ opener
+ pb (empty)
+ q
+ quote
+ ref
+ salute
+ sp
+ space (empty)
+ speaker
+ stage
+ table
+ title
+ tree

# A list of parents of p and l elements which are not div

All children of these elements, and of divs, should be numbered consecutively, with name of element as part of `@n` value

argument
body (will not have `@n`)
epigraph
item
lg
note
postscript
q
quote
sp

# The algorithm


2. Put just numbers (count of preceding siblings + 1) into `div/@n`
3. Remove `@n` from `body` elements
4. Put just element names into `front/@n` and `back/@n`
1. Exclude the empty elements (and remove `@n` from them)
5. For everything else, use "element name + count of preceding siblings + 1" as `@n` value (and hope for the best)
6. Construct CTS XPaths from `front` and `back`, from children of `body`
7. See how many different XPaths there are. Be exhaustive

# Deal with the easy cases

1. Retrieve all documents without `front, back, lg` elements
2. If there is a single `body/div` (without `div` children), remove `@n` from both elements, and from their empty siblings as well
2. In these documents, for unique nodes below `body/div`, remove number from their `@n` value
2. Add `@n` to all non-empty elements below `body/div`, but no further
2. Update the CTS encoding scheme to reflect a single layer
3. Add `@n` (structure: `nameSiblingnumber` to these `p` and `l` and all their siblings
5. Add `@n` (structure: `Siblingnumber`) to all `div` ancestors of `p` and `l`
