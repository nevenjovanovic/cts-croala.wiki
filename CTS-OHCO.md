# Why element siblings of text nodes make life complicated

## CTS and XML

The [CTS protocol](https://cite-architecture.github.io/cts/) is developed with the view of a text as "an ordered hierarchy of content objects". The term "ordered" suggests that we should be able to assign an ordinal number to each object (`8`), and that the object should be reachable or identifiable by a *combination* of that number and the level on which it exists in the text (`2.4.5.8`); in a "hierarchy" there necessarily are multiple levels, and those of a lower order nest inside the higher-ordered ones (in our example, the level `2.4.5` contains at least levels from `2.4.5.1` to `2.4.5.8`, and probably all the way to `2.4.5.505`, if necessary).

This scheme, in itself supremely logical and elegant, may clash with the established conventions. If, for example, a title and a number of verse lines exist on the same level, with title coming first in the sequence, then we would have to number the title numbered `1`, and the first verse `2` -- so, if the sequence is a sonnet, the last verse may be assigned number `15`, which will be slightly confusing. Or, of course, we may decide apply another type of label to the title; for example, `t`.

This is how things are done in XML. There the difference between title and verse lines may be expressed by assigning different names to qualitatively different elements (`title`, `l`). This is why markup usually has semantic value. Otherwise, we would just be assigning numerical IDs to text parts.  And life would be that much easier.

CTS is not dependent on XML. It was designed to function, if needed, as a totally autonomous, even *standoff* markup system. This significantly improves durability of CTS. XML may go away (or we may want to use JSON, or plain text, or something else) -- but CTS URNs will still refer to segments of our files.

On the other hand, the power and promise of XML (especially as developed by the TEI community) lies in its *semantic* expressiveness. If we decide to discard all names and additional values we have assigned to text segments (encoded as TEI XML, for example), we will enhance durability, but we will also lose existing knowledge. And it can be claimed that the point of a digital scholarly edition is to transmit the editors' knowledge alongside with the text.

For the time being, it seems reasonable to think about how CTS and (TEI) XML might live together, in a marriage of convenience in which CTS will ensure citability, while XML preserves some of our understanding of the text.

## The text nodes problem (in XML)

There is in XML, however, a level at which citability -- pointing to a segment via an URN -- breaks down. It is the level of *text nodes*. These can hold only character data, cannot have children nodes, cannot have attributes. Therefore, if we want to assign an ordinal number (or any other information) to a text node, we have no place to put it in. Actually, we have to *wrap the text node in an element*.

What happens when an element has a mixed set of children -- elements and text nodes together? They exist on the same level of hierarchy (in XML terminology, they are *siblings*), but *we cannot treat them in the same way*, because they have not been created equal.  We can put our knowledge and ideas about elements into their attributes, but we cannot do that with text nodes. In fact, we cannot do *anything* with text nodes except tokenize them, or do other operations we do on strings.  But that is something else.

Now, it is my understanding that the OHCO view of text requires that *all nodes on the same hierarchical level may be made identifiable*, and that is quite OK. But, if we cannot do that for *all* nodes on a certain level, it turns out that we must leave *all* nodes on that level unreachable by CTS.

Why?

If we want to reach only a single node, the mixed siblings would not present a problem. But what would happen if we wanted to cite a *range* -- and a range that starts on a lower level of hierarchy, but includes another, higher level too? If, for example, in a document there are two cantos, with 100 verses each, and we want to cite the last 10 verses from Canto 1, and all of Canto 2 ("1.90-2")?

This won't be a problem if there is no text node between 1.90 and 2.100; we would simply write `1.90-2.100`. But what happens if there happens to be a text node between them? (In TEI XML, this would not happen on the level of `p` and `l`, but it might happen on a level below; a `p` may hold a number of text nodes, a `note`, an `emph`, and so on.)

The problem happens almost always with notes -- and notes are something we may want to cite. For example:

```xml

<div n="1">
  <p n="1">
  Text of p
  <note n="n1">A note on "of p"</note>
  and further text of p.
  </p>
  <p n="2">
  The second p.
  </p>
</div>

```

In the snippet above, we could add `@n` attributes to elements `div, p, note`. We cannot do that for text nodes "Text of p" and "and further text of p" (and "The second p"). If we wanted to cite the note, it will be addressed by the (pseudo) URN `1.1.n1` without a problem. But what will happen if we cited a range `1.1.n1-1.2`? What will we retrieve, what will we expect to retrieve? Do we want to include in our results the text node "Further text of p", or do we want to exclude it? And why?

If we want to couple CTS with XML, coupling the precision of CTS with the expresiveness of XML, we must either accept that *some nodes will be left unreachable*, that means uncitable, or we *must not mix text nodes with element nodes on the same level*. Both necessities are a little surprising and a little unsettling -- and both require some redesign of encoding in our CroALa collection.


