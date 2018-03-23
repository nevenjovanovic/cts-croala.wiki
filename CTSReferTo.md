# What do we want to refer to with CTS URNs?

The CroALa texts contain various material; people have been doing much with Latin over a thousand years. Many of our texts have been semantically enriched during editing by adding tags from the [TEI XML repertoire](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/REF-ELEMENTS.html). Thanks to that (the editors thought), we can one day start performing fine-grained searches and analyses, limiting our explorations, for example, just to opening or closing phrases of letters, to quotes or epigraphs, to verse groups.

It would be useful to preserve this existing knowledge and make it referrable by CTS URNs, according to its view of a text as a [collection of citable objects](https://chs.harvard.edu/CHS/article/display/4846): if text is made up of citable objects, in an edition everything should be citable. "Everything", in our collection, includes such parts of a text as title pages, titles of chapters, signatures of letters, marginal notes in manuscripts, *dramatis personae* in plays.

However, if we decide to refer to, for example, all children of our `div` elements just by numbers (`4.2.6.9`), as seems to be the decision made by the original CTS protocol designers, we will lose this knowledge, or hide it from other scholars a layer deeper. While we can guess that `4.2.6` mark book, chapter, paragraph in our text (or book, poem, verse if we know that we are dealing with, for example, a collection of epigrams), we won't be able to tell whether `4.2.6.9` is *qualitatively* different from `4.2.6.10` -- though we might discover that the first marks a paragraph, and the second a postscript.


## Possible problems

It may be said that using many elements is wrong, that we want to have as light-weight editions as possible, adding everything else in stand-off annotation layers. This is perhaps true (a lot of problems with TEI comes from wishing to put *everything we know* into a single file). But I'm speaking about the semantic value of elements existing on an *equal* level -- all as children of `div` nodes.

Maybe a plethora of `div` children are a monument to bad design, and should be discarded. Or maybe a middle ground could be established between TEI richness and CTS purity -- something like `4.2.6.ps1`, clearly distinguishable from `4.2.6.p1`.

An engineering problem may hide here if we want to refer to ranges. Let's say that in the fourth essay in a collection there is a sequence of "epigraph, speech, paragraph", and we want to refer to all of it. If we say `4.1-4.3`, referring is easy. If we have to cover `4.ep1, 4.sp1, 4.p1`, this may be problematic. But perhaps it would be easier if we had `4.ep1, 4.sp2, 4.p3`, then we could get the required result using a regular expression such as `4.\w+1-4.\w+3`. This *could* be acceptable in view of a text as an *ordered hierarchy of citable objects*.

Although, if there is a sequence of heterogenous sibling elements in a text -- for example, `l l pb l` -- then they would be numbered `1 2 3 4`, which could be confusing. We *could* decide not to number empty elements...

### A theoretical note

More about that: [CTS-OHCO](CTS-OHCO.md).

If we consider text as "an ordered hierarchy of content objects", then either *all nodes on the same hierarchical level are numbered*, or *some nodes are unreachable*. To my understanding, in an XML document, we cannot number the level on which text nodes exist alongside element nodes (that is, the level on which element nodes have text nodes as siblings); we either have to put text nodes into elements, or leave the element nodes out of numbering.

This is probably why the authors of CTS protocol do not like XML.

## Elements found as children of divs in CroALa

In any case, here is a list of 36 elements that can be found as children of `div` nodes in the Croatiae auctores Latini collection.

Some elements, about seven in all (`gap`, `milestone`, `pb`...) perhaps could be left without CTS references. Although, again, I can imagine easily a scholarly situation where I want to refer to the *gap* itself.

+ ab
+ argument
+ byline
+ cb (column break - exclude from CTS?)
+ cit
+ closer
+ dateline
+ div
+ docAuthor
+ docDate
+ epigraph
+ figure
+ floatingText
+ gap (exclude from CTS?)
+ head
+ l
+ lg
+ list
+ listPerson
+ listWit (exclude from CTS?)
+ milestone (exclude from CTS?)
+ note
+ opener
+ p
+ pb (exclude from CTS?)
+ postscript
+ q
+ quote
+ salute
+ signed
+ sp
+ space ("indicates the location of a significant space in the text"; exclude from CTS?)
+ stage
+ table
+ trailer
+ tree (exclude from CTS?)

# Children elements of divs which lack p or l

+ ab
+ argument
+ byline
+ cit
+ closer
+ dateline
+ epigraph
+ gap (empty element)
+ head
+ lg
+ list
+ listPerson
+ listWit
+ milestone (empty)
+ note
+ opener
+ pb
+ sp
+ stage
+ table

# A list of empty elements in CroALa

+ anchor
+ back (errors - corrected)
+ cb
+ cell (?)
+ del
+ div (errors - corrected)
+ emph (errors - corrected)
+ figure
+ foreign
+ gap
+ graphic
+ handShift
+ head (errors - corrected)
+ hi (errors - corrected)
+ l
+ lb
+ milestone
+ note (?)
+ p (errors - corrected)
+ pb
+ persName (error - corrected)
+ ptr
+ rdg
+ ref
+ seg (converted to anchor)
+ sic (converted to figure)
+ space
+ supplied (errors - corrected)
+ titlePart (errors - corrected)
+ unclear
