# The iai design principles

## 1. Principles of design principles (READ)

Keep in mind the foundation and goals of design principles for defining
the design principles.

> A good design principle should help generate ideas and enable you to
> think through design implications
>
> *[Rebecca J. Wirfs-Brock], [Principles in Practice] (2009)*

[Principles in Practice]: http://www.wirfs-brock.com/PDFs/PrinciplesInPractice.pdf

### 1.1. Research and rely on the software community experience

Be aware of the principles that are the foundation of the disciplines that
programming languages were derived around, and especially of the experience
from years of research by the sofware development community.

### 1.2. Extract conclusions thoroughly

Do a granular research and **don't put just a link**, principles must be
reasoned. That said, links to historically relevant articles are a must for
future awareness. Condense the basics while providing references to deep
into the concepts is the key to introduce the system.

### 1.3. Availability to improve continuously

Every principle should be reviewed often, without being afraid of changing
it. Like experience evolves, knowledge also evolves, like the whole software
community evolves. That said, this principles should not change, except on
major releases, to keep consistency.

### 1.4. Defend against bad design

The design principles must be a tool to detect bad designs, a guide to
measure the strongness or weakness of designs. That's the key to anticipate
and avoid future maintainability troubles.


## 2. Follow the principles of OOD

These principles expose the dependency management aspects of Object Oriented
Design. Poor dependency management leads to code that is hard to change,
fragile, and non-reusable. When dependencies are well managed, the code
remains flexible, robust, and reusable. So dependency management, and
therefore these principles, are at the foudation of the -ilities
that software developers desire.

The concept of **object** will be used to refer to *a variable, function, or
data structure*. Generally speaking, a *software entity*.

The concept of **builder** will be used to refer to *an extensible object for
creating objects*, in contrast to the historically used *class* concept which
assumes every language implements classes by itself. Alternatively, the
*class* concept  may be used as it is the de-facto standard, but apply it as
being semantically equivalent to **builder**.

### 2.1. The five principles of builder design (SOLID)

These principles govern the *micro-structure* of object-oriented
applications. That's the structure of software entities, or objects.

#### 2.1.1. The single responsibility principle

