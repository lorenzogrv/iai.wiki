# iai conventions for `.md` docs

**View this document in source code form as example**

A bit of HTML is convenient to provide basic navigation within the own
document. Specially on documentation that is not read on its source
code form.

This navigation is provided through HTML anchors pointing to tag ids,
and markdown links.

> Anchors must be above titles:

<article><a name="TOC"></a>

## Table of contents

> A TOC is always wellcome for in-document navigation :)

1. [Code for navigation](#doc-nav)
  - [Use HTML Anchors with 'name' or 'id'?](#name-vs-id)
1. [Cites and TODOs](#semantic)

</article>

> Use rules to split sections:

* * *

> On big documents, articles too

<article id="doc-nav">[go to TOC](#TOC)

## Use HTML for anchors and markdown for links

> Use `article` tags for navigation, as they will be probably
> rendered on screen. It's better to inline it with the html
> code so document does not seem ugly on plain text editors:

> The line to insert in-browser navigation:

    `<article id="link-reference">[go to TOC](#TOC)`

> remember to close articles:

    `</article>`

</article>

* * *

<article id="name-vs-id">[go to TOC](#TOC)

### Use HTML Anchors with 'name' or 'id'?

[QA on SO]: (http://stackoverflow.com/questions/484719/html-anchors-with-name-or-id)
[HTML 5 draft]: http://www.w3.org/html/wg/drafts/html/master/browsers.html#scroll-to-fragid)
[L.]: http://some.domain.reference/to/the/autor/source

> After reading on this [QA on SO] and according to [HTML 5 draft] 
> **the latter seems better**, as it renders nice with the HTML 5 output
> generated after its conversion to HTML by most parsers.
> _([L.] @ January 2015 )_

That form of writing the author source cite and the time is convinient,
but on this example leads to a non existent url.

</article>

* * *

<article id="semantic">[go to TOC](#TOC)

## Use a semantic markup and provide reference

[reference]: http:/does-not-exist.sure
[guru text]: ./Design-Principles#READ

> The source markup should be semantic, thus understandable by readers.
> _(L. @ January 2015)_

**TODO**

- [ ] **This seems like [guru text], where is [reference]?**
- [ ] Decide if improve or not this section as it provides a nice
      example for **TODO lists** and multi-line tasks.
    - [ ] Even for sub-tasks.

</article>
