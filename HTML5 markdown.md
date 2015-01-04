# iai conventions for `.md` docs

**View this document in source code form to get a reference of how they
should be written.**

A bit of HTML is convenient to provide basic navigation within the own
document. Specially on documentation that is not read on its source
code form.

> Use just the following line to insert in-browser navigation:

<a id="name-vs-id">[go to TOC](#TOC)</a>

> Anchors must be on the line before titles:

<a name="TOC"></a>

> There must allways be a entire blank line between high level elements
> of different type.

## Table of contents

1. Tips on specific decisions
  - [Use HTML Anchors with 'name' or 'id'?](#name-vs-id)

> Use rules do finish sections

* * *

> On documents that are big use articles, as they will be viewed
> probably rendered on screen. It's better to inline it with the
> html code so document does not seem ugly on plain text editors:

<article><a id="name-vs-id">[go to TOC](#TOC)</a>

#### Use HTML Anchors with 'name' or 'id'?

[QA on SO]: (http://stackoverflow.com/questions/484719/html-anchors-with-name-or-id)
[HTML 5 draft]: http://www.w3.org/html/wg/drafts/html/master/browsers.html#scroll-to-fragid)
[L.]: http://some.domain.reference/to/the/autor/source

> After reading on this [QA on SO], I decide: **According to [HTML 5 draft] 
> the second seems better** as it fits nice with the HTML 5 output generated
> after its conversion to HTML by most parsers _([L.] @ January 2014 )_

That form of writing the author source cite and the time is convinient,
but on this example leads to a non existent url.

</article>

<article id="semantic">


## Use a semantic markup and provide reference

[reference]: http:/does-not-exist.sure
[guru text]: ./Design-Principles#READ

> The source markup should be semantic, thus understandable by readers.
> _(L.)_

**TODO**

- [ ] **This seems like [guru text], where is [reference]?**
- [ ] Decide if improve or not this section as it provides too
      an example for **TODO lists**

</article>

<a id="name-vs-id">[go to TOC](#TOC)</a>
### ?