> ~~A class~~ Objects should have one, and only one, reason to change.
>
> *Robert Cecil Martin aka. [uncle Bob]*, on [this article](https://docs.google.com/open?id=0ByOwmqah_nuGNHEtcU5OekdDMkk)

Even the *[xtreme experts]* [questioned this principle], but the conclusion
is: if it's [applied correctly], it produces *less coupled* objects.

The following statement can be used as a [rule of thumb]:

> An object statement of responsibility (a 25-word or less statement)
> shouldn't have many 'and's and almost no 'or's.

[uncle Bob]: https://github.com/laconbass/iai/wiki/credits
[questioned this principle]: http://c2.com/cgi/wiki?MinimumNumberOfClassesAndMethods
[xtreme experts]: http://c2.com/cgi/wiki?WelcomeVisitors
[applied correctly]: http://www.wirfs-brock.com/PDFs/PrinciplesInPractice.pdf
[rule of thumb]: http://en.wikipedia.org/wiki/Rule_of_thumb

#### 2.1.2. The open-closed principle

> Software entities should be open for extension, but closed for
> modification.
>
> *Robert Cecil Martin aka. [uncle Bob]*, on [this article](https://docs.google.com/file/d/0BwhCYaYDn8EgN2M5MTkwM2EtNWFkZC00ZTI3LWFjZTUtNTFhZGZiYmUzODc1/edit?hl=en)

or

> Extending an object ~~a class~~ shouldn’t require modifying that object
> ~~class~~.
>
> *[Rebecca J. Wirfs-Brock]*, referencing uncle Bob's statement on
> [this article](http://www.wirfs-brock.com/PDFs/PrinciplesInPractice.pdf)

[Rebecca J. Wirfs-Brock]: http://wirfs-brock.com/blog

A simple [rule of thumb] to detect violations of this principle:

> When a single change to a program results in a cascade of changes to
> dependent modules.

When that happens, that program exhibits the undesirable attributes that
we have come to associate with “bad” design. The program becomes fragile,
rigid, unpredictable and unreusable.

#### 2.1.3. The Liskov substitution principle

> What is wanted here is something like the following substitution property:
> If for each object o<sub>1</sub> of type S there is an object o<sub>2</sub>
> of type T such that for all programs P deﬁned in terms of T, the behavior
> of P is unchanged when o<sub>1</sub> is substituted for o<sub>2</sub> then
> S is a subtype of T.
>
> [Barbara Liskov], “Data Abstraction and Hierarchy”,
> SIGPLAN Notices, 23-5 (May 1988).

[Barbara Liskov]: http://en.wikipedia.org/wiki/Barbara_Liskov

Simplification by [uncle Bob] for better understanding and applying the
principle in practice (from [this article](https://docs.google.com/file/d/0BwhCYaYDn8EgNzAzZjA5ZmItNjU3NS00MzQ5LTkwYjMtMDJhNDU5ZTM0MTlh/edit?hl=en)):

> Functions that use pointer or references to base ~~classes~~ objects must
> be able to use objects derived from those base objects ~~classes~~
> without knowing it.

#### 2.1.5. The interface segregation principle

> Clients should not be forced to depend upon interfaces that they do not
> use.
>
> *Robert Cecil Martin aka. [uncle Bob]*, on [this article](https://docs.google.com/file/d/0BwhCYaYDn8EgOTViYjJhYzMtMzYxMC00MzFjLWJjMzYtOGJiMDc5N2JkYmJi/edit?hl=en)

That's, objects should not inherit properties that will never been used.

#### 2.1.5. The dependency inversion principle

> A. High level modules should not depend upon low level modules. Both
> should depend upon abstractions.
>
> B. Abstractions should not depend upon details. Details should depend upon
> abstractions.
>
> *Robert Cecil Martin aka. [uncle Bob]*, on [this article](https://docs.google.com/file/d/0BwhCYaYDn8EgMjdlMWIzNGUtZTQ0NC00ZjQ5LTkwYzQtZjRhMDRlNTQ3ZGMz/edit?hl=en)

The open-closed principle and the liskov substitution principle have some
structural implications that may lead to a [dependency hell].

[dependency hell]: http://en.wikipedia.org/wiki/Dependency_hell

This principle is a powerfull tool to avoid software entities having one or
all of the following traits, that are symptoms of *[dependency hell]* (thus
a bad design):

  1. It is hard to change because every change affects too many other parts
     of the system. (Rigidity)
  2. When a change is made, unexpected parts of the system break. (Fragility)
  3. It is hard to reuse in another application because it cannot be
     disentangled from the current application. (Inmobility)

### 2.2. The six principles about package design

These principles govern the *macro structure* of **large** object-oriented
applications.

### 2.2.1. Package cohesion

This principles tell us what to put inside packages

|   |              Name                     |                     Statement                         |
|:-:|---------------------------------------|-------------------------------------------------------|
|REP|The Release Reuse Equivalency Principle| The granule of reuse is the granule of release.       |
|CCP|The Common Closure Principle           | Builders that change together are packaged together.  |
|CRP|The Common Reuse Principle             | Builders that are used together are packaged together.|

### 2.2.2. Loose coupling

This principles refer to the couplings between packages, and provide metrics
that evaluate the package structure of a system to determine its quality.

|   |              Name                  |                     Statement                        |
|:-:|------------------------------------|------------------------------------------------------|
|ADP| The Acyclic Dependencies Principle | The dependency graph of packages must have no cycles.|
|SDP| The Stable Dependencies Principle  | Depend in the direction of stability.                |
|SAP| The Stable Abstractions Principle  | Abstractness increases with stability.               |

## 3.

## Definitions

> note about builders etc here?


