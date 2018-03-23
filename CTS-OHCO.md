# Why element siblings of text nodes make life complicated

The CTS protocol is developed with the view of a text as "an ordered hierarchy of content objects". The term "ordered" suggests that we can add an ordinal number to each object, and that the object will be reachable or identifiable by a combination of that number and the level on which it exists in the text -- because the term "hierarchy" suggests multiple levels, with those of a lower order nesting inside the higher-ordered ones.

This scheme, in itself supremely logical, may clash with the established conventions. If, for example, a title and a number of verse lines exist on the same level, with title coming first in the sequence, then title will be numbered `1`, and the first verse `2` -- so, if the sequence is a sonnet, the last verse may be assigned number `15`, which will be slightly confusing.

In XML, the difference between title and verse lines may be expressed by assigning different names to qualitatively different elements. This is why markup usually has semantic value. Otherwise, we would just be assigning numerical IDs to text parts, and life would be much easier.

CTS is not dependent on XML. It may function as totally autonomous, standoff markup. This significantly improves durability of CTS -- XML may go away (or we may want to use JSON or something else) -- but CTS URNs will still refer to segments of plain text files.

On the other hand, I have to repeat, the power and promise of XML (especially as developed by the TEI community) is in its semantic expressiveness. If we discard all names and additional values assigned to text segments, we enhance durability, but lose existing knowledge.

For the time being, it seems reasonable to think about how CTS and (TEI) XML might function together, with CTS ensuring citability, and XML preserving some of our understanding of the text.

There is in XML, however, a level at which citability breaks down. It is the level of text nodes. These nodes hold only character data, cannot have children nodes, cannot have attributes. So, if we want to assign an ordinal number to them (or any other information), we have no place to put it in. We would have to wrap the text node in an element.

What happens when an element has different types of children -- elements and text nodes? They exist on the same level of hierarchy, but *we cannot treat them in the same way*.  We can use attributes to express our knowledge and ideas about elements, but we cannot do anything with text nodes (except tokenize them or do other operations we do on strings, but that is something else).

The OHCO view of text requires that *all nodes on the same hierarchical level may be made identifiable*. But, if we cannot do that for *all* nodes on a certain level, we must leave *all* nodes on that level unreachable by CTS.

Why?

If we want to reach a single node, that would not present a problem. But what would happen if we want to cite a range -- a range that starts on a lower level of hierarchy, and includes another, higher level? For example, if there are two cantos, with 100 verses each, and we want to cite the last 10 verses from Canto 1, and all of Canto 2 ("1.90-2.100")?

Again, this won't be a problem if there is no text node between 1.90 and 2.100. But what happens if there is?

This does not happen often with verse lines. It happens almost always with notes, however. For example:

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

If we want to couple CTS with XML, we must either accept that *some nodes will be left unreachable*, that means uncitable, or we must not mix text nodes with element nodes on the same level. Both necessities are a little surprising and a little unsettling.

This is probably why the authors of CTS protocol do not like XML.
