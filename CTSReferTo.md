# What do we want to refer to with CTS URNs

The CroALa texts contain various material. Much of it has been semantically enriched by adding tags from the TEI XML repertoire. Thanks to that, we can perform fine-grained searches and analyses, limiting our explorations, for example, just to opening or closing phrases of letters, to quotes or epigraphs, to verse groups.

It would be useful to preserve this existing knowledge and make it referrable by CTS URNs, according to its philosophy of "in an edition, everything should be citable". "Everything", to me, includes titles of chapters, signatures of letters, marginal notes in manuscripts, *dramatis personae* in plays.

However, if we decide to refer to, for example, all children of our `div` elements just by numbers (`4.2.6.9`), as seems to be the decision made by the original CTS protocol designers, we will lose this knowledge, or hide it from other scholars a layer deeper. While we can guess that `4.2.6` mark book, chapter, paragraph in our text (or book, poem, verse in the case of, for example, a collection of epigrams), we won't be able to tell whether `4.2.6.9` is *qualitatively* different from `4.2.6.10` -- though we might discover that the first marks a paragraph, and the second a postscript.

It may be said that using many elements is wrong, that we want to have as light-weight editions as possible, adding everything else in stand-off annotation layers. This is perhaps true (a lot of problems with TEI comes from wishing to put *everything we know* into a single file). But I'm speaking about the semantic value of elements existing on an *equal* level -- all as children of `div` nodes.

Maybe a plethora of `div` children are a monument to bad design, and should be discarded. Or maybe a middle ground could be established between TEI richness and CTS purity -- something like `4.2.6.ps1`, clearly distinguishable from `4.2.6.p1`.

** Elements found as children of divs in CroALa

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
